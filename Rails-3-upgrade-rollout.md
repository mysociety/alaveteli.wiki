1. Prepare a wdtk-pre-0.10 branch that we can fall back to
1. Take a database dump of the original site
1. Load the dump into another schema - 'foi-backup', verify that it's usable
1. Upgrade the site to the Rails 3 version (0.10)
1. If a catastrophic problem *that affects the data in the database* is discovered:
    1. Bring down the site with `mysociety vhost stop www.whatdotheyknow.com`
    1. Switch site config to point at 'foi-backup'
    1. Run a script to replay all incoming email since the last found in incoming_messages
    1. Run a script to update the 'foi-backup' outgoing_messages/info_requests tables with any new requests that have been created/messages sent in the time the upgraded code was runnning
    1. Change the secret token to invalidate session cookies
    1. Switch back to the wdtk-pre-0.10 branch
    1. Bring the site up again
1. If a catastrophic problem is discovered *that doesn't affect the integrity of data in the database*:
    1. Bring down the site with `mysociety vhost stop www.whatdotheyknow.com`
    1. Change the secret token to invalidate session cookies
    1. Switch back to the wdtk-pre-0.10 branch
    1. Bring the site up again