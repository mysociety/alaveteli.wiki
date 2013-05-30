1. Prepare a wdtk-pre-0.11 branch or commit hash that we can roll back to
1. Bump the version number in the release/0.11 branch
1. Merge the release/0.11 branch into the wdtk branch
1. Tag whatdotheyknow-theme with 'use-with-alaveteli-0.11'
1. Upgrade the site to the Rails 3 version (0.11)
    1. Bring down the site
    1. Defer incoming email with Exim 75 response
    1. `rm -rf alaveteli/vendor/plugins/whatdotheyknow-theme`
    1. Deploy the site with `sudo mysociety vhost www.whatdotheyknow.com`
    1. `rm -rf alaveteli/vendor/rails-locales`
1. If a catastrophic problem *that affects the data in the database* is discovered:
    1. Bring down the site with `mysociety vhost stop www.whatdotheyknow.com`
    1. Defer incoming mail with Exim 75 response.
    1. Run a script to reparse all incoming mail since the upgrade or otherwise repair the damage
    1. Change the secret token to invalidate session cookies
    1. Switch back to the wdtk-pre-0.11 branch
    1. Bring the site up again
1. If a catastrophic problem is discovered *that doesn't affect the integrity of data in the database*:
    1. Bring down the site with `mysociety vhost stop www.whatdotheyknow.com`
    1. Change the secret token to invalidate session cookies
    1. Switch back to the wdtk-pre-0.11 branch
    1. Bring the site up again