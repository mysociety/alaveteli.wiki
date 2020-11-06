Scratchpad document for enabling Alaveteli Pro.

## `ENABLE_ALAVETELI_PRO`

Main documentation at https://alaveteli.org/docs/pro/

- [ ] Configure [POP poller](https://alaveteli.org/docs/customising/config/#production_mailer_retriever_method)
  * Requires a [Virtual Mailbox Service](https://wiki.mysociety.org/wiki/Virtual_Mailbox_Service) if running on mySociety infrastructure
  * We haven't had experience of running this outside of mySociety infrastructure yet, but we've [written some guidance](https://alaveteli.org/docs/installing/email/).
- [ ] ~Create `pro`, `pro_admin` roles~
  * _Should_ be done automatically since [#4029](https://github.com/mysociety/alaveteli/issues/4029)
- [ ] Decide on [self-service access or invite-only](https://alaveteli.org/docs/pro/#signup-options)
- [ ] [Translate](https://alaveteli.org/docs/pro/#translations) the Alaveteli Pro resource on Transifex
- [ ] [Translate](https://alaveteli.org/docs/pro/#translations) the `/help/pro` page
- [ ] [Configure](https://alaveteli.org/docs/pro/) pro-related settings
- [ ] Create [Notifications Daemon](https://alaveteli.org/docs/pro/#configuration-settings)
- [ ] [Create first `pro_admin`](https://alaveteli.org/docs/pro/#assigning-your-first-pro-admin) through the console

## `ENABLE_PRO_PRICING`

Main documentation at https://alaveteli.org/docs/pro/pricing. Requires `ENABLE_ALAVETELI_PRO`.

- [ ] Translate /pro/pages/legal
  * Missing from docs ([#5836](https://github.com/mysociety/alaveteli/issues/5836))
- [ ] [Create Stripe account](https://alaveteli.org/docs/pro/pricing/#stripe-configuration)
- [ ] Activate Stripe account
- [ ] [Generate Stripe API keys](https://alaveteli.org/docs/pro/pricing/#api-keys)
- [ ] Set `STRIPE_PUBLISHABLE_KEY` and `STRIPE_SECRET_KEY` in `config/general.yml`
- [ ] [Create Stripe webhook](https://alaveteli.org/docs/pro/pricing/#webhook-endpoint) `bin/rails stripe:create_webhook_endpoint`
- [ ] Set `STRIPE_WEBHOOK_SECRET` in `config/general.yml`
- [ ] (Recommended) [Set `STRIPE_NAMESPACE`](https://alaveteli.org/docs/pro/pricing/#using-a-namespace)
- [ ] Set `ISO_CURRENCY_CODE`
  * Missing from docs ([#5831](https://github.com/mysociety/alaveteli/issues/5831))
- [ ] Set `STRIPE_TAX_RATE`
  * Missing from docs ([#5832](https://github.com/mysociety/alaveteli/issues/5832))
- [ ] Create a [Stripe Product](https://alaveteli.org/docs/pro/pricing/#setting-up-the-subscription-product)
- [ ] Create a recurring, single tier pricing plan with ID of `pro`
- [ ] (Optional) [Create](https://alaveteli.org/docs/pro/pricing/#creating-coupons) and set `PRO_REFERRAL_COUPON`
- [ ] Set up [Stripe email notifications](https://alaveteli.org/docs/pro/pricing/#stripe-email-notifications)
- [ ] Turn on "3D Secure" and "Successful payments" email notifications
  * Missing from docs ([#5838](https://github.com/mysociety/alaveteli/issues/5838))
- [ ] Create always-free admin coupon
- [ ] Manually give admins pro accounts
  * Missing from docs ([#5837](https://github.com/mysociety/alaveteli/issues/5837))
- [ ] **TODO** Convert existing Pro users to subscriptions (if they were using invite-only / non-payment self-serve)
