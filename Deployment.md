# Deploying the solution

**Note - These deployment steps are high level and assume a proficient level of knowledge of SharePoint Online, Power Automate and Entra ID.**

## Prerequisites

Before you deploy the solution, you need to have the following prerequisites set up:

* Entra ID App Registration - An Entra ID App registration needs to be created in Entra ID (You can choose the name of the app) with a Client Secret generated. This app will be used to carry out the Microsoft Graph API calls in the main flow. Grant the Sites.Selected permission to the app registration and consent with a Global Admin account.

**Note - The secret for the app registration above is currently stored in the 'Translate Page Content' flow in plain text (via an environment variable). It is advisable to place this somewhere secure for a production deployment such as Key Vault and update the flow accordingly.**

* App Registration access to SPO site - Grant the above app registration 'write' access to the SharePoint site where you will use the solution by using the Microsoft Graph permissions endpoint - https://learn.microsoft.com/en-us/graph/api/site-post-permissions?view=graph-rest-1.0&tabs=http.

* SharePoint Online translations functionality enabled and configured for the site you wish to use the solution on (Site Settings > Language settings). 

* Power Automate seeded licenses - All users who will translate pages will require a seeded (standard) license for Power Automate.

* 1 x Power Automate premium license - A single user account with a premium license is required for the 'Translate Page Content' flow.

* Access to the SharePoint site - The user account you will deploy and run the flows under will need contribute access to the SharePoint site.

* Dataverse database created in your 'default' environment.

## Deployment steps

1. Download and unzip the [latest release](https://github.com/alexc-msft/spo-pagetranslation/releases/tag/Latest).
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

5. Obtain the ID for your SharePoint site, you will have done this earlier to grant sites.selected permissions but an easy way to do this is to navigate to the SharePoint site and add '/_api/site/id' to the address bar and hit enter. You will see the site ID in the XML. 
6. Obtain the ID for your 'Site Pages' library – navigate to 'Site Contents', select the ellipsis next to the Site Pages library and click Settings. In the address bar, copy the GUID after the = symbol.
7. Navigate to the Power Automate maker portal.
8. Import the solution file (**SPOTranslation_1_0_0_0.zip)** into your Power Automate environment and connect the data connections.
9. When prompted fill out the values for the environment variables using the data you copied earlier.

![Connection references and environment variables](https://github.com/alexc-MSFT/spo-pagetranslation/assets/12395485/f499f625-6f0e-48e9-9197-4d33b50e4fc4)

10. When the solution has been imported, you will now need to import the 'Translate Page' flow.
11. Click 'My flows' and import the 'Translate Page' flow (**TranslatePageFlow.zip**) and connect the data connections.
12. Edit the above flow and update the 'For a selected file' trigger with the URL to your SharePoint site. Enter the ID of the 'Site Pages' library into the 'Library Name' field (**you must use the ID not the list name**).
13. Update the 'Site URL' to the URL of your SharePoint site.
14. Save the flow.
15. Turn on the flow. 
16. Add the 'Site Pages' library as a 'run only user', this ensures users can run the flow from the 'Site Pages' library.

![Adding site pages as a run only user](https://github.com/alexc-MSFT/spo-pagetranslation/assets/12395485/f2a8723d-8c5b-4b51-baef-04a9eb10bb97)

17. The solution is now deployed and ready for use. 
