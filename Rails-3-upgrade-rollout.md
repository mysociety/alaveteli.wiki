
1. Take a database dump of the original site
2. Check that the dump can be used to recreate the site with a new database, to assure us that the dump is usable
3. Upgrade the site to the Rails 3 version (0.10)
4. If a catastrophic problem is discovered:
        Bring down the site with mysociety vhost stop www.whatdotheyknow.com
        Dump the new database, in case it's needed for reference
        Drop the database and restore from the backup before the upgrade
        Run a script to replay all incoming email since the last found in incoming_messages
        Bring the site up again
