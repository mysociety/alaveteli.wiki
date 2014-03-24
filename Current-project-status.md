As of June 2013:
* A list of international Alaveteli installs (including non-Alaveteli help-you-do-FOI websites): [[List of FOI websites and projects]]
* The software can be installed on a Linux server by a reasonably experienced developer with an hour or two's work
* There are translations in [16 languages](http://www.transifex.net/projects/p/alaveteli/resource/apppot/) and counting
* The internationalised software has been production tested for a while and is considered stable
* We're working on an [[adminstrator's manual]] which describes how a typical Alaveteli site is run.  It takes a fair bit of moderation, customer support and policy development to maintain a successful FOI site.
* We have successfully customised the software for various jurisdictions, but the implementations are brittle.  We need to learn from previous customisations, improve the patterns, and document them.
* To understand the localisation requirements, we are maintaining an overview of [[legislation in different jurisdictions]].  Please add notes about your country here.
  * In particular, it may be possible/desirable to create a [[rules engine for statuses]]
* Longer term, it would be interesting to consider migrating document storage and conversion to [[DocumentCloud|Improved-document-conversion]]

## Long term goals - to inform sprint structures

As of August 2013 the Alaveteli team has started to work in two week sprints. There are three long term goals which will be used to shape the fortnightly issue triaging sessions.
* By August 2014 there should be ten global deployments that are clearly successful, in terms of requests, users, traffic, buzz and so on.
* ~~By January 2014 install scripts should exist that work reliably on a clean installation of the current stable release of Debian and LTS release of Ubuntu, and there should be a current working AMI as well.~~
* By January 2014 WhatDoTheyKnow should have an improved user experience, more features to support the volunteer maintainers, and should be in the process of being handed over to mySociety's UK projects team.



## Short term roadmap - in suggested order of descending priority
* ~~Merging current outstanding pull requests~~
* Hide individual attachments https://github.com/mysociety/alaveteli/issues/1005	 
* ~~Hiding individual responses https://github.com/mysociety/alaveteli/issues/209~~	
* Reworking the caching	https://github.com/mysociety/alaveteli/issues/728 and https://github.com/mysociety/alaveteli/issues/1006
* Responsive redesign	https://github.com/mysociety/alaveteli/issues/472 and https://github.com/mysociety/alaveteli/issues/546
* ~~Stats page https://github.com/mysociety/alaveteli/issues/76~~
* Tagging of requests	https://github.com/mysociety/alaveteli/issues/67, https://github.com/mysociety/alaveteli/issues/24, https://github.com/mysociety/alaveteli/issues/222, https://github.com/mysociety/alaveteli/issues/20 but we really need to write a spec of what we could implement
* Speed improvements https://github.com/mysociety/alaveteli/issues/1010
* ~~Uganda deployment https://github.com/mysociety/alaveteli/issues/1009~~
* ~~Easier install scripts https://github.com/mysociety/alaveteli/issues/1008~~
	
### Development requests from InfoProVsechny
* Accent-independent search 
* ~~Batch requests feature~~	
* More support for internal review & complaints processes - including timeline alerts	

## Sprints

### Think of/discuss in every sprint
1.  Something to improve or measure performance
2.  Something to pay technical debt
3.  Can we resolve at least one problem from one of our redeployers
4.  Should we releasing a new version
5.  Can we improve the design/UX?
6.  Can we deliver an improvement to help the WDTK volunteers
7.  Are there any commercial needs that need sorting?
8.  What is the next 'big feature'?
9.  Is there anything we could do to help with a deployment that otherwise won't happen?
10. Is there anything we should tell Myf about?

###Sprint 16
Duration 24 March to 7 April

**Notes from start of sprint**

**What happened during the sprint?**

**Questions to ask at the end of the sprint**

###Sprint 15
Duration 10 March to 24 March

**Notes from start of sprint**
* No review of the sprint because of vacation
* We didn't properly use the checklist because we were focusing on partner priorities

**What happened during the sprint?**

**Questions to ask at the end of the sprint**


###Sprint 14
Duration 24th Feb 2014 to 10 March

###Sprint 13
Duration 10th Feb 2014 to 24th Feb 2014

**Notes from start of sprint**

**What happened during the sprint?**

**Questions to ask at the end of the sprint**

* Is the project suffering from lack of development time.

###Sprint 12
Duration 27th Jan 2014 to 10th Feb 2014

**Notes from start of sprint**
* Might need to look at memory consumption in either this sprint, or one soon
* Maybe we should tidy the names of attachments, as indexed by Google


**What happened during the sprint?**

**Questions to ask at the end of the sprint**


###Sprint 11 
Duration: 13th Jan 2014 to 24th Jan 2014

**Notes from start of sprint**
* What should we be doing for Uganda, South Africa, Croatia, Czech Republic? check international spreadsheet
1.  Czech group happy for us to role out batch request
2.  Uganda - needs us to improve message folding, which should make it into this sprint
3.  ZA - nothing heard so far
4.  Croatia - nothing recently
5.  Total 10 dev days and 4-5 doc days available for this sprint.

* Q. What's the plan for documentation improvement? A.  Dave W to work on this.


* Days available - Mark 5, Louise 5, Dave ?, Martin 0

**What happened during the sprint?**
* Work to make the deployment process smoother, involving updating the general deploy script
* Hungarian site runner wants to upgrade. The person running this site has pointed out translation improvements are needed.
* Bug uncovered related to 0/1/2014 email date stamp

**Questions to ask at the end of the sprint**
* n/y/k



###Sprint 10
Duration: 30th Dec 2013 to 10th Jan 2014

**Notes from start of sprint**

Days available for this sprint: 6 for Mark, 3 for Louise.

**What happened during the sprint?**
* n/y/k

**Questions to ask at the end of the sprint**
* Has the request list caching made a difference to performance?
* Is there any evidence that the robots.txt ever made a difference?


### Sprint 9 
Duration: 16th Dec 2013 to 30th Dec 2013

**Notes from start of sprint**
* None

**What happened during the sprint?**

Post-hoc summary of sprint: Only have 3 or 4 days each. Mark spent most of that working on the deploy issues, so that there isn't too much downtime at each deploy. More work required in this sprint, and either Matthew or Louise.

Over the holidays a couple of requests came up. One team wants some static content updating on their site, so that needs doing soon. Second group is having performance problems on their Amazon instances. Mark will enter into discussions with them about what to try. Also CFOI request came in. And a third from .ua , trying to find bugs in deployment. 

**Questions to ask at the end of this sprint**

All questions moved to next sprint because not enough people were present


-------------
**Sprint 8 Checklist**
* Check again to see if the varnish caching improvements reduced the load time of the homepage.
* How happy are the partners, after these calls?
* Are there now unambiguous signs of progress on the performance improvements?
* Are we now two weeks away from the WDTK test dev vhost being circulated?
* How do we determine what 'fast enough' is for this site, or any other?
* What is the A/B testing plan?
* What is the UA situation?
* What effect did changing Robots.txt have
* How happy are the partners?
* How did the last release go?


**Sprint 7 Checklist**

* Did WDTK traffic show 10% or greater growth year on year? If not, what actions should we take?
Yes - 15%
* Are we now within two weeks of the new WDTK design running more-or-less complete on a dev vhost?
No - probably further away than this.
* How are load times looking on WDTK now?
Spotted that hardly anything was being cached in varnish because of a cookie related architecture change. However this improvement is hard to quantify. Might show up in Google analytics - looks as if average homepage loading times have fallen. Let's keep an eye on this. 

* Does the next Rails upgrade have significant implications for the likelihood that we can meet our January goals?

If we go with the suggestion of doing 'the easy bit' not the 'moving code from where it is' bit that should take less than a couple of days. So no, in short. 

* What do third parties think of the improved install experience?

So far, two bits of feedback, both positive. A user tried the vagrant file and said it worked. Another user is interested in hacking - failed first time (ruby gem server problem) but worked second time. 