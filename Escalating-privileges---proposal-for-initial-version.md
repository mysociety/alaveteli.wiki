#Goals

The goals for later versions will be to help with the administrative burden.  The initial version will be focused on improving the quality of requests.  We should:

* Encourage good quality questions
    * ...but without censoring anything
* Specify and implement a first version release promptly
    * ...but ensure we provide solid foundation for future iterations

#Tactics:
* Make good quality questions stand out throughout the system
* Conversely, make bad quality questions less visible
* Provide incentives to people to ask good quality questions in the form of privileges

#Specifically:
* Provide upvote and downvote buttons for requests.  When a request is marked down, include a small "reasons" text field.
    * On Authority pages and Search pages, list only requests with a score of more than 0 unless explicitly asked otherwise via some UI widget (TBC)
    * On Home page, list only recent requests with a score of more than 1
    * On requests with a score of less than 1, include a banner that says "This request has been marked down by other site users for the following reasons"
        * and link to page that describes what makes a good quality question
* Feature one or two "recent interesting questions" on the homepage, with a photo, etc.  Like http://change.org
* Incentives: 
    * Privileges: privileges should be making multiple requests, the ability to vote, and the ability to comment
        * Users with negative points can't make any requests
        * Users with 0 points can only make one request per day
        * Users with 1 point can make up to 5 requests per day
        * Users with 20 points can make up to 20 requests per day
        * Users with 5 points can comment on requests
        * Users with 15 points can vote requests and comments up
        * Users with 30 points can vote requests and comments down
    * Points can be earned or lost by:
        * Filling in your profile (+1)
        * Having a request voted up (+5)
        * Having a request that's been voted up at least once enter a finished state  (successful, unsuccessful) (+3)
        * Having comments voted up (+1)
        * Having requests voted down (-2)
        * Having comments voted down (-1)
