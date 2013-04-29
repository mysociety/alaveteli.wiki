1. Take a database dump of the original site
2. Load the dump into another schema - 'foi-backup', verify that it's usable
3. Upgrade the site to the Rails 3 version (0.10)
4. If a catastrophic problem *that affects the data in the database* is discovered:
    1. Bring down the site with mysociety vhost stop www.whatdotheyknow.com
    2. Switch site config to point at 'foi-backup'
    4. Run a script to replay all incoming email since the last found in incoming_messages
    5. Run a script to update the 'foi-backup' outgoing_messages/info_requests tables with any new requests that have been created/messages sent in the time the upgraded code was runnning
    6. Bring the site up again
