Ideally we'd be running on Ruby 1.9 and Rails 3.

However, this is quite a lot of work.  Rails upgrading should be doable, but is likely to be tedious, especially with respect to fixing the tests.

# What are the benefits?

* Ruby upgrade: apparently it's much faster.  Also, sane m17n.
* Rails upgrade: the version of TMail used in Rails 2.3.11 has a bug whereby it only returns the last "to" address of an incoming mail if it is addressed to multiple recipients. Rails 3 uses different mail-handling code, provided by the "mail" gem [[https://github.com/mikel/mail]].

# Process for upgrading Rails

See also [Upgrade to Rails 3 milestone](https://github.com/mysociety/alaveteli/issues?milestone=20&state=open)

```bash
  script/plugin install https://github.com/rails/rails_upgrade.git
```

* see http://www.arctickiwi.com/blog/upgrading-our-ror-app-to-rails-3
* and http://www.arctickiwi.com/blog/upgrading-to-rspec-2-with-ruby-on-rails-3

## Backporting

This is a list of major pain points encountered during the Rails 3 spike. We're hoping to backport fixes for these onto the Rails 2 version of Alaveteli to make the upgrade a bit smoother.

A good start is the [Upgrade to Rails 3 milestone](https://github.com/mysociety/alaveteli/issues?milestone=20&state=open).
 
* [Upgrade globalize](https://github.com/openaustralia/alaveteli/commit/a01611c61b27cbcbe046d2073c791a407743ace8)
* [Remove/replace interlock](https://github.com/openaustralia/alaveteli/commit/64a93911ebae4eaa2a1bc2b9e09d1468d77aadb9)
* [ApplicationMailer.create! is obsolete](https://github.com/openaustralia/alaveteli/commit/a7ea78d4ea4b69ad47969cca8ec6b1ff98cc5160)
* [DB migration issues](https://github.com/openaustralia/alaveteli/commit/0969c6997e3795fa8c2b0d77b283b9746369a0b8)

# Process for upgrading Ruby

See [Ruby 1.9 support milestone](https://github.com/mysociety/alaveteli/issues?milestone=19&state=open)