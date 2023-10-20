This solution was created to automatically translate SharePoint page content by leveraging Power Automate. The Out of the box translations functionality in SharePoint Online requires the user/content editor to translate content manually into the target language which can be time consuming. A frequent requirement I saw coming up with my customers was how to implement a form of automated translation that could then be manually verified by the user to make sure it is correct.

## Solution Components

The solution consists of the following components:

* SharePoint List - ‘Page Translation Processing’ (Custom list which stores details of the page to be translated by the solution and a link to the current flow ‘run’).

2 x Power Automate Flows:
* Translate Page (Starts the page translation process > adds an item to the list above).
* Translate Page Content (Runs when an item is added to the list above and carries out the translation).

The 'Translate Page Content' flow is packaged into a Power Platform solution which uses Environment Variables and Connection References.

The 'Translate Page' flow is provided as an individual flow package (legacy) due to a potential bug with the 'for a selected file' trigger. 

**The solution and flow zip package MUST be imported and used in the 'default' environment as the 'for a selected file' trigger only works with flows in the default environment. A database must be provisioned in the environment.**

## Connectors

The main flow uses the following connectors:
- SharePoint
- Microsoft Translator V2
- HTTP (Premium connector – hence the requirement for a premium license)
- Microsoft Teams
- Office 365 Outlook

If you wish to use this functionality on multiple SPO sites, you will need to deploy/create multiple copies of these flows.

## Microsoft Translator Costs

Costs to use the Microsoft Translator V2 connector can be found here - [Microsoft Translator V2 - Connectors | Microsoft Learn](https://learn.microsoft.com/en-us/connectors/translatorv2/#translate-text).

It is free to use up to a certain number of characters (55,000 per day)/requests (100 per minute), after this it is recommended to create a translator service in Azure and specify a subscription key to avoid hitting these limits - [Microsoft Translator V2 - Connectors | Microsoft Learn](https://learn.microsoft.com/en-us/connectors/translatorv2/#translate-text).

## How the solution works

At a high level the solution works as follows:

Once a page has been created and populated with content, the out of the box translations functionality is used to create a copy in the desired language. 

A user then manually executes the **'Translate Page'** flow through the Site Pages library. This flow creates an item in the **'Page Translation Processing'** list which in turn causes the **'Translate Page Content'** flow to run. 

This flow uses a combination of the Microsoft Graph API **'Web Part'** endpoints (**currently in beta**) and the SharePoint REST endpoints to retrieve metadata and content for the page. This content, including the page title is fed into the **'Translate text'** action and the resulting output is updated in the page itself using the Graph API. The language to translate to is obtained from the metadata of the page (there is a specific property that stores the language). 

On completion of the translation, an adaptive card is sent in Teams to the user who created/authored the page.

## Page Translation Processing list

This list stores the pages to be translated, the **'Translate Page Content' ** flow triggers from this list. The following columns are used:

### PageItemID

Column Type: Number

Internal Name: PageItemID

The list item ID of the SharePoint page from the Site Pages library.

### Translation Status

Column Type: Choice

Internal Name: TranslationStatus

The status of the translation (Translating, Translated).

### PageLanguage

Column Type: Single line of text

Internal Name: PageLanguage

The language (culture) of the page e.g. fr-fr.

### Flow Run URL

Column Type: Hyperlink

Internal Name: FlowRunURL

Link to the current flow run for the page translation. 

## Translate Page Flow

This flow is triggered manually by the user/editor in the 'Site Pages' library. It uses the 'For a selected file' trigger. The user selects the page to be translated and executes the flow through **Automate > Translate Page**.

This flow does the following:

1. Gets the list item ID of the page.
2. Creates an item in the **'Page Translation Processing** list.

## Translate Page Content Flow

This flow is triggered when an item is created in the above list and carries out the translation.

At a high level this flow does the following:

1. Updates item in the above list to **'Translating'** and adds populates **'PageLanguage'** and **'Flow Run URL'** columns.
2. Retrieves the short code for the language to translate to by filtering an array of languages (stored in the flow).
3. Retrieves the page using the Graph API (microsoft.graph.sitePage).
4. Translates the page title.
5. Retrieves the web parts using the Graph API (microsoft.graph.sitePage/webparts).
6. Loops through all text web parts and translates content.
7. Loops through all standard web parts and translates web part titles.
8. Updates the page title using the Graph API.
9. Updates the page web parts using the Graph API.
10. Updates the status of the list item in the list to **'Translated'**.
11. Publishes the page. 
12. Sends an adaptive card to the author of the page (Created by) in Microsoft Teams to inform them that translation was successful (includes a link to the translated page).  

