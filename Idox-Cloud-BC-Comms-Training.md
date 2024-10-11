## Idox Cloud Training Environment Form

**Please note the section(s) in yellow**

![image](https://github.com/user-attachments/assets/ebcf2ee9-204b-4d78-a7f1-4885765d805f)
![image](https://github.com/user-attachments/assets/3e39bcd2-d028-43a7-95e8-12c5d16aad4b)
![image](https://github.com/user-attachments/assets/b3f4131f-e690-47ae-829a-c147da40eb3a)
![image](https://github.com/user-attachments/assets/a937b436-b3c9-49ef-a131-fb0ec549233d)


## Course Profile

![image](https://github.com/user-attachments/assets/ef624ed6-8257-4e8b-8d28-20b994c7cb28)
![image](https://github.com/user-attachments/assets/4be31a10-4312-42aa-89f0-b796559067f5)



## Idox Cloud Training URL

https://gb-build-idoxtest.tascomi.com/
<br><br>

## Idox Cloud Training User Logins  

![image](https://github.com/user-attachments/assets/a3828fc4-f79b-4734-86cd-64d478a23438)
<br><br>
## COMMS Course Word Template

Please download this document in time for your training. Ensure you can access it during the training

[BC Comms Course Template.docx](https://github.com/user-attachments/files/17333124/BC.Comms.Course.Template.docx)
<br><br>
## COMMS Codes Download

[Idox Cloud BC Communication Codes.xlsx](https://github.com/user-attachments/files/17342034/Idox.Cloud.BC.Communication.Codes.xlsx)
<br><br>
## Smarty Codes  <br>

Applicant Name: <br>
{$ApplicationArr.Applicant->contact_name} <br><br>

Applicant Address: <br>
{$ApplicationArr.applicant_house_name_or_number}  <br>
{$ApplicationArr.applicant_street_name}  <br>
{$ApplicationArr.applicant_town}  <br>
{$ApplicationArr.applicant_county}  <br>
{$ApplicationArr.applicant_postcode}  <br><br>


Application Reference: {$ApplicationArr.application_number}  <br><br>

Officer Name: {$ApplicationArr.surveyors_firstname} {$ApplicationArr.surveyors_surname}  <br>
Officer Mobile: {$ApplicationArr.surveyors_mobile_number}  <br>
Officer Phone: {$ApplicationArr.surveyors_telephone_number}  <br>
Officer Email: {$ApplicationArr.surveyor_email}  <br><br>

Today's Date: {$smarty.now|date_format:"%D"}  <br><br>

Site Address: {$ApplicationArr.Location->formatted_display_address}  <br>
Description of Works: {$ApplicationArr.description}  <br><br>

Valid Date: {$ApplicationArr.valid_date}  <br>
Plan Checker: {$ApplicationArr.assessors_firstname} {$ApplicationArr.assessors_surname}  <br>
Commencement Date: {$ApplicationArr.formatted_commencement_date}  <br><br>

Fee Paid: {$FeeTotalsArr.overall_fee_total_inc_vat}  <br><br>

## Smarty Codes: Date Formatting  <br>
e.g. 1 January 2025 <br>

Formatted Today's Date: {$smarty.now|date_format:"%e %B %Y"}  <br>
Formatted  Valid Date: {$ApplicationArr.valid_date|date_format:"%e %B %Y"}  <br>
Formatted Commencement Date: {$ApplicationArr.formatted_commencement_date|date_format:"%e %B %Y"}  <br><br>

**Other Date Formatting Examples**  <br><br>
![image](https://github.com/user-attachments/assets/2b26a6b5-4698-4703-93e7-c364c79c5756)


## Conditional Smarty Codes  <br>

**IF Empty Agent or Applicant**  <br>

{if !empty($ApplicationArr.Agent->surname)}{$ApplicationArr.Agent->contact_name}  <br>
{$ApplicationArr.agent_house_name_or_number}  <br>
{$ApplicationArr.agent_street_name}  <br>
{$ApplicationArr.agent_town}  <br>
{$ApplicationArr.agent_county}  <br>
{$ApplicationArr.agent_postcode}{else}{$ApplicationArr.Applicant->contact_name}  <br>
{$ApplicationArr.applicant_house_name_or_number}  <br>
{$ApplicationArr.applicant_street_name}  <br>
{$ApplicationArr.applicant_town}  <br>
{$ApplicationArr.applicant_county}  <br>
{$ApplicationArr.applicant_postcode}  <br>
{/if}  <br><br>

**IF Empty Agent or Applicant and Address**  <br>

{if !empty($ApplicationArr.Agent->surname)}{$ApplicationArr.Agent->contact_name}  <br>
{$ApplicationArr.Agent->formatted_display_address}{else}{$ApplicationArr.Applicant->contact_name}  <br> 
{$ApplicationArr.Applicant->formatted_display_address}{/if}  <br><br>

**IF Conditional Operators**  <br>

{if $ApplicationArr.DecisionStatus->name =="Completed"}Your Application is at the Completed Decision Status{else}Your application is still open and not yet had its completion{/if}  <br><br>

**IF Conditional Operators Nesting**  <br>

{if $ApplicationArr.DecisionStatus->name =="Approval"}Your application is now approved{elseif $ApplicationArr.DecisionStatus->name =="Cancelled"}Text Two{elseif $ApplicationArr.DecisionStatus->name =="Valid"}Text Three{else}No match text{/if}  <br><br>



## Smarty Loops/Repeats   <br>

**Plan Assessment Paragraph Text (Create communication from Plan Assessments tab)**   <br>

{foreach from=$StandardPhrases item=StandardPhrase} {if !empty($StandardPhrase->StandardPhrase->code)}{$StandardPhrase->StandardPhrase->code}&emsp;&emsp;{$StandardPhrase->standard_phrase_description}   <br>
{/if}  <br>
{foreachelse}   <br>
No phrases have been added to this assessment/inspection{/foreach}   <br>

