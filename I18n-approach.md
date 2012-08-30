Internationalising and localising the application will need unicode everywhere, a way of selecting locales in a nice way, and an i18n framework that handles localised strings, resources (e.g. images and css), entire pages (e.g. versions of FOI law in local jurisdiction), date/times, pluralisations and URLs.

# Unicode everywhere

* Ensure the database is unicode
* Be aware of [[problems regarding Ruby 1.8's i18n support|http://blog.grayproductions.net/articles/bytes_and_characters_in_ruby_18]] for multibyte character encodings:
 * String manipulation should be done using regexp (as these know unicode)
 * As there's only one global encoding switch, we need to make sure everything's in unicode before it reaches the system
* upgrading to ruby1.9 would make this a lot easier, as it has native unicode support throughout (including source code encoding support)

# selecting locales and URL L10n

The nicest way I've found of doing this so far is [[translate_routes|https://github.com/raul/translate_routes]], which both selects a locale based on the first part of the URL, and also allows you to [[localise the other URL parts|
https://github.com/mysociety/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a#diff-7]].

However, the way that the routes are currently configured, there would be extra work to localise every URL part (because the final part is often a function call at the moment).  For example, 

```ruby
    help.help_general '/help/:action', :action => :action
```


will need to be decomposed into 

```ruby
    help.help_about '/help/about', :action => 'help'
    help.help_about '/help/contact', :action => 'contact'
    # ...etc...
```

# i18n framework

The built-in i18n framework uses syntax like:

```rhtml
  <h1><%=t :homepage_heading %></h1>
```

([[here's an example|https://github.com/mysociety/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a#diff-3]])

Translations live in a set of ```YAML``` files which can be structured how you want (with a bit of tweaking).

This system is far from ideal.  The ```YAML``` format is unstructured and the assumption is that message ids are opaque strings.  It is far preferable to use GNU ```gettext```, allowing us to ```_('Just translate my damn text!')``` and giving the benefits of the ```PO``` format: fuzzy strings, marking deprecated strings, and allowing use of a wide range of standard translation tools and services like [[http://transifex.net]].

There is a ```gettext```-based implementation for Rails called [[gettext_i18n_rails|https://github.com/grosser/gettext_i18n_rails]], which I propose using.

One downside to this system is that it doesn't support string interpolation out of the box.  In the standard Rails i18n, we can use a tag like ```rhtml <%=t "Welcome to {{sitename}}!", => :sitename = 'MySite' %>```; this isn't supported by ```gettext_i18n_rails``` out of the box.  String interpolation is important to provide context to translators in certain cases.  This functionality will need to be added to ``gettext_i18n_rails```.

# Datetimes

Quite well supported out of the box.  [[Define them in a YAML file|https://github.com/mysociety/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a#L8R21]] and [[call them by name|https://github.com/mysociety/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a#diff-2]].

# Resources

A naive (but perhaps correct?) way of doing this is to put the locale into the path to the resource, [[like this|https://github.com/mysociety/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a#L5R100]].

# Entire pages

The default implementation allows you to make different versions of the same template, containing the locale code, e.g. [[app/views/help/about.es.rhtml|https://github.com/mysociety/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a#diff-4]].

# Pluralisation

Not one I've looked at in great depth yet.  I think the ```Globalize2``` plugin helps somewhat with this, or possibly the ``gettext_i18n_rails```.  Sounds like the default, built-in implementation is slightly broken.  

# Localising data

Much of the application data will also need localising.  For example, a request in Kosovo may be in or Albanian, English or Serbian.  At the least, the software should support tagging such content (requests, incoming and outgoing messages, comments, and public bodies) with its locale.  Preferably, the software should also support multiple translations of the same content, potentially with a facility to request a translation.

Two options are [[http://iain.nl/2008/09/plugin-translatable_columns/]] and [[https://github.com/joshmh/globalize2]]

# Scope of work

<table width="50%">
 <tr>
  <td>Implement string interpolation for ``gettext_i18n_rails```</td><td>1</td>
 </tr>
 <tr>
   <td>Convert strings in templates (101 of them) to gettext calls</td><td>10</td>
  <tr>
   <td>Convert entire localisable pages (perhaps 10) to locale-aware versions</td><td>1</td>
  </tr>
<tr>
   <td>Convert relevant image resources (i.e. any images with text in) to locale-aware versions</td><td>1</td>
  </tr>
<tr>
   <td>Alter data models so that locale is tracked</td><td>2</td>
  </tr>
<tr>
   <td>(possibly) support alternate translations of data items</td><td>2</td>
  </tr>
<tr>
   <td>Tests etc</td><td>2</td>
  </tr>
<tr>
   <td>Document L10n process; write scripts to automate new translation requests etc as far as possible</td><td>2</td>
  </tr>
 <tr>
  <th>Total</th><th>21</th>
 </tr>
</table>

# Useful Links
* There's some experiments around these in the [[i18n-seb branch|https://github.com/mysociety/alaveteli/tree/i18n-seb]] -- see [[this commit|https://github.com/mysociety/alaveteli/commit/da59438d573038ff5fa71a88099bef2dae658d5a]]
* Rowan (from New Zealand, of http://fyi.org.nz) already did a lot of i18n work [[in his fork|https://github.com/wombleton/fyi]] -- hist feedback will be essential.
* [[series of blog articles about character encodings in Ruby|http://blog.grayproductions.net/categories/character_encodings]]
* [[core rails i18n implementation|http://guides.rubyonrails.org/i18n.html]]
* [[tranlate_routes plugin|https://github.com/raul/translate_routes]
* [[Globalize2 plugin|https://github.com/jodosha/globalize2]] -- allows custom pluralization logic, L10n models, fallbacks for locale, a path loader that allows nicer layout of yml files, and a logger that helps you track missing translations
* [[a database-based backend to consider|https://github.com/Antti/i18n_backend_database]]
* [[a plugin to select locale based on browser settings|https://github.com/iain/http_accept_language]]