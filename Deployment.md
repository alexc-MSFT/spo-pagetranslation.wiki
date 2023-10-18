# Deploying the solution

**Note - These deployment steps are high level and assume a proficient level of knowledge of SharePoint Online, Power Automate and Entra ID.**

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

1. Download the [latest release](https://github.com/alexc-msft/spo-pagetranslation/releases/tag/Latest).
2. Create a SharePoint list named 'PageTranslationProcessing' in your SharePoint site, please **do not** use any spaces when creating the list.
3. Rename the list to read 'Page Translation Processing'.
4. Add the following columns to the list:

***


Internal name: PageItemID

Display name: PageItemID

Type: Number


***


Internal name: TranslationStatus

Display name: Translation Status

Type: Choice

Choice values: 'Translated', 'Translating' (Default should be 'Translating')


***

Internal name: PageLanguage

Display name: Page Language

Type: Single line of text

***

Internal name: FlowRunURL

Display name: Flow Run URL

Type: Hyperlink

***

7.Obtain the ID for your SharePoint site, you will have done this earlier to grant sites.selected permissions but an easy way to do this is to navigate to the SharePoint site and add '/_api/site/id' to the address bar and hit enter. You will see the site ID in the XML. 
8.Obtain the ID for your 'Site Pages' library – navigate to 'Site Contents', select the ellipsis next to the Site Pages library and click Settings. In the address bar, copy the GUID after the = symbol.
5. Import the solution file (**SPOTranslation_1_0_0_0.zip)** into your Power Automate environment and connect the data connections.
6. When prompted fill out the values for the environment variables using the data you copied earlier.


6. Edit the above flow.
7. Obtain the ID for your 'Site Pages' library – navigate to 'Site Contents', select the ellipsis next to the Site Pages library and click Settings. In the address bar, copy the GUID after the = symbol.
8. Update the 'For a selected file' trigger and to point to your SharePoint site and paste the GUID you copied above into the 'Library Name' field.
9. Save and turn on the flow.
10. Import the 'Translate Page Content' flow (**TranslatePageContentFlow.zip)** into your Power Automate environment and connect the data connections.
11. Edit the above flow.
12. Update the 'When an item is created' trigger to point at your SharePoint site and choose the 'Page Translation Processing' list. 
13. Update the following variables as per your configuration:

SiteURL: Your SharePoint site URL
ClientId - Enter the Client ID for the Entra ID app registration you created as part of the pre-requisites.
ClientSecret - Secret for the app registration

14. Save and turn on the flow.
15. The solution is now deployed and ready for use. 
