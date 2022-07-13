## Introduction
This page is designed to capture functional requirements for allowing users to escalate a complaint to an information rights regulator (e.g. the UK Information Commissioner, Scottish Information Commissioner in Scotland).

## Feature 1 - letting the regulator know about overdue requests
1. Currently, where a response is overdue the site sends a reminder email to the requester. The proposed new feature is that at this point the requester should be able to press a button to "Let the [name of the appropriate regulator] know that [name the public authority] has not responded to this request on time."
1. The feature should not exist for requests made to authorities that are not subject to such regulation (e.g. in the UK bodies not subject to FOI appear on the site). 
1. Pressing the button would display a standardised email (that the user cannot edit) and an option to press "send" or "cancel".
1. The email would go to the regulator cc the public authority and would appear on the thread just as with all other correspondence
1. The email would include a link to the request in question.
1. The feature would not be available if the request was hidden.
1. The feature should only be available if the current request status is _awaiting_response_
1. Sending the email should trigger a change of status to a new status called "the regulator has been informed that this request is overdue"
1. All correspondence from the regulator should appear on the thread using a different background colour to that used for correspondence from the requester and that used for correspondence from the public authority.
1. The requester should be allowed to correspond with the regulator once the regulator responds (or if the regulator fails to respond within twenty working days)

## Feature 2 - appealing to the regulator following an internal review
1. The proposed feature is to allow complaints to the regulator to be made through the site in the same way as site currently handles internal review requests and related correspondence.
1. The feature should not be available unless the request is in or has already gone through the awaiting '_internal_review_' status.
1. The feature should not be available if the request status is any of the following: _not_foi_, _vexatious_, _error_message_, _user_withdrawn_.
1. The feature should not exist for requests made to authorities tagged "**[foi_no](http://www.whatdotheyknow.com/body/list/foi_no)**", these bodies are not subject to FOI.
1. However, the feature should exist for requests made to authorities tagged "**[eir_only](http://www.whatdotheyknow.com/body/list/eir_only)**", as these bodies are subject to the Environmental Information Regulations ([Regulation 11 EIR 2004](http://www.legislation.gov.uk/uksi/2004/3391/regulation/11), [Regulation 16 EI(S)R](http://www.legislation.gov.uk/ssi/2004/520/regulation/16/made))
1. The feature should not be available if the request was hidden.
1. Sending the email should trigger a change of status to a new status called "waiting for a decision from the regulator".
1. All correspondence from the regulator should appear on the thread using a different background colour to that used for correspondence from the requester and that used for correspondence from the public authority.
1. The requester should be allowed to correspond with the regulator on the request thread from this point forward.

## UK specific issues
1. In most cases in the UK the name of regulator would be the Information Commissioner's Office. Some bodies are covered by the Freedom of Information (Scotland) Act 2002 and regulated by the Scottish Information Commissioner. All or almost all of these bodies are tagged with "**[scotland](http://www.whatdotheyknow.com/body/list/scotland)**".
1. "**[foi_no](http://www.whatdotheyknow.com/body/list/foi_no)**", is the tag used on WhatDoTheyKnow for bodies not subject to FOI. Other Alaveteli sites may use a different tag.
1. The ICO's email address for complaints is: icocasework@ico.org.uk.
1. The Scottish Information Commissioner's email address is: enquiries@itspublicknowledge.info.

## General technicalities that we may not want to address
1. Some requests will have "_gone_postal_" meaning the regulator cannot see the full correspondence trail.

## UK Technicalities that we may not want to address
1. Schools sometimes get longer than twenty working days to deal with FOI requests.
1. You cannot appeal to the Scottish Information Commissioner in [certain exceptional cases](http://www.legislation.gov.uk/asp/2002/13/section/48)(if your request was to [a procurator fiscal](http://www.whatdotheyknow.com/body/crown_office_and_procurator_fiscal_scotland), in some cases, the Lord Advocate, or the Scottish Information Commissioner themselves.)

## References
1. https://github.com/mysociety/alaveteli/issues/703
1. https://github.com/mysociety/whatdotheyknow-theme/issues/17