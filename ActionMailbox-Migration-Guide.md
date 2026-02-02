# ActionMailbox Migration Guide

This guide covers migrating from `script/mailin` or POP polling to ActionMailbox
for handling incoming email.

## Overview

ActionMailbox replaces the legacy email ingestion methods:
- **Old**: `script/mailin` script or POP poller
- **New**: Rails ActionMailbox with `RequestMailbox#process`

The routing logic previously in `RequestMailer#receive` has moved to
`RequestMailbox#process` in `app/mailboxes/request_mailbox.rb`.

## Migration Steps

1. **Remove old ingestion**
    - Stop POP poller systemd service
    - Remove `script/mailin` references from mail server configs

2. **Set Credentials**
    - Set `action_mailbox.ingress_password` to a strong password

3. **Configure ActionMailbox ingestion**
    - Choose method: MTA relay pipe or third-party service

## Set Credentials

```bash
bin/rails credentials:edit
```

Add:
```yaml
action_mailbox:
  ingress_password: "strong-random-password"
```

**Note**: If you haven't already after editing the credentials please backup
`config/master.key`. This file gets generated automaticaally and is the private
encryption key for the credentials. Without this the application can't read the
credentials and will needed if you move servers or reinstall Alaveteli.

## Testing from the CLI

```
bin/rails runner 'ActionMailbox::IncomingEmail.create_and_extract_message_id!($stdin.read)'
```

## MTA Relay Configuration

ActionMailbox supports Postfix, Exim and Qmail as MTA relays. Most Alaveteli
installs will be configured to use Postfix but the following guide will be
similar for the other software.

In to `/etc/postfix/master.cf`, find the line similar to:
```
# script/mailin ingestion
alaveteli unix  -       n       n       -       -       pipe flags=R user=alaveteli argv=/path/to/alaveteli/script/mailin
```

And update to:
```
# ActionMailbox ingestion
alaveteli unix  -       n       n       -       -       pipe flags=R user=alaveteli argv=/path/to/alaveteli/bin/rails action_mailbox:ingress:postfix URL=https://example.com/rails/action_mailbox/postfix/inbound_emails INGRESS_PASSWORD=...
```

Making sure to correctly set the path to you Alaveteli install, the domain name
and the ingress password. 

For Exim and Qmail switch the `action_mailbox:ingress:postfix` to
`action_mailbox:ingress:exim` or `action_mailbox:ingress:qmail` as appropriate.

Reload Postfix:
```bash
postmap /etc/postfix/virtual
postfix reload
```

## Third-Party Services

If you don't wish to run your own mailserver you can use a hosted email provider
that supports forwarding messages to your Action Mailbox ingress address.

### 1. Configure Ingress

ActionMailbox supports third-party services which will send inbound email to your application via webhooks. 

Supported services are: Sendgrid, Postmark, Mailgun, Mandrill

In `config/general.yml`:

```yaml
PRODUCTION_MAILER_RETRIEVER_METHOD: sendgrid # or postmark, mailgun, mandrill
```

### 2. Configure Third-Party Service

In your chosen third-party service you'll need to set the destination URL to:
```
https://actionmailbox:INGRESS_PASSWORD@example.com/rails/action_mailbox/sendgrid/inbound_emails
```

Making sure to correctly set the service, domain name and the ingress password.

For more help see [ActionMailbox
docs](https://guides.rubyonrails.org/action_mailbox_basics.html) for
configuration details for each service.

## Testing

Test ingestion locally:

```bash
# Via stdin
cat spec/fixtures/files/incoming-request-plain.eml | \
  bin/rails runner 'ActionMailbox::IncomingEmail.create_and_extract_message_id!($stdin.read)'
```
