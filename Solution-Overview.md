This solution was created to automatically translate SharePoint page content by leveraging Power Automate. The Out of the box translations functionality in SharePoint Online requires the user/content editor to translate content manually into the target language which can be time consuming. A frequent requirement I saw coming up with my customers was how to implement a form of automated translation that could then be manually verified by the user to make sure it is correct.

## Solution Components

The solution consists of the following components:

* SharePoint List - ‘Page Translation Processing’ (Custom list which stores details of the page to be translated by the solution and a link to the current flow ‘run’).

2 x Power Automate Flows:
* Translate Page (Starts the page translation process > adds an item to the list above).
* Translate Page Content (Runs when an item is added to the list above and carries out the translation).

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



