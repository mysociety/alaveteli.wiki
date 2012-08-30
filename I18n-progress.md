# Where we're at

The
[[i18n-gettext-seb|https://github.com/mysociety/alaveteli/tree/i18n-gettext-seb]]
branch is the work in progress for i18n of alaveteli using gettext.

Documentation will appear at some point...

It currently has

* An internationalized homepage using gettext calls like
  ```_('msgid')``` and pub```n_('msgid')```
* A set of translations for the "es" locale (in a made-up language)
* Internationalized routes (the URL is translated)
* Localized "about us" page as an example of an entire different page
  for a different locale
* Localized logo etc
* Internationalized model for PublicBodies

# Screenshots

[[/home.png|frame|alt=Home page, in English]]
[[/home-es.png|frame|alt=Home page, in Seblish (at URL /es)]]
[[/auth-edit-es.png|frame|alt=Editing a public body in Seblish (at URL /es/admin)]]
[[/auth-edit-en.png|frame|alt=Same thing in English]]
[[/search.png|frame|alt=Search results in Seblish]]
