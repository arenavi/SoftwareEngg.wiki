# Installation Guide

## Required Downloads
MongoDB Community Version 4.0.9 - https://www.mongodb.com/download-center/community

Download the MongoDB installer from the link  above, using the MSI package for windows, or the TGZ package for mac. Follow the installation instructions for the complete setup option.

(recommended) Eclipse IDE - https://www.eclipse.org/downloads/

It is highly recommended to download Eclipse to simplify installation and development. Download and install the latest eclipse from the link above.

## Installation
Clone the GitHub repository. This can be done through Eclipse or some other git software at the user’s discretion.

Import the project as a Maven project (File->import->Maven). Browse to your git folder where you cloned the repository (by default this is under C:\Users\***\git). Click Finish.

Build the project as a Maven project. Eclipse should do this automatically for you, and you will notice dependencies being downloaded for you shown at the bottom of the screen. If this does not happen, right click the project in the package explorer, and run it as a Maven build.
Application Disclaimer
SRMS is not currently in a state to deploy for regular use. Some utility functionality such as creating and managing users was out of scope for our development. The rest of this guide will be for running the application locally with sample users, for the purpose of demoing and future development. If this application were to be deployed, the following would need to change:

Path for connection to database - configurable in MongoConfiguration class
Port/Address for server - configurable in Application class (see properties)
Admin functionality - creating, editing, and deleting users
Sample user links on login page must be removed - see src/main/resources/views/login.html
DatabaseController class rework - most test data is populated in by endpoints in this class. This should be edited or disabled.

## Running the Application
Run the Application class as a Java Application. The file is in the app package.

Navigate to localhost:8080 on your browser of choice. If successful, you will be presented with the SRMS login screen.

Populating the Database
Change admin security settings. By default, SRMS requires a user to be logged in to go to most pages and to submit most requests. To populate the users, you must temporarily disable the protection on admin endpoints. In the SecurityConfig class (app.config package), change line 52 from 
	.antMatchers( "/admin/**" ).hasAuthority( "ADMIN" )
to
.antMatchers( "/admin/**" ).permitAll() 

Make sure that the app is running. Navigate to localhost:8080/admin/resetDB in your browser of choice.

Revert security settings back to original code.
Running Tests
Run test folder as JUnit test. Right click src/main/test in package explorer in Eclipse, then Run As->JUnit Test. All tests should pass.


Installation Verification
If all tests are passing, setup should be complete. For further verification, you can log in as various users, and ensure the supplier data is populating tables. If there are any issues with users or supplier data, log in as the admin (Username: admin - Password: srmsadmin) and repopulate the database. Sample users can have their user/password filled out by clicking on the role names on the login page.

Troubleshooting
Compilation Errors - If you encounter compilation errors, it is likely because of missing or incomplete dependencies. This will be apparent if many classes have import errors. If this occurs, if is likely because Maven is not done building or has not been built.

Database Issues - If the database is not populating correctly, you can download MongoDB Atlas to check values in the database in a GUI. If nothing is present, ensure that the correct settings were changed in SecurityConfig to allow for the endpoint to run.

Build Path Issues - If eclipse gives you red x’s with no compilation errors, it is possible that it is a build path problem. Right click the project in the package explorer, then Build Path->Configure Build Path. In the Source tab, you can add any missing paths.

