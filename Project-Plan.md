Welcome to the SoftwareLab-FinalProject wiki (17465)!

This team is comprised of Michael Nguyen, Ashwin Ram, Carson Nguyen, Steven Shan, and Robert Carney We plan to meet weekly on Fridays either before or after the lab recitation. Outside of the in-person meetings, we will contact either through text messages or through issue messages on Git.

Team expectations (Topic R1-1):
1. We intend to have a sprint velocity of one per week. After ~2 weeks, we will re-evaluate and determine if we need to increase the velocity (ie: to have 2 per week to achieve more, granular goals)
2. For collaboration, we will use Github for file management/version control, text messages for communication, zoom for online meetings, and our Github repository's issues/wiki to track progress and ongoing tasks.
3. Implementation methodology: For now, we plan to implement the following tools into our program: Python, React.js, MongoDB, PyTest, and either Heruko Cloud Deploy or Google Cloud Platform. We intend to utilize pair programming for all/most of our tasks.

Features and work items (Topic R1-2):
# Features
## Functional
* Allow users to create a new account
* Allow users to sign into previously created account
* Allow users to create new projects by providing a project name, description, and project ID
* Allow users to login to existing projects
* Save user information, activity, and project information
* Present information for each hardware set
* Allow users to check in/out hardware sets (made by either themselves or another user)
* Create an API to access user/hardware set information in database
* Encrypt user information

[Steven will put these functional requirements to the issues/tasks tab]

## Non-Functional
* Response time to user requests should be less than 2 seconds on average
* System should be immediately intuitive to use
* System development should adhere to all deadlines relevant to the project
* System should be readily maintainable through effective usage of Git and co-working software
* System downtime should be less than 1% for each production version release

# Initial Work Items
## User work items
* Want to be able to create new user accounts
* Have my password stored securely in a database
* Have the capability to create a new project
* Want to give created projects a unique id, description, and a name
* Join existing projects in a database
* Want to be able to view hardware that has been checked out already
* Want to be able to view the total capacity of hardware
* Want to be able to view the total availability of hardware
* Be able to check in hardware that has been checked out
* Be able to log out of an account

## Developer work items
* Work on React.js and build simple programs such as a Hello World program
* Research and work with MongoDB for database manipulation
* Use Python to write an example to connect and access a database
* Use Python to write functions that allow the creation of new documents in a database
* Use Python to write functions that allow checking out, checking in, and viewing quantities of hardware
* Create a consistent structure for the database and users regarding hardware
* Store user accounts in a database using MongoDB
* Use an API to receive user information from the database
* Write a function to encrypt user passwords using Python

[January 30, 2023: @Steven completed an initial set of 13 issue/tasks on Github and further refinement will be done once further project specifications are known]

High-level sketch (Topic R1-3):
[@Ashwin work in progress]
<img width="714" alt="Screen Shot 2023-01-27 at 12 49 08 PM" src="https://user-images.githubusercontent.com/90935661/215169928-044161dc-41eb-4831-9bbb-74959560889d.png">

This image above describes our Hardware as a Service (HaaS) project with a high-level overview filled in with specific details to this project, including what individual data will be collected.

This is the repository we intend to use for the entirety of this project. Our user stories and time estimates will be defined within the issues section of the repository.

For now, we plan to implement the following tools into our program: Python, React.js, MongoDB, PyTest, and either Heruko Cloud Deploy or Google Cloud Platform.

