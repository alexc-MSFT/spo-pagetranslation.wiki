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
- HTTP (Premium connector – hence the requirement for a premium license stated above)
- Microsoft Teams
- Office 365 Outlook



