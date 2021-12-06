# Coding Standard: PHP    

# Closing PHP tag:    
 
Files containing omit PHP code should always omit the closing PHP tag (?>). This prevents many of the elusive white screens of death.     
# File naming conventions:     
 
All file names must be all lower case. No exceptions.    
Example: login.php    
catagories.php    
home.php    
    
# Class Name:    
Class name should use underscores to separate words, and each word in the class should begin with a capital letter.    
**Example:**     
Class Voter_master{    
}    
        
# Method Name:    

Like class names, method name should use underscores to separate words. Method names should be all lower case.    
**Example:**     
class voter_master    
{    
	Public function get_data($name,$data)    
{//some code here     
}    
}     
# Variables Name:    

Variables names should be concise and contain only lower case letters and underscores. Loop iterators should be short, preferable to a single character.     
**Example:**    
$first_name    
$last_name    
For($i=0;$max;$i++)     
# Names Control structures:     

The structure keywords such as if, for, while, switch should be followed by a space as should parameter/argument list and values. Braces should be placed on a new line, and break should have the same tab as its case.     
 **Example:** for($i = 0; $i < $max;$i++)     
{     
//loop here     
}     
# Indentation:     

* Use 4 spaces per indentation level.       
* Opening "{" brackets should be on the same line as the function/loop/conditional header, and the corresponding closing "}" brackets should be on their 
  own line and indented to align with the indentation of the line that has the corresponding opening "{".      
* Separate method definition inside the class by one line.      
* Maximum length of the line should be less than 80 characters.     
* Place a blank line between the end of each PHP function and the start of the next function's function comment. There should not be more than one blank 
  line in a row.           
* Place a space between operators, assignments (“=”), and operands.        