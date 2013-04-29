1. Take a database dump of the original site
2. Load the dump into another schema - 'foi-backup', verify that it's usable
3. Upgrade the site to the Rails 3 version (0.10)
4. If a catastrophic problem _that affects the data in the database_ is discovered:
    1. Bring down the site with mysociety vhost stop www.whatdotheyknow.com
    2. Switch site config to point at 'foi-backup'
    4. Run a script to replay all incoming email since the last found in incoming_messages
    5. Bring the site up again
