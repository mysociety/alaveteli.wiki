Placeholder to capture functional requirements for allowing users to escalate a complaint to an ombudsman (eg the Information Commissioner in the UK).

----

## Feature 1 - overdue requests
1. Currently, where a response is overdue the site sends a reminder email to the requester. The proposed new feature is that at this point the requester should be able to press a button to "Let the [name of regulator] know that [name the public authority] has not responded in time. 
1. In most cases the name of regulator would be the Information Commissioner but this would not apply in cases where the body was covered by the Freedom of Information (Scotland) Act 2002. All or almost all of these bodies are tagged with "[Scotland](http://www.whatdotheyknow.com/body/list/scotland)".
1. The feature should not exist for requests made to authorities tagged "[foi_no](http://www.whatdotheyknow.com/body/list/foi_no)", these bodies are not formally subject to FOI.
1. Schools sometimes get longer to deal with FOI requests but the code should not seek to deal with the full complexity of the rules.
1. Pressing the button would display a standardised email (that the user cannot edit) and an option to press "send" or "cancel".
1. The email would include a link to the request in question.
1. The ICO's email address is: casework@ico.gov.uk
1. Sending the email should trigger a change of status to a new status called "The [name of regulator] has been told that [name of authority] are late in providing a full response to this request.


##Feature 2 - following an internal review
1. The feature should only be available where the request has already gone through the 'awaiting internal review status' and where the request is not currently awaiting classification.
1.  ...
1. The feature should not exist for requests made to authorities tagged "foi_no", these bodies are not formally subject to FOI.
1. The ICO's email address is: casework@ico.gov.uk