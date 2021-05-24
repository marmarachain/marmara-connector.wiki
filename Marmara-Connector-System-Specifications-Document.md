# Marmara Connector System Specifications Document

## Abbreviations
OS: Operating System

## Non-Functional System Requirements
* The software is a desktop based GUI application that has distributions for Windows and Linux OS.
* The software is developed in Python using PyQt library as well as Qt Designer for GUI design.
* Bugs, new features, improvements are handled through github issues on Marmara Connector github page.
* Distribution packages are provided under Releases page with details.
* Wiki is constructed for building Connector from source code as well as for guiding developers to contribute to the open source code base.
* Contributions to the code base are welcomed through pull requests.

## Functional System Requirements
* Marmara Connector enables connection to Marmara blockchain running on a local or remote machine/platform.
* The local platform is either Linux, Windows or MacOS based OS.
* The remote platform is Linux based OS.
* The desktop application is used to handle Marmara Credit loop operations as well as wallet operations.
*  


#### Server Definition
  
* The user should be able to create a server record having fields of server name, server user name, ip address and server password.
* The fields server name, server user name and ip address saved by the user should be stored in a file readable, writable by the application. The password must not be stored. 
* The user should be able to see (read) all his/her server details from the list and able to update them. 
* The user should be able to delete a server from the list. 
* The server details should be stored in a file even when the user shuts down the GUI application.

#### Business Rules/Constraints/Assumptions (Server Definition)
* In the server page; the server name, server user name, ip address and server password must be required fields and any of them cannot be left blank.
* In case the user wishes to update any of the saved server fields, a message should be popped to warn the user if he/she is sure of the relevant update.
* In case the user wishes to delete a server, a message should be popped to warn the user if he/she is sure of the deletion.

#### Contacts Definition

* The user should be able to create a contact having name, wallet address and pubkey fields.
* The name, wallet address and pubkey fields saved by the user should be stored in a file readable, writable by the application.
* The user should be able to see(read) all his/her contacts from the list and able to update them. 
* The user should be able to delete a contact from the list. 
* The contacts should be stored in a file even when the user shuts down the GUI application.
* The user should be able to see the name of the person he/she added to the contacts list while making credit loop transactions wherever applicable.

#### Business Rules/Constraints/Assumptions (Contacts Definition)
* In the contacts page; the name, wallet address and pubkey fields must be required fields and cannot be left blank.
* In case the user updates any of the contacts’ fields, a message should be popped to warn the user if he/she is sure of the relevant update.
* In case the user wishes to delete a contact, a message should be popped to warn the user if he/she is sure of the deletion.

## Use Case Scenarios

## Business Rules/Constraints/Assumptions