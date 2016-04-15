## First run
On the first run of the application, the program will prompt the user for a password that will be used for authenticating the owner, and it is likely to be used as a source for deriving encryption keys. Therefore, it is best for security if the password contains lower case letters, upper case letters, numbers, and symbols with a length greater than 8. After the password is set, the user will log in for the first time with the created password.

## Configuration
The user can configure the program to use non-default components with the configuration dialog. To update the configuration, open the dialog by clicking on the menu _Settings -> Configuration_. The user can select the components via the System tab. The user can change:
* Data Storage: The method to store entries on a persistent media
* Indexer: The method to index entries to provide keyword search
* Authentication: The method to store and verify credentials for authentication (unlock diary)
* Encryption: The method to encrypt and decrypt entries

Each extension may also have their configuration tab(s). However, the configuration of modules not in use will not impact the application.

### The `system.portable` configuration
In the config file, by setting the `system.portable` property to true, the application should not create data directories in user home, but in the current directory.

## Adding Entry
To add an entry, click the add button and write the title, and body information using the Journal Editor window. The entry is automatically timestamped with time corresponding to the clock on the top left corner of the Journal Editor.

## Removing Entry
To remove an entry, select an entry on the list and press delete or select the Delete option under _Edit_. A confirmation dialog should appear.
(Note: if you select multiple entries, only one will be deleted)

## Editing/Viewing
To edit or view an entry, double click the entry on the list, and the editor should show up with the contents.

## Exporting/Importing
To export, press the _File->Export_ button. Select an directory and type the name of the export file in the Location bar. Then, select OK to export.

To Import, press the _File->Import_ button. Select the exported file and press OK to import.

## Clear All
By selecting the _Edit->Clear All_ menu item, all entries will be cleared upon confirmation. This is not reversible, and please proceed with caution.

## Show All
By selecting the _Edit->Show All_ menu item, all entries will appear on the list.

## Changing Password
To change password, select the _Settings->Password_ menu item. A dialog prompt should appear asking for the new password. Once _Done_ is pressed, the login credential will be changed and all entries will be re-encrypted with new keys based on the new password