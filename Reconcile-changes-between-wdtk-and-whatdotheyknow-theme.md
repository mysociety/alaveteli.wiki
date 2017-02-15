# Deploying WDTK

<sup>If you've never done this before, or never used `diff-theme-override` with vim, I've made a [screencast](https://youtu.be/TdwWzqXsg6o) of me going through it.</sup>

- Ensure local `master`, `wdtk` and `develop` branches are up to date with `origin` in your local alaveteli checkout
- Ensure local `master` and `develop` branches are up to date with `origin` in your local whatdotheyknow-theme checkout

- Ensure whatdotheyknow-theme `develop` [is up to date](https://github.com/mysociety/whatdotheyknow-theme/compare/develop...master) with whatdotheyknow-theme `master`

- Switch your current alaveteli theme to whatdotheyknow-theme (`script/switch-theme.rb whatdotheyknow-theme && bundle exec rake assets:clean`)

- Check out `develop` in both alaveteli and whatdotheyknow-theme

- SSH to vagrant (if thats where your dev version is)

- Reconcile views/overrides between alaveteli and whatdotheyknow-theme:

```
find $(script/current-theme -v) -type f -name "*.erb" -exec \
  script/diff-theme-override -d "vim -d" {} \; 2>/dev/null
```

- Commit changes to whatdotheyknow-theme, push and [review](https://github.com/mysociety/whatdotheyknow-theme/compare/master...develop).

- Review [changes](https://github.com/mysociety/alaveteli/compare/wdtk...develop) between alaveteli `wdtk` and `develop`. Consider that you're about to deploy these to production.

------

- Merge `develop` in to `wdtk` in alaveteli and push
- Merge `develop` in to `master` in whatdotheyknow-theme and push
- Deploy WDTK
