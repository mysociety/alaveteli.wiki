This is a checklist of things to do in order to make a new release of alaveteli, which involves creating a release branch according to the git flow model, updating translations, and letting various people know. For more details on translation, see [the translation documentation](https://github.com/mysociety/alaveteli/blob/master/doc/TRANSLATE.md). For more details on git flow, see [this description](http://nvie.com/posts/a-successful-git-branching-model/).

The process begins when the `rails-3-develop` branch (almost) reflects the desired state of the new release.

# Before the release candidate date

* - [ ] Pick a date for the release branch to be cut ("release candidate date")
* Make an [announcement](https://www.transifex.com/projects/p/alaveteli/announcements/) to the translators that they should ensure they have any pending translations saved in Transifex before the release candidate date
* Make an announcement to the developers that all new strings should be committed before the release candidate date

# On the release candidate date

* Update the new relic gem if needed (`bundle update newrelic_rpm`)
* Run `script/test-vagrant-provisioning` for all the supported operating systems to make sure there haven't been dependency/install regressions
* Download (`tx pull -a -f`) the current translations ([Install transifex-client](http://docs.transifex.com/developer/client/setup))
* Convert the translations to a standard msgmerge format (`bundle exec rake gettext:clean`) and commit them (important: there's no revision history in Transifex!)
* Check the translations for XSS insertion
* You should also commit these translations to a hotfix for the previous version, so they are preserved against the last known good msgids. This needs to be done **before pushing the new strings** for translation.
* Regenerate the POT file and individual PO files for each language, using `bundle exec rake gettext:store_model_attributes`, followed by `bundle exec rake gettext:find` (If the latter only creates the file `locale/im-config.pot` then [you need to unset the `TEXTDOMAIN` environment variable](https://github.com/grosser/gettext_i18n_rails/issues/110) and try again.)
* Reupload (`tx push -s -t --skip`) the POT and PO files to Transifex from the current development branch

  _NOTE:_ Transifex don't support `en_UG`, so you get what looks like an error when pushing the translations:

```
Pushing translations for resource alaveteli.apppot:
Pushing source file (locale/en/app.po)
Pushing 'aln' translations (file: locale/aln/app.po)
Pushing 'en_UG' translations (file: locale/en_UG/app.po)
Exception: Not Found
```

* Re-pull from Transifex to remove the fuzzy strings from the local PO files (check `locale/en_UG/app.po` as it seems to be ignored by Transifex)
* Clean the pulled files (`bundle exec rake gettext:clean`) and commit.
* Create the release branch from the `rails-3-develop` branch - call it `release/[release number]`
* Send a message to the [dev group](http://groups.google.com/group/alaveteli-dev) to let people know they can try the release branch
* Test/fix the release...

# On the release date

* Make sure that all dependent themes (alavetelitheme, whatdotheyknow-theme) have master branches that are compatible with the release branch
* Tag all the dependent themes with a `use-with-alaveteli-x.x.x` tag
* Download and commit all the current translations to the current release branch
* Add a description of the release to the [Changes](https://github.com/mysociety/alaveteli/blob/rails-3-develop/doc/CHANGES.md) file in the release branch - this should include:
   * Are there any migrations?   
   * Is commonlib updated?
   * Are templates changed? (needs a note for people who customise them in their theme)
   * Anything else re-users need to know?
* Update the `ALAVETELI_VERSION` constant in the release branch.
* Update the current version in `doc/CHANGES.md`
* Merge the release branch into `master`
* Tag that commit on the master branch with the release number
* Merge the release back into the `rails-3-develop` branch
* Send a message to the [dev group](http://groups.google.com/group/alaveteli-dev) with a link to the Changes file
* Delete any topic branches that have been now merged to master (find candidates with `git branch --merged master`)
* Update the AMI
* Tweet and/or blog about the new release!