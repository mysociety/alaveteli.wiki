[mailing list thread on this subject](https://groups.google.com/group/alaveteli-dev/browse_thread/thread/e745e27bd6367dcc)

The following is a starting point for requirements for an embargo feature enhancement for Alaveteli.  This would allow requests to be kept hidden for a certain period until the information has been received and the requester no longer requires exclusivity over the request.  Usually required by journalists, and others such as campaign groups or MP’s researchers who mostly don’t use WhatDoTheyKnow because they want to be able to preserve their scoops. This means we don’t get as many FOI requests and responses in the site as we could otherwise have.

Please update this page with any further suggested features!


Some previously received suggestions for implementing this:

* "dead mans switch" option, where the request would automatically be made public after XX days (eg 60/90) of the request being sent out / reply received, unless the user specifically extended it (or asked us to extend and we agree)
    * *This could have decreasing time periods for each reset, e.g. initially 30 days, then 20, 10, and then 5 each time -- Seb*
    * *Or when they make the request, ask "what date do you estimate you will publish your story?" and then pester them after this date (and never allow it to be more than 30 days in the future). -- Seb*
* grant full control to embargo users to allow them to hide/show their own requests
* credit limit to allow users to have restricted number of embargoed requests (eg set to -1 for unlimited, 0 for none and xx for a set amt), eg for a PAYG charging mechanism

What embargo users would want to be able to see:

* My embargoed requests - separate sortable list of requests (eg by date) 
* No of credits remaining

What embargo users would want to be able to do:

* New request workflow to have an embargo flag & release date option
* Toggle visibility of own embargoed requests
* Extend the auto-visibility date of own embargoed requests
* Share embargoed requests with other wdtk users who would gain visibility
    * *I'm not sure the amount this would get use would warrant the extra work -- or I don't fully understand the use case --- Seb*
    * *This would be allow journos to share their requests with colleagues from the same company, or eg if they're collaborating on a data-led project with a scraperwiki dev -- Alex*
* Request more embargo credits or email alerts for credit expiry

What normal users would see:

* "xx embargoed requests have been made to this authority" or a placeholder stub link (eg using the request id for url)
* stub request page, with "This request will be made visible on dd/mm/yyyy", "Notify me when this request is published" Email/RSS, etc
   * *As currently implemented, the request URL would give away information -- perhaps just keep it completely hidden?  Not sure the use of a stub page which has no useful information on it.  Also a journo might consider the very fact that they've made a request to be secret -- Seb*
   * *I think there needs to be a little visibility of the fact that embargoed requests are being made.  The request URLs would be in the form /request/info_request.id rather than request/info_request.url.  We'd need to switch off the redirect function though.  The stub page would be used to subscribe to it @ request level.  We could also use the blank space to advertise the embargo feature, or even sell the space for adverts about the embargoer's company.  -- Alex*
* search feature for previously or currently embargoed requests - tags could be used for this?
   * *Or just a feed of recently unembargoed requests -- Seb*

Admin features:

* View/Edit user status to grant or revoke embargo rights (& credits)
* Revoke embargo rights to bulk reveal all embargoed requests and/or leave them as they are
* Override and/or embargoed request visibilty and auto-reveal date via Admin Request page
* subset of admin request list page to show just embargoed requests
* main admin request list page to show embargo flag & expiry date in table 
