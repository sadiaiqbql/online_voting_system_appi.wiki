## Use Case Details
  
### Title: Login/Log out       

Actor: Voter, Candidate.       

Scenario:         
   
1. Candidate/Voter has put his/her name, age, email id, and phone number to create his/her account.        
2. Candidate/Voter has put NID/CV so that the admin can verify and accept him/her as a candidate/Voter.      
   
Pre-condition:         

1. Candidates/Voters have devices that support internet service.        
2. Candidates/Voters have an internet connection.        
3. Candidates/Voters are familiar with web browsing and can interact with websites.           
4. Candidates/Voters have registered on the system.           

Postcondition:         

1. Successful: Candidate/Voter can open and log in to his/her account successfully.        
2. Unsuccessful: Due to a server problem candidate/Voter can’t log in to his/her account. A candidate/Voter may see an error message and the system is asking to try again.     


### Title: Voter panel    

Actor: Voter    

Scenario:    

1. This use case lists the candidates and resolutions available in the current election.    
2. This use case collects the voter's ballot and sends them to the central receiving authority.    
3. This use case displays the voter's ballot to them for confirmation prior to them being officially cast.    
4. This use case processes the voter's identification and authorizes them to vote in the current election.    
5. This use case records a voter's selection for an individual race or resolution.    
6. This use case displays the voter's ballot to them as recorded locally and as recorded by the central voting authority.    
7. This use case allows an Election Official to enter the list of registered voters for an election.    
8. This use case displays the election results to the election official.    

Exception:     

1. Too many servers request is not controllable for the server.    
2. Too many voters at the same time can cause server traffic.    
3. voter Input error.    

Precondition:     

1. The voter has identified themself.   
2. The voter has reviewed and accepted their selections.    
3. The voter has completed their election selections.    
4. The voting system has been properly initialized.    
5. The voter has selected an election in which to vote.    
6. The votes have been received without error by the reviewing authority.    
7. The voting system has been properly initialized.    
8. At least one voter has voted in the election.    

Postcondition:    

1. The possible voting options are displayed.   
2. The votes have been confirmed by the central receiving authority.    
3. The voter indicates that these votes are the ones they wish to submit.   
4. The voter has been confirmed to be eligible to vote.   
5. The voter has made a valid selection in an election.   
6. The voter confirms that the votes have been properly received.   
7. The voter has been confirmed to be eligible to vote.   
8. A summary of the current results is displayed.   

### Title: Ask Question/Question Reply     

Actors: Voter and Candidate    

Scenario:     

1. This use case Voter asks a question about the candidate.    
2. This use case Candidate read and reply to the following question.    
3. This use case voters can view questions/answers by clicking the Question/Answer link.    
4. This use case candidate also replies their answer through the link.    
5. This use case voter can also read their question answer by pressing the link below.    

Exception:        

4. Too many servers request is not controllable for the server.    
5. Too many voters at the same time can cause server traffic.    
6. voter Input error.       

Precondition:    

1. The voter has the opportunity to ask themselves a question.   
2. The voter has identified themself.   
3. The voter has reviewed and accepted their selections.   
4. The candidate feels free to answer their question.    

Postcondition:   

1. The voter indicates that these votes are the ones they wish to submit.    
2. The voter has been confirmed to be eligible to vote.    

### Title: View Election Result       

Actor: Voter & Candidate.       

Scenario:        
   
1. Candidate/Voter has put his/her name, age, email id, and phone number to create his/her account.       
2. Candidate/Voter has put NID so that the admin can verify and accept him/her as a candidate/Voter.     
   
Pre-condition:        

1. Candidates/Voters have devices that support internet service.        
2. Candidates/Voters have an internet connection.        
3. Candidates/Voters are familiar with web browsing and can interact with websites.        
4. Candidates/Voters have registered on the system.          

Postcondition:        

1. Successful: Candidate/Voter can see the result successfully.        
2. Unsuccessful: Due to a server problem candidate/Voter can’t see the result in his/her account. A candidate/Voter may see an error message and the system is asking to try again.       

### Title: User Registration         

Actor: Voter/Candidate         

Scenario:     
   
1. Candidate/Voter has put his/her name, age, email id, and phone number to create his/her account.       
2. Voter can ask questions/read answered by the candidate to clear any issue/confusion.    
3. Candidate can read/answer questions asked by the voters to clear any issue/confusion.      
4. Voter/Candidate will be given a hash password by the Election supervisor.         
5. Candidates/Voters have to fill in the NID/ Voter Identification Number (VIN), password, and hash password areas to log in to the system.              
6. Voter can choose his/her favorite candidate for voting.         

Exception:    

1. Too many server requests are not controllable for the server.     
3. Voters/Candidates are giving wrong data, Input error.          

Pre-condition:         

1. Voters/Candidates have devices that support internet service.            
2. Voters/Candidates have an internet connection.            
3. Voters/Candidates are familiar with web browsing and can interact with websites.    
        
Postcondition:     

1. Successful: The voter/Candidate has registered into the system successfully.            
2. Unsuccessful: Due to the overloaded server, voters/candidates can’t register into the system. A voter/Candidate may see an error message and the system is asking to try again.    

### Title: Candidate Panel   

Actor: Candidate    
   
Scenario:    
   
1. Candidate has put his/her name, age, email id, and phone number to create his/her account.   
2. Candidate has put CV so that the admin can verify and accept him/her as a candidate.    
3. Candidate can add promises to compel the voters so that he/she can get elected.
4. Candidate can read/answer questions asked by the voters to clear any issue/confusion.   

Precondition:    

1. Candidates have devices that support internet service.    
2. Candidates have an internet connection.    
3. Candidates are familiar with web browsing and can interact with websites.    
4. Candidates have registered on the system.    
5. Candidates have to log into the system to add promises or read/answer questions.    

Postcondition:    

1. Successful: Candidate has opened & logged in to his/her account successfully.    
2. Unsuccessful: Due to a server problem candidate can’t log in to his/her account. A candidate may see an error message and the system is asking to try again.    

### Title: CV edit        

Actor: Candidate        

Scenario:    
   
1. Candidate has put his/her name, age, email id, and phone number to create his/her account.       
2. Candidates can go to their user profile.      
 3. Candidate can edit his/her CV using the free editing template.       
5. Candidate can click the save and return option to save the changes and return to his/her profile.                  

Exception:     

1. Too many server requests are not controllable for the server.      
3. Candidates are giving wrong data, Input error.          

Pre-condition:         

1. Candidates have devices that support internet service.             
2. Candidates have an internet connection.             
3. Candidates are familiar with web browsing and can interact with websites.
             
Postcondition:           

1. Successful: The Candidate has registered into the system successfully.             
2. Unsuccessful: Due to the overloaded server, a candidate can’t register into the system. A Candidate may see an error message and the system is asking to try again.     
    

### Title: Online Vote    

Actor: Voter    

Scenario:   

1. Voter will be given a hash password by the Election supervisor.   
2. Voters have to fill the Voter Identification Number (VIN), password, and hash password areas to log in to the system.         
3. Voter can choose his/her favorite candidate for voting.    

Exception:

1. Too many server requests are not controllable for the server.
2. Too many voters at the same time can cause server traffic.
3. Voter Input error.     

Precondition:    

1. Voters have devices that support internet service.        
2. Voters have an internet connection.        
3. Voters are familiar with web browsing and can interact with websites.        
4. Voters have logged on to the system.    

Postcondition:

1. Successful: The voter has logged in to the system successfully.        
2. Unsuccessful: Due to the overloaded server, voters can’t log in to the system. A voter may see an error message and the system is asking to try again.   

### Title: Account update   

Actor: Admin   
   
Scenario:    
   
1. An administrator selects the add/delete candidate task from the administrator session options list.    
2. The administrator then selects the appropriate election to add/remove a candidate.    
3. The admin then selects if he/she wants to add or remove a candidate. 
4. If add is selected, the user is then asked to enter the name and personal information about the candidate. 
5. If delete is selected the admin is presented with a list of candidates to delete. The admin selects the desired candidate to be deleted and presses 
   'ok', otherwise pressing 'cancel' to not delete anybody.  
6. When completed the admin is asked if he/she would like to save the changes, If the admin answers "no", the changes are discarded, if the answer is 
   "yes" the changes are saved. 
7. The admin is then returned to the administrator session. 

Exception:    
 
1. Can not select multiple users at once and delete them or add them.   

Precondition:    
   
1. Admin has to has an internet connection.   
2. Admin has to have devices to operate these actions.   
3. Has to be logged in to act on this feature.   

### Title: Generate ID and password
    
Actor: Admin    
    
Scenario: 

1. Voters forget their password or ID then they press change password.  
2. The Admin will generate a random password or ID and mail the user that code or ID.    
    
Precondition:   

1. Admin has to get notified that the user asking for a new code.   
2. Admin will generate code through the system and mail the user. Then the user will be able to log in.    
 
Postcondition:    
   
1. User can not ask for this feature within 72 hours.        