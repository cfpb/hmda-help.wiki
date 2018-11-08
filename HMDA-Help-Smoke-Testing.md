Welcome to the hmda-help wiki!
This document is meant to provide general guidelines for running smoke tests for the HMDA Help Application.

# General Smoke Testing Process: 

1. Navigate to the -ui https://hmda4.demo.cfpb.gov/hmda-help/
1. Register for an account (Enter test names & emails).
1. Verify your email address.
	1. Navigate to https://hmda4.demo.cfpb.gov/auth/   
	1. Login is username: keycloak / password: keycloak
	1. Select Hmda2 from the dropdown menu in the top left corner.
	1. Head to users in the left panel and search for the email domain 
	1. Select the valid user, in the Details Section, turn Email Verified to ON and select Save.
	1. In the top right corner, select the Admin Hmda dropdown and sign out.
1. Return to https://hmda4.demo.cfpb.gov/hmda-help/ and log into the platform.

## Search - Bank Information Data Model 

1. Use any of the five fields to search for an institution.
1. Select the “Search institutions” button.
1. Are you able to search for one of the respondent names in the data model link?
1. Are you able to search for one of the email domains in the data model link?
1. Are you able to search for one of the tax IDs in the data model link?
1. Are you able to search for one of the agency codes in the data model link?
1. For the field you have searched for, do the correct results show up below the search fields?
1. Are you able to select the “show other fields” link? Do the remaining fields populate?
1. If no results are found, are you able to select the “add a new institution” link?

## Add 
1. Manually check the LEI is valid here: https://www.gleif.org/en/lei/search*
1. If it is, select the “Add a new institution” link.
1. All five of the initially displayed fields need to be entered with information before you are able to add an institution. Enter data in all fields. 
1. Select Add the institution. 


## Update

1. Upon searching for an institution, can you select the update button?
	1. Upon selecting the Update button, is the LEI field greyed out? (Denoting that it cannot be changed)
1. Can you edit the Respondent Name, Email Domain, Tax ID, or Agency Code fields?
1. Can you select the “show other fields” link?
	1. Are the additional fields displayed?
	1. Can you make updates to these fields and select “Update the institution”?


## Delete

1. Upon searching for an institution, can you select the delete button?
	1. Upon selecting the Delete button, are you able to select Yes or No?
1. If you select no, do you return to the previous choices?
1.If you select yes, do the search results disappear? 
1. Are you able to search for the LEI you deleted and have no results populate?
	1. Are the additional fields displayed?
	1. Can you make updates to these fields and select “Update the institution”?

*Note: LEIs need to be associated with institutions in Keycloak. 
