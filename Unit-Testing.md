# Overview      

This outlines the performance and evaluation of the app view: first with the program details of the program and then proceed to provide the highest view of the program and then wrap up the steps and requirements for the application.      

# Test fixture         
A test fixture is a representation of the steps required to conduct one or more tests, as well as any cleanup procedures. This could entail building temporary or proxy databases, directories, or initiating a server process, for example.     
     
# Test case    

The specific unit of testing is known as a test case. It looks for a particular response to a specific set of inputs. Test Case is a foundation class provided by unit tests that may be used to generate new test cases.          

# Test suite      
Test suit is a collection of test cases, test suits, or both. It is used to combine tests that should be performed together.      

# Test runner     
The sample application uses Maven as build tool. So you can compile, package and test the sample with Maven.     
      
 mvn clean install -Dembedded=true     
      
This executes the complete Maven build lifecycle. The embedded option automatically starts a Jetty web container before the integration-test phase. The voting Spring Boot system under test is automatically deployed and started in this phase. After that, the Citrus test cases are able to interact with the voting application in the integration-test phase.             

During the build, you will see Citrus performing some integration tests. After the tests are finished the embedded Spring Boot infrastructure and the voting application are automatically stopped.      


# Developing tools     
Listed below are the various development tools used during the project.     
 
1. NETBEANS 8.0.1 IDE     
2. DREAMWEAVER CC IDE     
3. XAMPSERVER 2.4E    
4. VISUAL CODING STUDIO     

# Basic example     
The steps executed are defined in a separate class where a Citrus test designer is used to build integration test logic. The test steps call REST API operations as a client and verify the response messages from the server. In addition to that Citrus provides backend service simulation for JMS and Mail SMTP.      

public class VotingIntegrationSteps {     

    private final String votingClient = "votingClient";     
    private final String mailServer = "mailServer";     
    private final String reportingEndpoint = "reportingEndpoint";     

    @CitrusResource     
    private TestDesigner designer;     

    @Given("^New voting \"([^\"]*)\"$")     
    public void newVoting(String title) {      
        designer.variable("id", "citrus:randomUUID()");      
        designer.variable("title", title);     
        designer.variable("options", buildOptionsAsJsonArray("yes:no"));      
        designer.variable("closed", false);     
        designer.variable("report", false);     
    }     

    @Given("^voting options are \"([^\"]*)\"$")     
    public void votingOptions(String options) {     
        designer.variable("options", buildOptionsAsJsonArray(options));     
    }     

    @Given("^reporting is enabled$")     
    public void reportingIsEnabled() {     
        designer.variable("report", true);     
    }     

    @When("^(?:I|client) creates? the voting$")     
    public void createVoting() {     
        designer.http()     
            .client(votingClient)     
            .post("/voting")     
            .contentType("application/json")     
            .payload("{ \"id\": \"${id}\", \"title\": \"${title}\", \"options\": ${options}, \"report\": ${report} }");     

        designer.http().client(votingClient)     
            .response(HttpStatus.OK)     
            .messageType(MessageType.JSON);     
    }     

    @When("^(?:I|client) votes? for \"([^\"]*)\"$")     
    public void voteFor(String option) {     
        designer.http().client(votingClient)     
                .send()     
                .put("voting/${id}/" + option);     

        designer.http().client(votingClient)     
                .receive()     
                .response(HttpStatus.OK);     
    }     

# Running time problems       
When we have running our code we have to face a lot of problems. In fact, we didn’t add all the features that we add included before to our diagram. During the pulling and pushing time VS code to GitHub, we didn’t commit the file. The file didn’t push in a GitHub according. So we google the problem and find the solution. Through the solution we created a new terminal and add a given link that is provided in the solution. Thus we push the file to GitHub.     

# Usages:     
we can write tests using PHPUnit that exercise PHP’s array operations. The example introduces the basic conventions and steps for writing tests with PHPUnit:     

1. The tests for a class **Class** go into a class **ClassTest**.     
2. **ClassTest** inherits (most of the time) from **PHPUnit\Framework\TestCase**.     
3. The tests are public methods that are named **test***.                
Alternatively, you can use the **@test** annotation in a method’s docblock to mark it as a test method.     
4. Inside the test methods, assertion methods such as assertSame() (see Assertions) are used to assert that an actual value matches an expected value.      

# Test class            
 
    <?php declare(strict_types=1);
    use PHPUnit\Framework\TestCase;
 
    final class StackTest extends TestCase
     {
       public function testPushAndPop(): void
       {
         $stack = [];
         $this->assertSame(0, count($stack));
 
         array_push($stack, 'foo');
         $this->assertSame('foo', $stack[count($stack)-1]);
         $this->assertSame(1, count($stack));
 
         $this->assertSame('foo', array_pop($stack));
         $this->assertSame(0, count($stack));
      }
     }
    
    
         
           
      