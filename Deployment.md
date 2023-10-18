# Deploying the solution

_Note - These deployment steps are high level and assume a proficient level of knowledge of SharePoint Online, Power Automate and Entra ID.

## Prerequisites

Before you deploy the solution, you need to have the following prerequisites set up:

* Azure AD App - An Azure AD App needs to be created in Entra ID (You can choose the name of the app) with a Client Secret generated. This app will be used to carry out the Microsoft Graph API calls in the main flow. Either the Sites.Selected or Sites.FullControl.All permission levels are required for the app. If you wish to use Sites.Selected, make sure you authenticate the site that you wish to translate pages on. 