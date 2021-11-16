# Use Case Details
## Title: Login/Log out
Actor: Voter, Candidate.

### Scenario:

Candidate/Voter has put his/her name, age, email id, and phone number to create his/her account.
Candidate/Voter has put NID/CV so that the admin can verify and accept him/her as a candidate/Voter.
Pre-condition:

Candidates/Voters have devices that support internet service.
Candidates/Voters have an internet connection.
Candidates/Voters are familiar with web browsing and can interact with websites.
Candidates/Voters have registered on the system.
Postcondition:

Successful: Candidate/Voter can open and log in to his/her account successfully.
Unsuccessful: Due to a server problem candidate/Voter can’t log in to his/her account. A candidate/Voter may see an error message and the system is asking to try again.
Title: Voter panel
Actor: Voter

### Scenario:

This use case lists the candidates and resolutions available in the current election.
This use case collects the voter's ballot and sends them to the central receiving authority.
This use case displays the voter's ballot to them for confirmation prior to them being officially cast.
This use case processes the voter's identification and authorizes them to vote in the current election.
This use case records a voter's selection for an individual race or resolution.
This use case displays the voter's ballot to them as recorded locally and as recorded by the central voting authority.
This use case allows an Election Official to enter the list of registered voters for an election.
This use case displays the election results to the election official.
Exception:

Too many servers request is not controllable for the server.
Too many voters at the same time can cause server traffic.
voter Input error.
Precondition:

The voter has identified themself.
The voter has reviewed and accepted their selections.
The voter has completed their election selections.
The voting system has been properly initialized.
The voter has selected an election in which to vote.
The votes have been received without error by the reviewing authority.
The voting system has been properly initialized.
At least one voter has voted in the election.
Postcondition:

The possible voting options are displayed.
The votes have been confirmed by the central receiving authority.
The voter indicates that these votes are the ones they wish to submit.
The voter has been confirmed to be eligible to vote.
The voter has made a valid selection in an election.
The voter confirms that the votes have been properly received.
The voter has been confirmed to be eligible to vote.
A summary of the current results is displayed.
Title: Ask Question/Question Reply
Actors: Voter and Candidate

### Scenario:

This use case Voter asks a question about the candidate.
This use case Candidate read and reply to the following question.
This use case voters can view questions/answers by clicking the Question/Answer link.
This use case candidate also replies their answer through the link.
This use case voter can also read their question answer by pressing the link below.
Exception:

Too many servers request is not controllable for the server.
Too many voters at the same time can cause server traffic.
voter Input error.
Precondition:

The voter has the opportunity to ask themselves a question.
The voter has identified themself.
The voter has reviewed and accepted their selections.
The candidate feels free to answer their question.
Postcondition:

The voter indicates that these votes are the ones they wish to submit.
The voter has been confirmed to be eligible to vote.
Title: View Election Result
Actor: Voter & Candidate.

### Scenario:

Candidate/Voter has put his/her name, age, email id, and phone number to create his/her account.
Candidate/Voter has put NID so that the admin can verify and accept him/her as a candidate/Voter.
Pre-condition:

Candidates/Voters have devices that support internet service.
Candidates/Voters have an internet connection.
Candidates/Voters are familiar with web browsing and can interact with websites.
Candidates/Voters have registered on the system.
Postcondition:

Successful: Candidate/Voter can see the result successfully.
Unsuccessful: Due to a server problem candidate/Voter can’t see the result in his/her account. A candidate/Voter may see an error message and the system is asking to try again.
Title: User Registration
Actor: Voter/Candidate

Scenario:

Candidate/Voter has put his/her name, age, email id, and phone number to create his/her account.
Voter can ask questions/read answered by the candidate to clear any issue/confusion.
Candidate can read/answer questions asked by the voters to clear any issue/confusion.
Voter/Candidate will be given a hash password by the Election supervisor.
Candidates/Voters have to fill in the NID/ Voter Identification Number (VIN), password, and hash password areas to log in to the system.
Voter can choose his/her favorite candidate for voting.
Exception:

Too many server requests are not controllable for the server.
Voters/Candidates are giving wrong data, Input error.
Pre-condition:

Voters/Candidates have devices that support internet service.
Voters/Candidates have an internet connection.
Voters/Candidates are familiar with web browsing and can interact with websites.
Postcondition:

Successful: The voter/Candidate has registered into the system successfully.
Unsuccessful: Due to the overloaded server, voters/candidates can’t register into the system. A voter/Candidate may see an error message and the system is asking to try again.
Title: Candidate Panel
Actor: Candidate

### Scenario:

Candidate has put his/her name, age, email id, and phone number to create his/her account.
Candidate has put CV so that the admin can verify and accept him/her as a candidate.
Candidate can add promises to compel the voters so that he/she can get elected.
Candidate can read/answer questions asked by the voters to clear any issue/confusion.
Precondition:

Candidates have devices that support internet service.
Candidates have an internet connection.
Candidates are familiar with web browsing and can interact with websites.
Candidates have registered on the system.
Candidates have to log into the system to add promises or read/answer questions.
Postcondition:

Successful: Candidate has opened & logged in to his/her account successfully.
Unsuccessful: Due to a server problem candidate can’t log in to his/her account. A candidate may see an error message and the system is asking to try again.
Title: CV edit
Actor: Candidate

Scenario:

Candidate has put his/her name, age, email id, and phone number to create his/her account.
Candidates can go to their user profile.
Candidate can edit his/her CV using the free editing template.
Candidate can click the save and return option to save the changes and return to his/her profile.
Exception:

Too many server requests are not controllable for the server.
Candidates are giving wrong data, Input error.
Pre-condition:

Candidates have devices that support internet service.
Candidates have an internet connection.
Candidates are familiar with web browsing and can interact with websites.
Postcondition:

Successful: The Candidate has registered into the system successfully.
Unsuccessful: Due to the overloaded server, a candidate can’t register into the system. A Candidate may see an error message and the system is asking to try again.
Title: Online Vote
Actor: Voter

### Scenario:

Voter will be given a hash password by the Election supervisor.
Voters have to fill the Voter Identification Number (VIN), password, and hash password areas to log in to the system.
Voter can choose his/her favorite candidate for voting.
Exception:

Too many server requests are not controllable for the server.
Too many voters at the same time can cause server traffic.
Voter Input error.
Precondition:

Voters have devices that support internet service.
Voters have an internet connection.
Voters are familiar with web browsing and can interact with websites.
Voters have logged on to the system.
Postcondition:

Successful: The voter has logged in to the system successfully.
Unsuccessful: Due to the overloaded server, voters can’t log in to the system. A voter may see an error message and the system is asking to try again.
Title: Account update
Actor: Admin

Scenario:

An administrator selects the add/delete candidate task from the administrator session options list.
The administrator then selects the appropriate election to add/remove a candidate.
The admin then selects if he/she wants to add or remove a candidate.
If add is selected, the user is then asked to enter the name and personal information about the candidate.
If delete is selected the admin is presented with a list of candidates to delete. The admin selects the desired candidate to be deleted and presses 'ok', otherwise pressing 'cancel' to not delete anybody.
When completed the admin is asked if he/she would like to save the changes, If the admin answers "no", the changes are discarded, if the answer is "yes" the changes are saved.
The admin is then returned to the administrator session.
Exception:

Can not select multiple users at once and delete them or add them.
Precondition:

Admin has to has an internet connection.
Admin has to have devices to operate these actions.
Has to be logged in to act on this feature.
Title: Generate ID and password
Actor: Admin

Scenario:

Voters forget their password or ID then they press change password.
The Admin will generate a random password or ID and mail the user that code or ID.
Precondition:

Admin has to get notified that the user asking for a new code.
Admin will generate code through the system and mail the user. Then the user will be able to log in.
Postcondition:

User can not ask for this feature within 72 hours.