```sh
$ cd alaveteli-themes/asktheeu-theme
$ tx pull -a -f
$ THEME=asktheeu-theme bundle exec rake gettext:clean_theme
# Check translations
$ git commit locale-theme -m 'Update translations'
```