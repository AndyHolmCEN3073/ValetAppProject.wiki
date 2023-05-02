# Identification 

- Software Requirements Specification
- Version #001 
- Release: 05/01/23
***

# 1. Introduction 
## 1 1.1 Purpose 
The purpose of the software is to track and store the earning data of employees of Five Star Valet to be used to gain insight and make decisions about what locations the user works at and which perform the best . 
## 1.2 Scope 
Describe the scope of the software under consideration by 
- The name of the product in not know at this time, as it will serve the overall purpose of tracking the employees earning it will be referred to as the Valet Tip Tracking App throughout.
* The product will be used to track the earning of the users. The earnings will be comprised of the location which the employee worked as well as the given hours that the employee worked. These things will be tracked to be accessed at a further date to gain insights into their performance based on the location the employee worked or the day of the week among other performance metrics. 
* The application of the product will be to ensure that the employees of the company have the best possible understanding of where their monfey is coming from. It will give the employee important insights into which locations they are working and how each of these locations is performing. 
## 1.3 Product overview 
### 1.3.1 Product perspective 
This product will stand alone as an all-in-one earning tracker. It will have no interaction with any other products being used by the company. Although the product stands alone, it still has many operational constraints that it operates within Including: 
* a) System interfaces: the application will 
* b) User interfaces: The specific user interface (UI) will be created using React and React Native.
* c) Hardware interfaces: The hardware being used will either be mobile or computer.
* d) Software interfaces: The user will interface with the product on either a mobile or web application. For the mobile application, the user will interact with application on either an iPhone (IOS) or Android phone for the mobile application and either a Mac, PC, or Linux machine can be used for the web application.
* e) Memory: The application will store its data within an Amazon Web Services database.
### 1.3.2 Product functions 
* a.) Storage of user’s earnings data: The applications main function is the storage of users earning data. The data will be stored in a secure third party database to ensure proper levels of security. 
* b.) Accessing of user’s earnings data: The application will allow the user to retrieve the earnings data that is being stored.
* c.) Adding of user’s earnings data: The application will allow the user to enter in any new earning data.
* d.) Employee assigned temporary ID: The application will allow the creation of a new temporary account based on the actions of an authorized user. 
* e.) Login after receiving temporary ID: The application will allow the new employee to login after receiving a new ID.
* f.) Change password: The application will allow the user to change their password.
* g.) Sort data: The application will allow the user to sort the data by either location, day of week, or date depending on the needs of the user.

### 1.3.3 User characteristics 
The user will be an employee of the Five Star Valet company. The average employee is male between the age of 20 and 30 with some college experience. The average employee has limited technical proficiency. For more information click [here.](https://github.com/AndyHolmCEN3073/ValetAppProject/wiki/User-Characteristics)
### 1.3.4 Limitations 
* a) Regulatory policies: There are many regulatory policies that come into play when storing sensitive data such as earning. 
* b) Hardware limitations: The application should run on a base level Android or IOS phone and have no issues running in places with sparse internet. This means backups are preformed and local data is held until a connection of created.  
* c) Safety and security considerations: Given the nature of the data being stored there should be extreme importance placed on the security of the information being stored. . 
# 2. References 

*	#01 Further User Characteristics information. [LINK](https://github.com/AndyHolmCEN3073/ValetAppProject/wiki/User-Characteristics) 
*	#02 Backlog of functional/ Non-functional requirements. [LINK](https://github.com/orgs/AndyHolmCEN3073/projects/2)
*	#03 Validation report. [LINK](https://github.com/AndyHolmCEN3073/ValetAppProject/wiki/Validation-Report)
*	#04 
# 3. Requirements 
 
The specific requirements can be found in the wiki section or by clicking this [link.](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1)

They are also listed below.
***

## Functional Requirements
- #1 Each user must be able to access earnings data. 
> * Description: The user will be able to view their stored earnings data on the page.
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=21309237)
>  - [Use case.](https://github.com/orgs/AndyHolmCEN3073/discussions/17)
- #2 The system must allow the user to sort earnings data by day of week. 
> * Description: The earnings data the is viewed by the user must be able to be filtered into a view, accessed through a dropdown menu, that will show the data by the day of week. For example, Saturday is shown to be the best performing day and the amount earned over all Saturdays is displayed. 

 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844223)

- #3 The system must allow the user to filter earning date by location.
> * Description: Similar to being able to sort by the day of the week, the sort by location will allow the user to see which location has been their best and worst performers. It will also display the best earned and show specifically how much was earned at that location. 

 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844243)
- #4 The system must prompt the user to enter a username and password.
> * Description: There must be a login screen that has a place for the user to enter login information. 

 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844223)
- #5 The system must confirm the users username.
> * Description: The system will check to ensure that the user is a registered user and has an account. If they don't, they will be prompted to enter a valid username. 
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844386)
- #6 The system must confirm the users password.
> * Description: The system will check to ensure that the user has entered a functional password (given the username). If they don't, they will be prompted to enter a valid password. 

 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844407)
- #7 The system must allow the user to change their password.
> * Description: The user has successfully logged in and wishes to change their password.
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844577)
- #8 The system must lock the user out after 10 invalid password attempts.
> * Description: If there are too many login attempts (10), the user will be locked out from the account in an effort to avoid an unwanted user from gaining access. 
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844677)
- #9 The system must only allow accounts to be created by verified employees of the company.
> * Description: This ensures that the only persons gaining access to the application will be verified employees of the company.
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844747)
- #10 The system must log the user out after 10 minutes of inactivity.
> * Description: If the user has not done anything for 10 minutes then the system will automatically log them out, this ensures that if the user is no longer active and has left the application running that nobody else will be able to gain access.
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844792)
- #11 The system must allow the user to log how much they earned.
> * Description: The user must be able to enter the amount of money they earned after being prompted. 
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844871)
- #12 The system must allow the user to log the location they worked at.
> * Description: The user must be able to enter the location in which they had worked. The list of locations will be entered by an authorized manager and can be selected in a drop down style by the user logging their data.
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844905)
- #13 The system must allow the user to log what day they worked.
> * Description: The system must have a drop down menu that will have a selector that displays a calendar for the user to select the date they worked.
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844931)
- #14 The system must allow the user to log how many hours they worked.
> * Description: The system must allow the user to enter hours in the form of floating point integers into a prompt box. 
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24844954)
- #15 The system must allow the user to view their overall earnings throughout their history at the company.
> * Description: The system should show the users total earnings in the time they spent at the company.
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=24845010)
## Non-functional Requirements
- #1 The user will be timed out and logged out after 10 minutes of inactivity.
> * Description: The user being timed out will ensure that nobody else will gain access the account information in the time of inactivity. 
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=26095534)
- #2 the user will be allowed five login attempts before being blocked from logging in.
> * Description: BY blocking the user after 5 missed attempts it will ensure that nobody other that the user will be given the opportunity to access their data.
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=26095812)
- #3 The user will be timed out for 1 hour after their login attempt limit is met.
> * Description: This time out will ensure that if someone is trying to access the account in a hurry, the user will be notified and the attacker will have to wait one hour before trying again. In this time the user will become aware and can take preventative action. 
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=26096113)
- #4 The application will hold the employees earning data for 2 years after being terminated.
> * Description: By holding the user data for 2 years this will give the company the option to allow the former employee to keep previous data if they were to come back to the company at a future date.
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=26096482)
- #5 the users temporary ID will be deleted if the user does not login within 30 days.  
> * Description: If for some reason the new employee does not login within 30 days of the accounts creation, the account will be removed. It will then be necessary for the employee to contact a manager to get a new account. This will ensure that there are no temporary account not being used. 
 > - [Issue](https://github.com/orgs/AndyHolmCEN3073/projects/2/views/1?pane=issue&itemId=26096881)
## 3.1 Functions 
Define the fundamental actions that have to take place in the software in accepting and processing the inputs and in processing and generating the outputs, including 
* a) Validity checks on the inputs: The company will manager will be responsible for supporting an up to date list of locations that will be accesible through a drop down selection to avoid an invalid inputs when selecting a location. If a location is not yet listed and wishes to be selected, the user will have the option to chose an "other" category as a temporary hold. As for the monetary earnings, If no entry is given or a large entry is given the system will prompt the user to ensure that this is their intended value. For all inputs there will be a user validation where the user has to confirm the input they are giving. The only acceptable input in the case of money will be numbers. 
* b) Exact sequence of operations: The user 
* c) Responses to abnormal situations, including 
1. ) Overflow: If the number is too large it will not be accepted, there should not be an instance where overflow is possible. 
2. ) Communication facilities: If there is need for communication, the user will be prompted to reach out to a manager who will reach out to a developer to help solve the problem.
3. ) Error handling and recovery: The data will be stored in a cloud based database and therefore will never be corrupted by a possible local issue of a damaged server. Error handling will be processed by the development team. 
* d) Effect of parameters: The acceptable parameters will be known by the user, if it is the case that they enter invalid input they will be prompted and told the expected input of the system.
* e) Relationship of outputs to inputs, including 
1. ) Input/output sequences: The inputs (earnings in the form of floating point numbers) will be stored in the form they were inserted and retrieved as such.
2. ) Formulas for input to output conversion: There is no need for conversion, there may be need for summation depending on the filter the user decides upon. 

## 3.2 Performance requirements 
The application as a whole will need to handle many users at the same time. The static requirements of the system are listed below. 
## Static numerical requirements (Capacity): 
* a) The number of terminals to be supported: 100 separate terminals should be supported at the same time to allow for user no issues with employee performance.
* b) The number of simultaneous users to be supported: 150 users should be sustainable at a single time with limited performance issues.
* c) Amount and type of information to be handled: The application only needs to handle novel numerical data, all other data will be entered by and employee with authorization. 

## Dynamic numerical requirements
* a) Number of users on an average day: On any given day it can be expected that 50 users will login and use the application. 
* b) Maximum number of expected users: On the busiest days of the year it can be expected that up to 150 users will use the application in a given day. 
 
## Other requirements
* A user should not have to wait more than 1 minute to access their earnings data.
* during times of high traffic (60+ users), the user will be limited to a 10 minute viewing window before being rotated. 
## 3.3 Usability Requirements 

## 3.4 Interface requirements 
## Interfaces
* a) Name of item: Smart Phone 
* b) Description of purpose: To enter earnings data into the application.
* c) Source of input or destination of output: The source of the input will depend on the earning on any given day.
* d) Valid range, accuracy, and/or tolerance: The valid range of inputs include positive decimal numbers the user enters. 
* e) Units of measure: United States Dollars (USD) 
* f) Timing: The application will automatically update the inputs into the database. 
* g) Relationships to other inputs/outputs: Inputs from a Smart Phone will be treated the same as from a computer.
* h) Screen formats/organization: The user will interface with the mobile application, the screen will be oriented vertically.
* i) Window formats/organization: The window will center itself within the scree.
* j) Data formats: Input will be stored as floating point numbers. 
* k) Endmessages: Once the data in entered the user will be prompted that is has been received. 
## 3.5 Logical database requirements 
Specify the logical requirements for any information that is to be placed into a database, including: 
* a) Types of information used by various functions: The. data being stored will be in the form of floating point numbers. 
* b) Frequency of use: Every transaction will consist of either recall or entering new data.
* c) Accessing capabilities: The application will have direct access through connection to the database.
* d) Data entities and their relationships: The most important entities will be the user and earnings tables, their relationship will be user-earnings and will be the basis for data retrieval in the system.

## 3.6 Design constraints 
The only constraints acting upon the design of the system are those put in place by the stakeholder. At the stakeholders request, the users experience and ease of use was places before design. The only design constraints are those that pertain to the functional requirements. 
## 3.7 Software system attributes 
* a) Reliability - In order to ensure reliability within the application, rigorous testing will be done and consistent results will be needed before the product is ready for the user. 
* b) Availability - To ensure that the product is always available, the data will always be stored externally by a third party provider. If it were the case that the application was to ever be corrupted, this would mean the data itself would remain safe. The webpage would remain up so long as a secure connection was possible. 
* c) Security - In order maintain a secure connection to the data, it will be stored by a third party and any retrieval of the information will take place in a secure way with multiple laters of encryption. A webpage itself will have https level encryption and be secure.  
1. ) Utilize certain cryptographic techniques: Data Encryption, web page encryption. 
2. ) Keep specific log or history data sets: logs of all users who access the application. 
3. ) Restrict communications between some areas of the program: Users will not be allowed to communicate through the system.
4. ) Check data integrity for critical variables; 
5. ) Assure data privacy. 
* d) Maintainability - The application will be maintained in its entirety by the developers who created it. 
* e) Portability - The system will be easily ported to other systems and much of it will not be constrained by any physical stores of data.
1. ) Percentage of elements with host-dependent code: 10%
2. ) Percentage of code that is host dependent: 10%

## 3.8 Supporting information 
The SRS should contain additional supporting information including  
a. ) Sample input/output formats, descriptions of cost analysis studies, or results of user surveys; 
b. ) Supporting or background information that can help the readers of the SRS; 
c. ) A description of the problems to be solved by the software; 
d. ) Special packaging instructions for the code and the media to meet security, export, initial loading, or other requirements. 
The SRS should explicitly state whether or not these information items are to be considered part of the requirements.  
# 4. Verification 
The verification process will ensure that all requirements are met and that the software performs as intended. The verification process will include a series of tests and validations to ensure that the software is functioning correctly.

## Verification process 
* The first thing that will be done is to verify that all the requirements are well defined and measurable purpose.
* Next, testing will need to be done to ensure that the requirements meet the needs that they were set out to. 
## Acceptance Testing
* Given the webpage has a login screen, when the user enters their login information, then they will be logged into their account.
* Given the webpage in prompting the user to enter earnings, when the user does enter earning, the earning will be stored and viewable.
* Given the webpage is on the earnings view screen, when the user filters for location sort, their top earning locations should display at the top. 
* Given no account has been created for the user, when an unauthorized user tries to login, they will be denied access. 
These are a few examples of the acceptance tests that will be executed to ensure that all of the functional requirements that were verified earlier have been implemented and meet the needs of the client.


# 5. Appendices 
## 5.1 Assumptions and dependencies 
* The company will maintain an up-to-date list of locations accessible through a drop-down selection to avoid invalid inputs when selecting a location.

## Assumptions
* If a location is not yet listed, the user will have the option to choose an "other" category as a temporary hold.

* The user will be prompted to ensure that the entered monetary earnings are their intended value.

* For all inputs, there will be a user validation where the user has to confirm the input they are giving. The only acceptable input for monetary earnings will be numbers.

* The system will not accept entries that result in overflow, and there should not be an instance where overflow is possible.

* If there is a need for communication, the user will be prompted to reach out to a manager who will reach out to a developer to help solve the problem.

* The data will be stored in a cloud-based database and, therefore, will not be corrupted by a possible local issue of a damaged server.

* Error handling will be processed by the development team.

* The acceptable parameters for inputs will be known by the user. If it is the case that they enter invalid input, they will be prompted and told the expected input of the system.

* The inputs (earnings in the form of floating-point numbers) will be stored in the form they were inserted and retrieved as such.

* The Five Star Valet company is interested in optimizing the performance of its employees by analyzing their earnings data.
* The software will only track and store earnings data, and will not be used for any other purpose.
* The software will be accessible through both a mobile and web application, allowing employees to access their earnings data from anywhere.
* The software will allow employees to sort and filter their earnings data based on different metrics such as location, day of week, or date.*
* The software will have security measures in place to protect the sensitive earning data of employees.
* The software will be integrated with a third-party database service, namely Amazon Web Services.
* The software will be designed to be user-friendly and accessible to employees with limited technical proficiency.

## Dependencies 

* Third-party database provider: The application will store its data within an Amazon Web Services database. Therefore, the proper functioning of the application depends on the reliability and availability of the AWS database services.

* React and React Native: The specific user interface (UI) will be created using React and React Native. The proper functioning of the UI depends on the proper functioning of these technologies.

* Mobile and computer hardware: The hardware being used will either be mobile or computer. The proper functioning of the application depends on the reliability and compatibility of the hardware being used.

* Mobile and web application platforms: The user will interface with the product on either a mobile or web application. For the mobile application, the user will interact with application on either an iPhone (IOS) or Android phone for the mobile application and either a Mac, PC, or Linux machine can be used for the web application. The proper functioning of the application depends on the proper functioning of these platforms.
## 5.2 Acronyms and abbreviations
* API: Application Programming Interface
* OS: Operating System
* IOS: iPhone operating system
* UI: User Interfave
* USD: United States Dollars
* HTTPS: Hypertext Transfer Protocol Secure
* IP: Internet Protocol
