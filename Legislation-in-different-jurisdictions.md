*Note that [[Legislationline|http://www.legislationline.org/topics/topic/3]] has translations of various FOI laws.  Not Kosovo though!*
https://github.com/sebbacon/alaveteli/wiki/Legislation-in-different-jurisdictions/_edit
# Question: How do "overdue" and other parameters vary between jurisdictions?
##United Kingdom

**England, Wales and Northern Ireland:** [[Environmental Information Regulations 2004|http://www.legislation.gov.uk/uksi/2004/3391/contents/made]] (EIR), [[Freedom of Information Act 2000|http://www.legislation.gov.uk/ukpga/2000/36/contents]]
**Scotland:** [[Environmental Information (Scotland) Regulations 2004|http://www.legislation.gov.uk/ssi/2004/520/contents/made]] (EIRs), [[Freedom of Information (Scotland) Act 2002|http://www.legislation.gov.uk/asp/2002/13/contents]] (FOISA).


Authorities must respond 'promptly' but in any case not later than [[20 working days|http://foiwiki.com/foiwiki/index.php/Freedom_of_Information_Act_2000#Timelines]] from the day the request was received, with some exceptions that we don't bother working around in the code.  There are [[differences between FOISA and FOI|http://www.itspublicknowledge.info/nmsruntime/saveasdialog.asp?lID=411&sID=105]], and [[differences between EIRs and FOISA|http://www.itspublicknowledge.info/Law/EIRs/EIRsDifferencesEIRSandFOISA.asp]] however these are not significant enough for the code to need changing.

In the software, we also have a concept of "very overdue", which we have set at 40 days for all bodies except schools, which have 60 days.

# Question: How do we deal with multiple legislations in a single jurisdiction?

Are there any jurisdictions with two or more information freedom laws, that have sufficiently substantive differences for this to *need* to be encoded in software?

In eastern/central Europe, Tony says "I think there are substantial enough differences in some countries when you're asking for Soviet-era secret police files. I suspect there are lots of other cases too, but I don't know yet how important it is that it's not just a matter of making it clear in the request."

Below is the start of a list of possible distinctions by country.

##United Kingdom

**England, Wales and Northern Ireland:** [[Environmental Information Regulations 2004|http://www.legislation.gov.uk/uksi/2004/3391/contents/made]] (EIR), [[Freedom of Information Act 2000|http://www.legislation.gov.uk/ukpga/2000/36/contents]]
**Scotland:** [[Environmental Information (Scotland) Regulations 2004|http://www.legislation.gov.uk/ssi/2004/520/contents/made]] (EIRs), [[Freedom of Information (Scotland) Act 2002|http://www.legislation.gov.uk/asp/2002/13/contents]] (FOISA).

In the UK, we have four relevant bits of legislation:  EIR/EIRs provide a right of access to environmental data, and FOI provides a right of access to all other kinds of data (excluding personal data).  The distinction is not important to the vast majority of our end users.  EIR covers more authorities than FOI.

It was only introduced in code for bodies which are subject to EIR only (not FOI), and which are tagged ```eir_only```.  The distinction is not meaningful in terms of how the request is handled, only in terms of the copy presented to the user and/or authority (boilerplate text in the email request, for example).  To simplify this, we could just let the authority decide under which (if any) legislation they are acting for their own purposes (just a tag).

In short, the distinction in the UK could be dropped altogether, in favour of letting authorities reject something as not being something they are subject to.  If we wanted to fully support it, we could model it in the data as a many-to-many relationship between laws and authorities, but **wouldn't want to expose this to the end user as a choice, ever**

There is no official language in the UK, but Welsh and Scottish Gaelic are the two most commonly used languages in official translations.

## Ireland
In ROI, FOI requests are chargeable, but EIRs are not. Having said this, John Handelaar is of the opinion that we shouldn't support chargeable FOI requests on principle. *Well, he actually thinks that but has a more pressing concern that he'd have to manually sift all requests into chargeables and not-chargeables, requiring an entire moderation system just for Ireland, and that this isn't worth anyone's time or money. And there's a 90% chance the charges will be un-done by Easter 2011 anyway -- jh*

## New Zealand
The respective laws are called OIA and LGOIMA.  

Rowan needed to add in "law" and "category" entities to support his requirements.

There's no substantive differences between the laws other than the name. There may be some quibbling about people not making it explicit what they're requesting the information under, but I'd prefer to assume that will be unlikely.

##Kosovo

...

The official languages in Kosovo are English, Albanian and Serbian.

##Aarhus Convention countries
There will be some common elements in legislation relating to requests for environmental information in countries which are parties to the [[Aarhus Convention|http://www.unece.org/env/pp/treatytext.htm]] on account of Article 4. The list of [[parties to the Aarhus Convention|http://treaties.un.org/Pages/ViewDetails.aspx?src=TREATY&mtdsg_no=XXVII-13&chapter=27&lang=en#1]] includes over 40 countries and the European Union itself.

Aarhus sets out a limit of one month for most requests which can be extended to two months for more complex requests but some countries will of course have set shorter time limits in law.

xXXx

