For testing the Mapping Application functionality and features we had the choice of two testing technologies Cypress or Selenium to perform our integration and unit testing.

We decided to utilise Selenium for our testing due to two factors, the first factor is the community and resources that are all over the internet regarding Selenium compared to Cypress which provided a rich ecosystem of resources and documentation to assist us when writing out tests to test our Mapping Application, the other factor is the ability to utilise Selenium IDE which is a browser extension application that can be installed on most popular browsers and has the ability to record tests and exports those tests in JavaScript to help assist our testers when writing tests for our application, we used Selenium IDE to assist in some aspects of writing our tests for our application, however there was a preference to manually write the majority of our Selenium tests with Selenium Web Driver, as Selenium Web Driver performs better when handling advanced interactions off our application such as handling our SSL Certification on our application and the ability to write assertion tests to simply verify a statement such as is the user visiting the right URL when running the application if not throw an error into the console if it fails the assertion tests, alongside that Selenium Web Driver is far more customisable over Selenium IDE which allowed our testers to write console commands that outputted to the console verifying to the tester that a specific test has been passed and is finished.







