Ideally we'd be running on Ruby 1.9 and Rails 3.

However, this is quite a lot of work.  Stable debian/ubuntu releases are still on Ruby 1.8.  Rails upgrading should be doable, but is likely to be tedious, especially with respect to fixing the tests.

# What are the benefits?

* Ruby upgrade: apparently it's much faster.  Also, sane m17n.
* Rails upgrade: 

# Process for upgrading Rails
```bash
  script/plugin install https://github.com/rails/rails_upgrade.git
```
 * see http://www.arctickiwi.com/blog/upgrading-our-ror-app-to-rails-3
 * and http://www.arctickiwi.com/blog/upgrading-to-rspec-2-with-ruby-on-rails-3
 
# Process for upgrading Ruby

??