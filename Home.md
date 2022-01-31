# Welcome to the Loans Calculator wiki!

This is a programming task for Hoegh.

This is a Loans Calculator Web Application that is built using Spring MVC with an embedded Apache Tomcat servlet container. The project uses Thymeleaf for server side templating of dynamic content. The project uses Spring Boot for setup and deployment.

For easier environment setup, please refer to the zipped project that you can import into a Spring Tool Suite IDE as a Maven Project. 

https://github.com/bcantre/loanscalculator/blob/main/loanscalc.zip

You can also deploy and run this project through the command-line without STS (requires Maven and Java in the path). The steps are provided below. Please note that this project was built using Java 8.

I have converted the loans calculator logic from the given github resource from JavaScript into Java so I can use it as a Java business handler being invoked by a Spring managed service for reusability and extensibility. However, there are calculation discrepancies in output between the original code and this web app and I have yet to investigate the cause of the discrepancies.

### Environment Setup

1. Download and unzip the file resource from the link above.
2. Open Spring Tool Suite IDE.
3. Go to File > Import > Maven > Existing Maven Projects.
4. Navigate to the folder location from step 1 to select the project to import.

### Deploying and Running the Web App through Spring Tool Suite
* _For quick deployment through the command line (without STS), please refer to the following section:_ https://github.com/bcantre/loanscalculator/wiki#quick-deployment-through-the-command-line


1. In Spring Tool Suite, click on the green play icon and select the runnable Spring Boot app LoanscalcApplication.

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/image1.png]]

2. In case the application failed to start the embedded Tomcat due to port conflict (by default, this project uses port 8085), change the port in the configuration.
3. Open application.properties in src/main/resources and change the port.

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/image2.png|alt=octocat]]

4. Do step 1 again.
5. Tomcat should be able to start on the port that you specified in step 3 if there are no conflicts.

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/image3.png|alt=octocat]]

### Testing the Web App
1. Open a browser and type in the url: 
http://localhost:port/loanscalc
2. The UI should be loaded as shown below.

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/image4.png]]

3. Input the required values needed for loans calculation. The application is capable of validating the inputs if there are any invalid values. (The calculation is based on the logic of the original JavaScript file of the related project provided in the Programming Task documentation.)

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/image5.png]] [[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/image6.png]]

4. Invalid input validation

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/image7.png]] [[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/image8.png]]

### High Level Diagram
This describes the relationships of the different components of the web application.
The LoansWebController is a "servlet" that accepts both GET and POST requests from clients.
* The GET request is to load the UI
* The POST request is used to submit the loans data so that the controller can get the browser inputs which Spring automatically binds to our DTO object.
* Validation is done through the Beans validation annotations.
* The necessary errors are sent back as response attributes to the client.

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/image10.png]]

* The WebController delegates the request to a Singleton service LoansService which creates a LoansProcessor via a Factory.
* The concrete LoansProcessor instance (HouseLoansProcessor) calculates the amortization values.

### Extensibility and Reusability

To accommodate future extensions such as new loan types, an abstract class LoansProcessor provides common behaviors of loans calculations plus provide a template method that concrete processors are bind to use as part of the contract. The template method pattern was used to define the common steps in loans calculation.

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/classdiagram.png]]

In case a RESTController will be created in the future to calculate loans in addition to a WebController, the LoansService can be autowired in that REST controller to delegate the request which does not require any change in the LoansService and other dependent objects such as Processors and DTOs.

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/highleveldiagram.png]]

### JUnit Tests
Unit test classes are available at src/test/java.
To run the unit tests, open the particular Test class and right click > Run As > JUnit Test

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/junit1.png]]

#### Integration Tests
`IntegrationTest.java` performs end to end testing of the web application in both GET and POST requests. The test may take a while to complete because it starts Tomcat to perform the test.

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/junit2.png]]

#### Unit Tests
Classes under package com.hoegh.loanscalc.unit are for unit tests.
* `HouseLoansProcessorTest.java`
* `LoanOptionsDtoTest.java`
* `SimpleLoansProcessorFactoryTest.java`

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/junit3.png]]
[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/junit4.png]]
[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/junit5.png]]

### Quick Deployment through the Command Line
* This requires Maven and Java to be added in the environment variables.
1. Download and extract the zipped source project from the following link:

https://github.com/bcantre/loanscalculator/blob/main/loanscalc.zip

2. Extract the zipped file to your local drive.
3. Open a Windows command line and CD to the location of pom.xml file where you extracted the project.
4. Verify that Maven is installed and configured in the path environment:

`mvn -version`

Should display Maven version as follows:

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/quickdeploy2.png]]

5. Verify that Java is installed and configured in the path environment:

`java -version`

* Should display Java version as follows:

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/quickdeploy3.png]]

6. Run the following Maven command to download all the dependencies
* This will also run all unit tests.

`mvn clean package spring-boot:repackage`

* Ensure that the build is successful.

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/quickdeploy1.png]]

7. Run the following java command to start the web application

`java -jar target/loanscalc-0.0.1-SNAPSHOT.jar`

* Ensure that there is no port conflict. The project uses 8085 as default port. Please update application.properties to change the port.
* Ensure that Tomcat has started properly.

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/quickdeploy4.png]]

8. Open a browser and navigate to http://localhost:port/loanscalc
9. Test the web app.

### Versioning
Semantic versioning can be adapted when naming release versions.
The version can be updated in file pom.xml under the `version` tag

[[https://github.com/bcantre/loanscalculator/blob/main/wiki_images/versioning1.png]]

From the above example, the application version is `0.0.1-SNAPSHOT`, where:
* 0 is the major release version
* 0 is the minor version
* 1 is the revision version

The word after '-' can denote the label that gives description to the current build. It can be
* -SNAPSHOT which refers to a development build
* -RC which refers to a release candidate build before the final release
* -RELEASE which refers to an official production release

When changing the version in pom.xml, please note that the deployment script through command line should refer to the version number. (From step 7 above) For example:

`java -jar target/loanscalc-5.0.1-RELEASE.jar`

### Demo Recording
Please refer to the following link for a video recording of actual user testing.

https://github.com/bcantre/loanscalculator/blob/main/demo/Demo.mp4