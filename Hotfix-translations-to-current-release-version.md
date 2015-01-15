```sh
$ git checkout -b hotfix/{{ALAVETELI_VERSION++}}
$ tx pull -a -f && bundle exec rake gettext:clean && git add locale && git commit -m 'Update translations'
# bump ALAVETELI_VERSION
$ git add config/initializers/alaveteli.rb
$ git commit -m 'Bump version'
```