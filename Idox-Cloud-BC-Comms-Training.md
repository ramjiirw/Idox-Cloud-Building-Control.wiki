## Course Profile

![image](https://github.com/user-attachments/assets/ef624ed6-8257-4e8b-8d28-20b994c7cb28)
![image](https://github.com/user-attachments/assets/4be31a10-4312-42aa-89f0-b796559067f5)


## Idox Cloud Training URL

https://gb-build-idoxtest.tascomi.com/


## Idox Cloud Training User Logins

![image](https://github.com/user-attachments/assets/a3828fc4-f79b-4734-86cd-64d478a23438)

## Smarty Codes

https://www.smarty.net/docs/en/language.modifier.date.format.tpl


Idox Cloud BC Communications Guidance

Unit 1 General Overview
What are Communications?
•	The primary means of issuing correspondence or letters from the system eg: completion certificates, acknowledgement letters etc. 
•	These can be raised against Building Control applications and either physically printed or emailed in a pdf format to applicants, agents or other relevant parties.  
•	Each communication or letter that you regularly issue, will need a template version built via your Admin area. 
•	These templates provide a framework for your letter which when generated against an application can merge application specific information into it. 
What options do I have when creating a Communication?
•	Editor – a tool built into the Cloud Building Control solution which allows users to create communication templates via a rich text editor. 
•	Whilst offering basic formatting options via the RTE tool bar, more advanced understanding and use of html may be required eg: margins, general positioning and control of content within the template. 
•	WebDav (Microsoft Word Integration) – a tool that allows both templates and letters generated against applications to be managed via Microsoft Word. 
•	The full suite of MS Word formatting options at your fingertips, limited only by your knowledge of the platform. 
Some considerations
•	WebDav requires installation of a plugin to facilitate the communication between Idox Cloud BC and your desktop version of Microsoft Word.
•	Installation of the required plugin will be prompted the first time you attempt to open either a template or application letter that was generated using WebDav. 
•	Installation of this plug may require assistance from your IT administrator dependant upon your Windows privileges.
•	Once the plugin is installed, a checkbox will likely need set against your User Profile area. It is labelled “Windows 10 Upgrade” and will be required by anyone operating a machine with Windows 10 or beyond. NB if setting this checkbox for the first time, users will be required to log out and back in for changes to take effect.  

Unit 2 – Creating Communications 
How do I create a new communication?
1.	Navigate to Admin > General > Communications where you will be presented with a list of your various communication templates. 
2.	In the communications left hand menu, click on Create Communication. 
3.	Each communication must have both a communication code and description. Both are entirely at your discretion, and you may wish to align with current codes and descriptions used in your legacy system. 
4.	The next thing we need to decide is whether our letter template should be editor or WebDav based which we determine by checking (or not) the Word Template option. 
5.	When ready, click save. Our letter template is now ready to start editing. 
Advanced template creation
•	If you selected the Word Template option, you may have noticed an upload file option appeared. 
•	This upload tool allows users to upload an existing Microsoft Word file to use as the framework for their WebDav based template. 
•	To upload a file, select Chose File and navigate to the location your Microsoft Word template is stored on your machine. 
•	Any file being uploaded MUST be in a docx format. 
Editing the template contents
1.	Let’s start editing the template content, by first searching for our newly created template (CTRL+F) and clicking the respective Create button. 
2.	 The system will now launch (dependant on the type of template created) into the in system editor, or externally to Microsoft Word.
3.	If using editor, once you have finished making necessary amendments, click save. For Webdav please see the section below:
Recommended WebDav editing workflow
1.	Navigate to appropriate letter template via 
2.	Click on the respective Edit button
3.	If prompted by an ‘Open Word - https://system-build.tascomi.com/ wants to open this application’ dialogue box, click Open Word option
4.	Letter template will open in Word - proceed to edit letter template as desired. 
5.	Once editing complete, close Word using the X button located in the top right-hand corner. 
6.	If prompted to by Word to save, click Yes/Save – do not click Save As
7.	Back in the original browser tab, wait for a couple of seconds until Confirm Save button to appear (options presented should be Codes, Confirm Save and Cancel)
8.	If you wish to retain edits, click Confirm Save 
a.	N.B. PLEASE THEN WAIT FOR BANNER MESSAGES TO APPEAR – SAVING DOCUMENT BACK TO SERVER, FOLLOWED BY TEMPLATE HAS BEEN UPDATED
9.	If you wish to discard edits, click Cancel > Abandon Changes

Failure to follow the above steps can result in the template being locked e.g. closing the browser or active tab before the template has been updated message has successfully displayed. 

A locked document will display in two ways

1.	Locked – Indicates the template has been locked by another user. Left click along the communication row (over the code or description area) to display template specific admin, including detail of the user who locked it.
2.	Locked with a ‘Reattach’ button – Indicates the template has been locked by you. 

A template may ONLY be unlocked by the user who has locked it. Remember, a template will also display as locked if it is being actively edited by another user. 

Reattach options 
When presented with the reattach button, the user has two potential courses of action. 

1.	If the template is still active and open in Word, the reattach button will reassociate the browser tab to Word, allowing it to be resaved as normal following the steps detailed above. 
2.	If the template/Word has since been closed, the reattach button will not function. Instead, users should click reattach followed by cancel. Doing so will unlock the letter template, at the same time reverting it back to the last version saved to our server.


Unit 3 – Smarty Codes
What are smarty codes?

•	Smarty codes are small snippets of text used to merge information (Name, Address, Application Number etc) when a letter template is generated against an application record. 
•	The smarty code should be placed initially withing your base template, and will be replaced with the corresponding application information when generated against an application. 

How do I find smarty codes?

•	Smarty codes are created initially by Idox Cloud developers.
•	Once created these are stored in a repository via Admin > General > Comm Codes

Smarty Code Tips

•	All smarty codes will be prefixed by an array eg: ApplicationArr, FeeTotalArr, CommunicatioArr which indicates where this information is stored in the database (see DDD)
•	The main two areas for Building Control are the ApplicationArr (all information stored on the front page of an application record) and the CommunicationArr (all information found on the create communication page).

What if I cannot find a smarty code?

•	If you are unable to find a smarty code, it is feasible to run a query on the array, as a test to see if the required information is returned in your letter when generated against an application.
•	For example, to run a query on the application array, you may wish to run {$ApplicationArr|@print_r} or for communications {$CommunicationArr|@print_r}.
•	To do so, simply create a test template with ONLY the required array smarty contained within it. 
•	Then generate this template against an application. 
•	If the required information is returned in your letter, you will need to identify the associated field name/label and combine this with the smarty array to form a correct syntax smarty code.
•	Failing this, please reach out to your consultant (in project) or service desk (live) if you have any queries around smarty codes. 

Useful Applications of Smarty Codes

Whilst most of what you want to achieve may be achievable via the basic addition of a smarty code to your letter template, you may encounter scenarios where you wish to dictate the format of merged information such as a date, or you may wish to apply conditional rules, such as generating a line of text if a certain stipulation is met eg: Only insert this text block if an application is a Full Plans. 

The following website covers smarty functionality in greater detail: https://www.smarty.net/ however let’s highlight some common use cases.

Basic Address Formatting

You may notice when navigating the list of available smarty codes, that address smarty codes appear multiple times but with varying suffixes. 

{$ApplicationArr.Location->formatted_display_address}
{$ApplicationArr.Location->formatted_long_address}

In such instances, these have been hard coded by development to present an address, for example, over one line versus an address block, or to include additional fields such as townland etc. The formatting used will usually be indicated in the smarty code name/description.

Date Formatting

Please note this page for specific date formatting help - https://www.smarty.net/docs/en/language.modifier.date.format.tpl 

Smarty allows custom date formatting as standard. 

In some instances, you may see some hard coded scenarios like addresses eg:
{$ApplicationArr.formated_received_date}
21 July 2020

However, users have full control over the date using the date_format suffix:
{$ApplicationArr.received_date|date_format:”%d/%m/%Y”} 
21/06/2020

{$ApplicationArr.received_date|date_format:”%d %B %Y”}
21 July 2020

Upper and Lower Case Formatting

Basic text formatting (upper and lower case) can be applied smarty codes using the case modifier as follows:

{$ApplicationArr.DecisionStatus->name} 
Approved
{$ApplicationArr.DecisionStatus->name|upper} 
APPROVED
{$ApplicationArr.DecisionStatus->name|lower} 
approved

Conditional Smarty Codes

When building a letter template, on occasion you may wish to introduce conditional behaviour. This may instruct the letter template, to merge information if available, otherwise to merge alternate information, OR to illicit behaviour based on perhaps the type of application or the current decision status of the application. 

These behaviours require use of ELSE and ELSE IF statements alongside some of the smarty codes we have already looked at. 

Scenario 1

Some applications have a Principal Designer. I want to create an application that merges the principal designer’s name and address, however if there is no principal designer, then populate the applicant name and address instead. 

{if !empty($ApplicationArr.Agent->surname)} If the agent surname is not empty…

{$ApplicationArr.Agent->Title->name}{$ApplicationArr.Agent->surname} then populate the agent title and agent surname…

{else} …otherwise…

{$ApplicationArr.Applicant->Title->name} {$ApplicationArr.Applicant->surname} …populate the applicant tile and applicant surname…

{/if} …end the conditional statement. 

Finished smarty block:

{if !empty($ApplicationArr.Agent->surname)}{$ApplicationArr.Agent->Title->name} {$ApplicationArr.Agent->surname}{else}{$ApplicationArr.Applicant->Title->name} {$ApplicationArr.Applicant->surname}{/if}

Scenario 2

I have blocks of text that I want to include in my letter dependent upon the current decision status of the application.

{if $ApplicationArr.DecisionStatus->name}=="Approval"} If the application decision status is equal to “Approval”…

Text One …then display this text block…

{else} …otherwise…

Text Two …then display this text block…

{/if} …end the conditional statement.

Finished smarty block:

{if $ApplicationArr.DecisionStatus->name}=="Approval"}Text One{else}Text Two{/if}

Scenario 3

Following on from the above example, you may encounter a scenario where you want to have multiple conditional text blocks. To incorporate this, we need to use an ELSE IF statement to add additional conditional checks. Let’s add a few to our previous example…

{if $ApplicationArr.DecisionStatus->name}=="Approval"} If the application decision status is equal to “Approval”…

Text One …then display this text block…

{elseif $ApplicationArr.DecisionStatus->name}=="Cancelled"} …otherwise if the application status is equal to “Cancelled”…

Text Two …then display this text block…

{elseif $ApplicationArr.DecisionStatus->name}=="Valid"} …otherwise if the application status is equal to “Valid”…

Text Three …then display this text block…

{else} …otherwise…

No match text …then display this text block…

{/if} …end the conditional statement.

Finished smarty block:

{if $ApplicationArr.DecisionStatus->name}=="Approval"}Text One{elseif $ApplicationArr.DecisionStatus->name}=="Cancelled"}Text Two{elseif $ApplicationArr.DecisionStatus->name}=="Valid"}Text Three{else}No match text{/if}

Smarty Loops

On occasion we may encounter information, that is repeated across multiple rows such as standard phrases which are used to record conditional approval information. 

In such instances we need to loop around each row, to extract the relevant information. 

The main application of this in Building Control will use the following smarty block:

{foreach from=$StandardPhrases item=StandardPhrase}
{$StandardPhrase->StandardPhrase->StandardPhraseParagraphCode->code}
{$StandardPhrase->load_order}
{$StandardPhrase->standard_phrase_description}
{/foreach}

In the above example, the smarty will check the standard phrase area where the plan assessment information is recorded, and for each row, or standard phrase added, insert the code, load order and description row by row into your letter template.
