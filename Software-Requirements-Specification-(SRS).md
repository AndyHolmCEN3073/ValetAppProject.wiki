The specific requirements clause of the SRS should be organized such that a consensus of the system stakeholders agrees that the organization method aids understanding of the requirements. There is no one optimal organization for all systems.  
	Identification 
	Title  
	Revision notice - The title and a revision notice uniquely identify the document. Revision information may include the project name, version number of the document, date of release, approved signature, a list of subclauses that have been changed in the current version of the document, and a list of version numbers and dates of release of all previous versions of the document. 
	Front matter 
	Include the following front matter: 
	A table of contents 
	A list of figures 
	A list of tables 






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

*	Reference to further User Characteristics information. [LINK](https://github.com/AndyHolmCEN3073/ValetAppProject/wiki/User-Characteristics) 
*	Identify each document by title, report number (if applicable), date and publishing organization; 
*	Specify the sources from which the references can be obtained. 
*	This information may be provided by reference to an appendix or to another document. The references information should be subdivided into a 'Compliance' section, containing references to those cited documents containing requirements which are included by that citation and a ‘Guidance' section, containing reference to those cited documents containing information, but no requirements. 
# 3. Requirements 
Specify all of the software requirements to a level of detail sufficient to enable designers to design a software system to satisfy those requirements.  
Specify all of the software requirements to a level of detail sufficient to enable testers to test that the software system satisfies those requirements. 
At a minimum, describe every input (stimulus) into the software system, every output (response) from the software system, and all functions performed by the software system in response to an input or in support of an output. 
The specific requirements should: 
* a) Be stated in conformance with all the characteristics described in subclause 5.2 of this International Standard. 
* b) Be cross-referenced to earlier documents that relate. 
* c) Be uniquely identifiable.  
## 3.1 Functions 
Define the fundamental actions that have to take place in the software in accepting and processing the inputs and in processing and generating the outputs, including 
* a) Validity checks on the inputs 
* b) Exact sequence of operations  
* c) Responses to abnormal situations, including 
1. ) Overflow 
2. ) Communication facilities 
3. ) Error handling and recovery 
d. ) Effect of parameters 
* e) Relationship of outputs to inputs, including 
1. ) Input/output sequences 
2. ) Formulas for input to output conversion 
It may be appropriate to partition the functional requirements into subfunctions or subprocesses. This doeswe not imply that the software design will also be partitioned that way.  
## 3.2 Performance requirements 
Specify both the static and the dynamic numerical requirements placed on the software or on human interaction with the software as a whole. 
Static numerical requirements may include the following: 
* a) The number of terminals to be supported; 
* b) The number of simultaneous users to be supported; 
* c) Amount and type of information to be handled. 
Static numerical requirements are sometimes identified under a separate section entitled Capacity. 
Dynamic numerical requirements may include, for example, the numbers of transactions and tasks and the amount of data to be processed within certain time periods for both normal and peak workload conditions. 
The performance requirements should be stated in measurable terms. 
For example, 
95 % of the transactions shall be processed in less than 1 second. 
rather than, 
An operator shall not have to wait for the transaction to complete.  
## 3.3 Usability Requirements 
Define usability (quality in use) requirements. Usability requirements and objectives for the software system include measurable effectiveness, efficiency, and satisfaction criteria in specific contexts of use.  
See [https://www.clarrus.com/resources/articles/software-quality-attributes/](https://www.google.com/url?q=https%3A%2F%2Fwww.clarrus.com%2Fresources%2Farticles%2Fsoftware-quality-attributes%2F&sa=D&sntz=1&usg=AOvVaw2U_KpAvbZf3royVgpe3EJC)  
## 3.4 Interface requirements 
Define all inputs into and outputs from the software system. The description should complement the interface descriptions in 9.5.3.3.1 through 9.5.3.3.5, and should not repeat information there. 
Each interface defined should include the following content: 
* a) Name of item; 
* b) Description of purpose; 
* c) Source of input or destination of output; 
* d) Valid range, accuracy, and/or tolerance; 
* e) Units of measure; 
* f) Timing; 
* g) Relationships to other inputs/outputs; 
* h) Screen formats/organization; 
* i) Window formats/organization; 
* j) Data formats; 
* k) Command formats; 
* l) Endmessages.  
## 3.5 Logical database requirements 
Specify the logical requirements for any information that is to be placed into a database, including: 
* a) Types of information used by various functions; 
* b) Frequency of use;  
* c) Accessing capabilities; 
* d) Data entities and their relationships; 
* e) Integrity constraints; 
* f) Data retention requirements.  
## 3.6 Design constraints 
Specify constraints on the system design imposed by external standards, regulatory requirements, or project limitations.  
## 3.7 Software system attributes 
Specify the required attributes of the software product. The following is a partial list of examples: 
* a) Reliability - Specify the factors required to establish the required reliability of the software system at time of delivery. 
* b) Availability - Specify the factors required to guarantee a defined availability level for the entire system such as checkpoint, recovery, and restart. 
* c) Security - Specify the requirements to protect the software from accidental or malicious access, use modification, destruction, or disclosure. Specific requirements in this area could include the need to: 
1. ) Utilize certain cryptographic techniques; 
2. ) Keep specific log or history data sets; 
3. ) Assign certain functions to different modules; 
4. ) Restrict communications between some areas of the program; 
5. ) Check data integrity for critical variables; 
6. ) Assure data privacy. 
d. ) Maintainability - Specify attributes of software that relate to the ease of maintenance of the software itself. These may include requirements for certain modularity, interfaces, or complexity limitation. Requirements should not be placed here just because they are thought to be good design practices.  
* e) Portability - Specify attributes of software that relate to the ease of porting the software to other host machines and/or operating systems, including: 
1. ) Percentage of elements with host-dependent code; 
2. ) Percentage of code that is host dependent; 
3. ) Use of a proven portable language; 
4) Use of a particular compiler or language subset; 
5) Use of a particular operating system.  
## 3.8 Supporting information 
The SRS should contain additional supporting information including  
a. ) Sample input/output formats, descriptions of cost analysis studies, or results of user surveys; 
b. ) Supporting or background information that can help the readers of the SRS; 
c. ) A description of the problems to be solved by the software; 
d. ) Special packaging instructions for the code and the media to meet security, export, initial loading, or other requirements. 
The SRS should explicitly state whether or not these information items are to be considered part of the requirements.  
# 4. Verification 
Provide the verification approaches and methods planned to qualify the software. The information items for verification are recommended to be given in a parallel manner with the information items in subclause 9.5.10 to 9.5.17.  
(parallel to subsections in Section 3) 
# 5. Appendices 
## 5.1 Assumptions and dependencies 
List each of the factors that affect the requirements stated in the SRS. These factors are not design constraints on the software but any changes to these factors can affect the requirements in the SRS. For example, an assumption may be that a specific operating system will be available on the hardware designated for the software product. If, in fact, the operating system is not available, the SRS would then have to change accordingly.  
## 5.2 Acronyms and abbreviations