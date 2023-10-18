# Deploying the solution

_Note - These deployment steps are high level and assume a proficient level of knowledge of SharePoint Online, Power Automate and Entra ID.

## Prerequisites

Before you deploy the solution, you need to have the following prerequisites set up:

* Entra ID App Registration - An Entra ID App registration needs to be created in Entra ID (You can choose the name of the app) with a Client Secret generated. This app will be used to carry out the Microsoft Graph API calls in the main flow. Grant the Sites.Selected permission to the app registration and consent with a Global Admin account.
* App Registration access to SPO site - Grant the above app registration access to the SharePoint site where you will use the solution by using the Microsoft Graph permissions endpoint - https://learn.microsoft.com/en-us/graph/api/site-post-permissions?view=graph-rest-1.0&tabs=http.
