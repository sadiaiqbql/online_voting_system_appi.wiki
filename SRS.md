  # Software Requirements Specication for Online Voting System
**Prepared by**  
Shakil Ahmed (1712081042)   
Sadia Iqbal (1713008042)   
Maliha Afroz Mohona (1711561642)  
Syed Hasan Raihan (1610851642)  
Deep Saha (1612285642)      

***

North South University  
Dept. of Electrical and Computer Engineering  
CSE327  
Section-4  
Submitted to Md. Mushfique Anwar (MMA1)  
9th, July 2021   


***

## Revision History   


| Revision | Date       | Author(s)           | Description              |                                                                                           
|----------|------------|---------------------|--------------------------|
| 1        | 06-07-2021 | S.Iqbal             | Chapter1                 |              
| 2        | 06-07-2021 | M.A.Mohona          | Chapter2                 |
| 3        | 06-07-2021 | S.Ahmed             | Chapter3 (Functional)    |                                                                
| 4        | 06-07-2021 | S.H.Raihan & D.Saha | Chapter3 (Nonfunctional) |
| 5        | 09-07-2021 |                     | Final Version            |                                                                                         


***
# Chapter 1   
### Introduction   
Online voting will improve the proper way to keep information about votes it will enable The Independent National Electoral Commission (INEC) to achieve its aim during the election. Since the relevant information needed will be available and accurate, this can enable them to achieve their target in eradicating and prevention electoral mal-practices like the rigging of elections and other negating acts. We will make an Online Voting poll website for our project. We will make an Online Voting poll website for our project. We will make an Online Voting poll website for our project. An online Voting system is a poll system website in which people can register a vote of their choices. We will make this website using HTML, CSS, PHP, and MySQL. We will make the website for real-life uses and implement all the feature that will need to make easier for a user to vote. The Poll system will be used for university elections, club elections, and many more. The voter register is difficult to accommodate among others. Over the last few years, some election observers have suggested the introduction of electronic voting at the state and federal levels. The online voting system mainly addresses the voting phase. The electronic voting process using the online voting system should be cheaper than the present paper-based system been used by The Independent National Electoral Commission (INEC). Online voting is an electronic way of choosing leaders via a web-driven application. The advantage of online voting over the present manual system is that the voters have the choice of voting in their own free time and reduced congestion. It also minimizes errors in vote counting. The individual votes are submitted in a database that can be queried to nd out who the aspirants for a given post have the highest number of votes. With the online voting system, a voter can use his/her voting right online without any difficulty. He/she has to register as a voter before being authorized to vote. The registration should be done prior to the voting date to enable data updates on the database.   
#### 1.1 Purpose   
Online Voting System is a system that enables all citizens to cast their vote
online. The purpose is to increase the voting percentage across the country,
as in the present system people have to visit the booth to cast their vote and
those people who live out of their home town are not able to cast vote during
the elections. So due to this the voting percentage across the country is very
less. Through this software, those people who live out of their hometown will
also be able to cast their votes as this system is online. And this software is on
a blockchain platform so it's secure, immutable, and cannot be manipulated.   
#### 1.2 Intended Audience   
This SRS is an easy guide for the developers (us), the professor who can act
as our client, and the project managers. It will help in building the application
with the flow and also provide a clear vision of the application before we actually
start making the application. The SRS has been divided into different chapters
and further into sub-sections to make it easy for each audience to develop an
understanding of the details and aims of the software. Chapter 1 is typically
related for the client and the developers to understand the development stages
of the application. It provides a general overview and puts us on the path of what
do we have to achieve. Chapter 2 is related to the overall description of the
application which provides the different interfaces, and the platforms to be used
in app development. Hence it concerns the developers and project managers
but somehow the clients are also involved because the application developed
should be compatible with their systems. Other remaining chapters related to
the development side include the details of requirements, the look of the
application (interfaces), safety and security constraints.   
#### 1.3 Intended Use   
The three main users of this system would be:    
                                                                                                                                                                                                                                         
  *  **Administrator:** Creates the voting lobby, sets lobby to public or private, adds candidates to lobby, and
sets the date and time the voting period will end. Administrators can vote
during the voting period.                                                                                                                                
* **Voter:** Joins lobby of choice with associated Meta Mask wallet, receives voting token upon registration, votes before the time ends.   
* **Candidates:** Added to the lobby by the administrator by wallet address, tokens are
received by this address during voting phases, candidates can vote. However other stakeholders could be a maintenance person, a development team to provide updated versions to meet the changing requirements with time, and also to make the application compatible with existing common machines. A technical expert would be required to troubleshoot the bugs that might occur when the system and been deployed and implemented.       
#### 1.4 Product Scope   
In the 21st century, the archaic methods of voting worry us, therefore, building
a simple web application is not preferable for this purpose because the votes
can be changed, the voting rules can be changed and the trust of the voters is
lost. For these reasons, we are revolutionizing the voting process. An e-voting App is not only secure from corruption but also provides strong resistance to hacking and other Cybercrimes. It can be built within the given time frame and budget. The most important factor of this application is that not even the programmers can alter the votes once submitted by voters. It is easy to log into, feasible and easy to use, transparent, audible the core problems of the prevailing voting systems.   
#### 1.5 Risk Denation   
But online voting is far from dead in the water. Using the Internet is also much
safer for some parts of the voting process, like registration, casting, and collecting votes. New techniques to improve the integrity, security, and anonymity of online voting systems are under development. For example, cryptographic features capable of verifying that votes have been recorded, counted, and declared accurately could be implemented separately from the computer hardware and software that is actually collecting those votes. Such an approach could be a game-changer. Enabling anatomized verification of votes collected via divers and comparatively insecure devices such as smartphones. For the digital generation, unsupervised polling via mobile devices may be the "killer app" of E-voting. For that to become a reality, device security will still need to be strengthened. Biometrics (such as fingerprint scanning) and two-factor authentication (such as when a bank requires a customer to enter both a password and a code sent to his or her mobile phone) could help solve these issues. Beyond enhanced security and audit ability, greater public acceptance of and trust are also essential.      
# Chapter 2    
### Overall Description   
Online Voting is a web-based voting system that will help to manage elections
easily and securely. This voting system can be used for casting votes during the
elections held in colleges, etc. In this system, the voter does not have to go to the
polling booth to cast their vote. Users can use their personal computers to cast
their votes. An online voting system is a poll system website in which users can register
votes of their choices. We will make the website using HTML, CSS, PHP, and MySQL.
We will make the website for real-life uses and implementation all the feature
that will need to make easier for a user to vote. The poll system will be used for
university elections, club elections, and many more. There is a database which is
maintained in which all the name of the voters with their complete information
is stored. The voter is assigned a voter ID with which he/she can use to log in to
the system and cast his/her vote. If invalid/wrong details are submitted, then
the person is not registered to vote. Once the user logs in, they will be provided
with a password which has to be entered by the user before casting his/her
vote. The password will be destroyed after casting their respective vote. The
advantage of online voting is that the voters have the choice of voting in their
own free time and there is reduced congestion. It also minimizes errors in
vote counting. The individual votes are submitted in a database which can be
queried to nd out who of the aspirants for a given post has the highest number
of votes.   
#### 2.1 User Classes and Characteristics   
##### Feature of online voting system:   
   *  Admin Panel.  
*  Voter Panel.   
*  Candidate Panel.   
*  Ask Question.   
*  View Election Result.   
*  User Registration.    
*  Login / Logout.    
*  CV Edit.    
*  Account Update.    
*  Generate Id and Password.    
*  Online Vote.   
1. **Admin Panel:** Here, Admins have the full control over the application.
They manage the whole system and all the information like add, update, delete
the Voter and Candidates registrations etc.  
2. **Voter Panel:** Here, the Voters can create, update accounts, add personal
information, can see the selected candidates, ask question,s etc.   
3. **Candidate Panel:** Here, the Candidates can Create/update account,
update CV, add/edit Promises, answer questions, etc.   
4. **View election result:** This functionality provides Voters to see the
voting result.   
5. **User registration:** That system will be used by the users who have
been registered to the system. The main actor of the registry operator is the
voter. The registration operator is approved by the admin panel.    
6. **Login/Logout:** All of the system users login to the system by their user ids
and password. All of the users are the main actor of this use case.   
7. **CV edit:** This function provides the Election candidate to edit his CV
information on his own prole. The election candidate is the main actor of that
functionality.   
8. **Account update:** By using the election candidate may change his password that enters the system. The main actor of this use case is the Admin.   
9. **Generate Id and Password:** By using this function Admin will
generate a password which will be used at voting operation by the voters. Main
The actor of this operation is Admin.   
10. **Online vote:** This is the main function of the system that provides online
voting for the users. The main actor is the voter(user) and votes are collected in
the database.    
#### 2.2 User Needs   
Online Voting has been used in lots of countries with the development of government technologies in the past years. Generally in these countries, 
electronic voting is supervised by the presence of the independent electoral au-
authorities. The specific electronic voting machines are used at polling stations
for voting operations. At this time, it would not be legal and practical to
develop a comprehensive remote Internet voting system that would completely
replace the current paper process used for voter registration, voting, and the
collection of initiative, referendum, and recall petition signatures. To achieve the
goal of providing voters with the opportunity to cast their ballots at any time
from any place via the Internet, this task force believes that the elections process
would be best served by a strategy of evolutionary rather than revolutionary
change.    
#### 2.3 Operating Environment    
We are gonna use HTML, CSS, PHP, and Mysql for the website. In this project,
we choose the PHP framework for the website. We will make a database for admin and
users to create accounts on the website and log in to vote their choice. It will have
a registration system, login system, a different pages for the admin panel. Admin can view the
poll to see which nominees are winning and how many votes each of them got. Users
can register and vote their particular choices of their nominee. Each of them can
vote for only one of the nominees. For this project, we will need, knowledge Of basic
understanding Of HTML, CSS, Xampp, and PHP.    
   *  Operating System : Windows and Linux operating system.   
* Framework: Django.   
* Design(frontend): HTML.    
* Programming language(backend): PHP.   
* Database Conguration: MySQL.    
#### 2.4 Constraints    
There are a few inevitable limitations that have been taken into consideration
when creating the online voting system web application and amongst them some
of which includes:     

* Use of English language only (US and UK English), no support for multiple
languages.    
* Availability of internet connection is required. As it is a web-based app it
cannot be used offline because of the continuous input of data of the users.
Any form of internet problem may disable the online payment methods.    
* Less chances of the maintenance of storing the backup information.   
* Possibilities of Cyberattacks by Cybercriminals.   
* Possible technical problems endured during online payments.   
* Security Concerns.   
#### 2.5 Assumptions   
   * The end-user knows English and have basic knowledge of computer.    
* Roles and tasks are pre-dened.    
* The voting results will be managed and calculated by the Blockchain.   
* Administrator is created in the system already.   
# Chapter 3   
### Requirements    
#### Specic Requirements   
There are mainly two types of Requirements.  
* Functional Requirements.  
* Non Functional Requirements.   
#### 3.1 Functional Requirements   
**Authorize Actor:**   
This use case is the starting point for any interaction with the information
system. It is a general use case specialized for organizers, i.e. "Authorise organizer" and users i.e. "Authorise user". Manage Electors: The fundamental
assumption of this system use case is that almost all citizens above a certain
age should be able to participate in the election procedure. It is practically
infeasible for election organizers to manually enter all electors into the system.
The system should thus be able to import an electronic list of electors. Manage
Parties: This system use case is purely operational and is not directly linked to
any business use case of our voting model.      
**Manage Candidates:**   
This system will manage the candidates participating in the elections.       
**Preview Ballots:**   
This use case provides the ability to anyone to preview the electronic ballots
for any election.    
**Provide Party Info:**    
This use case can be available either before the voting procedure or during
the actual voting.    
**Cast Vote:**   
This is an important use case as it is the crux of our decentralized E-voting
systems it poses the major part of the problems with regards to security.    
**Tally Votes:**   
This system use case deals with the tally calculation.   
**Normal Interactive Mode:**   
The application has three types of users.      
The normal user: The Voters, who want to vote for the respective candidates by their choosing, and The Candidates,
who want to get elected. Lastly The Admin users or the super keys.   
#### System Features:    
**Sign-up:**   
As a user, I want to register my identity So that I can use all the features
of this web application.     
   
**Confirmation:**   
* The voter needs to enter the system homepage and clicks the "Register now"
button.   
* Voter has to input his/ her identity (user id, full name, email, password,
phone no, address, age, gender, etc.).   
* Voter also needs to uploads a picture for Voter Identity Card (VID).      
* If the registration information doesn't match all the criteria, the voter
won't be able to register.    
* After the registration, the voter will get a confirmation email to the provided email.      
* Voter can also be signed up through a google/ Facebook account, but have
to verify after registration.   
* After successful registration, the voter can avail themselves of the designated features of the web application.    
#### Login:   
As a user, I want to login So that I can use the services of the application.     
   
**Confirmation:**      
* In the sign-up process, a voter has to give one unique user id and a strong
password.   
* Voter has to input the correct user id and password to login.   
* If the voter inputs the wrong id/pass, they won't be able to login.   
* The voter can click forget password button to get a new password if he/she
forgot the current one.   
#### Update Account:    
As a user, I want to have the opportunity to update my account if I need to
change anything from my prole.    
    
**Confirmation:**    
* Voters can add all the basic information to their prole.   
* Voter can add several issues/problems to their prole.   
* Voters can edit their prole manually.   
* Voters can upload/update his/her prole pictures.    
* Voter can reset password through email or phone number.        
#### View Candidate's Information:    
AS a User, I want to check the candidate's information so I can choose myself
whom to vote.    
         
**Confirmation:**    
* Voter selects the candidate from candidate list by mouse clicking.   
* Voter clicks on the candidate's prole link to check their prole.    
* Voter can reach the general information about the candidates by clicking their
CV link.    
#### Ask Question to A Candidate:     
As a User, I want to have the opportunity to ask questions to the candidates
to know about them and their aim.     
    
**Confirmation:**     
* Voter can view questions/answers by clicking the "Questions/Answers"
link.    
* Voters can also write their question on the text eld.     
* Voter can send his question by pressing the "Send Question" link.        
#### Vote Online:     
As a User, I want to use this System to vote online, so that I don't have to
go to the voting center for online voting.     
    
**Confirmation:**    
* Voter gets a hash password from the Election supervisor.    
* Voter lls the Voter Identication Number (VIN), password, and hash
password areas.    
* Voter press \ log in" button.       
* If the login operation is not verified the system prompts an error message
and returns to login page.        
* If login operation is verified, The system will prompt the list of parties/candidates.         
* Voter presses the "vote" button for the voting process.    
* If the operation is successful, voters marked as \ Online Voted" by the
system and the System automatically return to the login page.   
#### View Election Results:       
As a User, I want to view the Election results so that I can check if my elected candidate won the election or not.     

**Confirmation:**    
* Voters can view the election results by clicking the "Election Results" link.    
* Voters can choose specific Election eld and press click on button "show
results".    
* The system displays the required information according to the selected
choices.    
#### Open Candidate Account:    
As a Candidate User, I want to open an account on this application so that
I can use this service to participate in the election as a Candidate.    

**Confirmation:**   
* Candidate can select "Create Candidate Accounts" from the menu.   
* Candidate opens a new form for every official Candidate.   
* Candidate can fill the form according to his/her information.      
* Candidates press the "Generate password" button.           
* The system creates an account and password for that candidate.      
* Candidate then need to finish the task by pressing on "Finish" button.   
#### CV Add/Edit (Candidate):       
As a Candidate User, I want to add/edit my CV so that the voter can see
my CV.    

**Confirmation:**       
* Candidates can go to their user prole where there is a link called \View
And Edit CV".    
* The Candidate can click the "View And Edit CV" link to edit his/her CV.    
* The Candidate edits his/her CV using the free editing template.    
* The Candidate clicks the "Save And Return" option to save the changes and
return to his/her prole.    
#### Add /Edit Promises:    
As a Candidate User, I want to add/edit my promises so that the Voters can
check what promises I will fulfill if I get elected.   

**Confirmation:**   
* Candidates can go to their user prole where there is an option called "Add
Or Edit Promises".   
* The Candidate can click the "Add Or Edit Promises" link to add/edit
his/her promises.    
* The system opens a new page that contains the candidate's promises with
data in it if any in edit mode.    
* The Candidate clicks the "Save And Return" button to save the changes and
return to his/her prole.    
#### Read / Answer Questions:    
As a Candidate User, I want to read/answer the Voter questions so that
I clear any issue/confusion if they have any.    

**Confirmation:**    
* Candidates can go to their user prole where there is an option called
"Questions".       
* The system opens a new page that contains the questions from the voters.    
* The Candidate can click on the questions to read and answer them on the
provided answer text box if there are any.        
* The Candidate clicks "Reply and send" to save and send answers of the
questions.    
* Candidate clicks on \Return" button to return to his/her prole.    
#### Admin User:    
As an Admin user, I want to have full control over the application So that
it will be helpful to manage for the authorized admin users.    

**Confirmation:**    
* An authorized login option full name, ID, and password.    
* An email Notication over every login.    
* A stop request option where the admin has to specify the number of
requests, after that the request will be stopped until the admin nish
previewing every request.    
* Specific id generates for every voter as well as Candidates.    
* Filter/update option for every registered Voter.    
* Ban user (both Voter and Candidate) option for violation rules.     
# 3.2 Non Functional Requirements        
#### 3.2.1 Performance Requirements:    
* Response time of e-vote should be less than 5 seconds most of the time. Response time refers to the time that the user should wait for before getting a
response from the system after querying it.    
* E-vote shall show no visible deterioration.    
* E-voting system server will be down for 2 hours after every 12 hours of
continuous run-time for maintenance and shall only be up and running during
voting periods.     
* Votes will be updated on to the platform within 10 seconds of entering
and confirming the vote and a conformation shall be provided within the next
minute.           
* E-vote shall support up to a million voters at a time.        
#### 3.2.2 Safety Requirements    
* To prevent data loss just in case of system failure, the results of votes that
are polled till then need to be saved in database.    
* In case ECA detects any security problem within the system, he should
be ready to pack up the system and stop all connections to the server
immediately to preserve already polled votes.    
* The system must be capable of recovering itself from previous crashes and
retain the voting process.    
* The system ought to warn ECA users regarding the malfunction of the
system.    
* Votes must only be placed once by each voter.    
* Votes may not be altered in any way shape or form.        
* Voting rules are to be immutable, even to the admin of E-vote Security.       
#### 3.2.3 Security Requirements     
* Since our E-voting system is based on a blockchain, it provides an exceptional level of security since the technology is decentralized in nature and
therefore does not rely on one central point of control. It is a digital ledger
of transactions with every device having a complete copy of the data. A
lack of a single authority makes the E-voting system fairer and consider-
ably more secure. Instead of depending on a central authority to securely
transact with other users, our E-voting system utilizes innovative consensus protocols across a network of nodes, to validate votes and record them
in a manner that is incorruptible. Since the data is saved on multiple
devices, it is extremely secured even if one or two devices malfunction.    
* The records transaction between client and server must be encrypted the
use of SSL technology.        
* All the passwords that are generated or popular must be saved in the database
in an encrypted form.           
* To forestall assaults the system needs to generate random phrases and ask
the user to enter it efficiently for more than one try.   
    
**Reliability**        
* The online voting system shall be enough to have a high degree of fault
tolerance for example if there is an invalid entry, the system should not crash
and shall identify the invalid input and produce a suitable error message.   
* The Online voting system shall be able to recover from hardware failure.    
* The Online voting system shall impose a successful voter determination
strategy in order to determine a successful vote to avoid multi-voting.    
* The Online Voting system should available during the voting hours of the
voting day.   
    
**Integrity**        
* An administrator should be authenticated before having the access to the system.    

**Scalability**    
* The system should be able to expand to meet the future needs of the organization
and still able to serve the purpose for which it was built.    
    
**Usability**    
* Users should be able to understand the menu and options provided by the
system.        
* The system should provide an easy-to-use interface so that the users do
not strain to interact with the system.     
    
**Availability and Accessibility**    
* The system should be able to running whenever needed.     
    
**Inter-Operability**    
* The system should be able to work with other existing systems. I should
ensure backward and forward compatibility.         
#### 3.2.4 Error Handling     
Any type of errors should be automatically detected and xing must be immedi-
ate. However, if few unexpected errors occur an error message will be provided
to keep the user interested and engaged with the website rather than leaving
them. Also using prompts to take them back to other areas of the site will be
included. Personalized error messages will be provided to make them part of
the website to keep the users logged in.      

***
       
# A Appendix    
## Glossary    
    
**SRS:** A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction.   

**NID:** The National Identity Card (NID) is a compulsory identity document
issued to every Bangladeshi citizen upon turning 18 years of age. The NID is
a government-issued photo ID just like the Bangladeshi Driver's license, which
is also a biometric, microchip embedded, smart identity card. The NID is
required by Bangladeshi citizens for multiple essential public services, such as
obtaining utility connections, as well as private services, such as opening bank
accounts, in Bangladesh.    
    
         
     
    
       
