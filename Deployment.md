# Deploying the solution

_Note - These deployment steps are high level and assume a proficient level of knowledge of SharePoint Online, Power Automate and Entra ID.

## Prerequisites

Before you deploy the solution, you need to have the following prerequisites set up:

* Entra ID App Registration - An Entra ID App registration needs to be created in Entra ID (You can choose the name of the app) with a Client Secret generated. This app will be used to carry out the Microsoft Graph API calls in the main flow. Grant the Sites.Selected permission to the app registration and consent with a Global Admin account.

**Note - The secret for the app registration above is currently stored in the 'Translate Page Content' flow in plain text. It is advisable to place this somewhere secure for a production deployment such as Key Vault and update the flow accordingly.**

* App Registration access to SPO site - Grant the above app registration 'write' access to the SharePoint site where you will use the solution by using the Microsoft Graph permissions endpoint - https://learn.microsoft.com/en-us/graph/api/site-post-permissions?view=graph-rest-1.0&tabs=http.

* SharePoint Online translations functionality enabled and configured for the site you wish to use the solution on (Site Settings > Language settings). 

* Power Automate seeded licenses - All users who will translate pages will require a seeded (standard) license for Power Automate.

* 1 x Power Automate premium license - A single user account with a premium license is required for the 'Translate Page Content' flow.

* Access to the SharePoint site - The user account you will deploy and run the flows under will need contribute access to the SharePoint site.

## Deployment steps
