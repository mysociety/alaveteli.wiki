Internationalising and localising the application will need unicode everywhere, a way of selecting locales in a nice way, and an i18n framework that handles localised strings, resources (e.g. images and css), entire pages (e.g. versions of FOI law in local jurisdiction), date/times, pluralisations and URLs.

# Unicode everywhere

* To do this sanely, we'll probably want to [[upgrade to ruby1.9|upgrade rails and ruby]], which could make things complicated
* We'll also want to consider source code encoding wherever relevant e.g. 
```
cl
 # -*- encoding: utf-8 -*-
```
* Ensure the database is unicode

# selecting locales and URL L10n

The nicest way I've found of doing this so far is [[translate_routes|https://github.com/raul/translate_routes]], which both selects a locale based on the first part of the URL, and also allows you to [[localise the other URL parts|
https://github.com/sebbacon/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a#diff-7]].

However, the way that the routes are currently configured, there would be extra work to localise every URL part (because the final part is often a function call at the moment).

# i18n framework

The [[http://guides.rubyonrails.org/i18n.html|default ruby i18n framework]] means that instead of writing something like 

```html
 <h1>Make or explore Freedom of Information requests</h1>
```

We'll write 

```rhtml
  <h1><%=t :homepage_heading %></h1>
```

([[here's an example|https://github.com/sebbacon/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a#diff-3]])

Translations live in a set of ```YAML``` files which can be structured how you want (with a bit of tweaking).

It may be worth considering instead using a ```gettext```-based implementation like [[gettext_i18n_rails|https://github.com/grosser/gettext_i18n_rails]]?  In particular, so we can source translations using a nice tool like [[http://transifex.net]].  There's a guide to getting started with gettext [[here|http://szeryf.wordpress.com/2009/03/07/finally-getting-gettext-to-work-with-rails-22/]].

# Datetimes

Quite well supported out of the box.  [[Define them in a YAML file|https://github.com/sebbacon/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a#L8R21]] and [[call them by name|https://github.com/sebbacon/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a#diff-2]].

# Resources

A naive way of doing this is to put the locale into the path to the resource, [[like this|https://github.com/sebbacon/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a#L5R100]], but maybe there's a better way?

# Entire pages

The default implementation allows you to make different versions of the same template, containing the locale code, e.g. [[app/views/help/about.es.rhtml|https://github.com/sebbacon/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a#diff-4]].

Question -- is there a 1:1 mapping between locales and legal jurisdictions?  If not, how to support that?

# Pluralisation

Not one I've looked at in great depth yet.  I think the Globalize2 plugin helps somewhat with this.  Sounds like the default, built-in implementation is slightly broken.

# Useful Links
* There's some experiments around these in the [[i18n-seb branch|https://github.com/sebbacon/alaveteli/tree/i18n-seb]] -- see [[this commit|https://github.com/sebbacon/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a]]
* Rowan (from New Zealand, of http://fyi.org.nz) already did a lot of i18n work [[in his fork|https://github.com/wombleton/fyi]] -- hist feedback will be essential.
* [[series of blog articles about character encodings in Ruby|http://blog.grayproductions.net/categories/character_encodings]]
* [[core rails i18n implementation|http://guides.rubyonrails.org/i18n.html]]
* [[tranlate_routes plugin|https://github.com/raul/translate_routes]
* [[Globalize2 plugin|https://github.com/jodosha/globalize2]] -- allows custom pluralization logic, L10n models, fallbacks for locale, a path loader that allows nicer layout of yml files, and a logger that helps you track missing translations
* [[a database-based backend to consider|https://github.com/Antti/i18n_backend_database]]
* [[a plugin to select locale based on browser settings|https://github.com/iain/http_accept_language]]