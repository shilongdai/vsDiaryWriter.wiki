## First run
On the first run of the application, the program will prompt user for a password that will be used for authenticating the owner, and it is likely to be used as a source for deriving encryption keys. Therefore, it is best for security if the password contains lower case letters, upper case letters, numbers, and symbols with a length greater than 8. After the password is set, the user will login for the first time with the created password.

## Configuration
The user can configure the program to use non-default components with the configuration dialog. To update the configuration, open the dialog by clicking on the menu _Settings -> Configuration_. The user can select the components via the System tab. The user can change:
* Data Storage: The method to store entries on a persistent media
* Indexer: The method to index entries to provide keyword search
* Authentication: The method to store and verify credentials for authentication (unlock diary)
* Encryption: The method to encrypt and decrypt entries

Each extension may also have their own configuration tab(s). However, the configuration of modules not in use will not impact the application.

## Adding Entry
To add an entry, click the add button and write the title, and body information using the Journal Editor window. The entry is automatically timestamped with time corresponding to the clock on the top left corner of the Journal Editor.

## Removing Entry
To remove an entry, select an entry on the list and press delete. A confirmation dialog should appear.
(Note: if you select multiple entries, only one will be deleted)

## Editing/Viewing
To edit or view an entry, double click the entry on the list, and the editor should show up with the contents.