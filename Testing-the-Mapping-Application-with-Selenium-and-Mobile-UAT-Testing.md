### Selenium Testing

For testing the Mapping Application functionality and features we had the choice of two testing technologies Cypress or Selenium to perform our integration and UI testing.

We decided to utilise Selenium for our testing due to two factors, the first factor is the community and resources that are all over the internet regarding Selenium compared to Cypress which provided a rich ecosystem of resources and documentation to assist us when writing out tests to test our Mapping Application, the other factor is the ability to utilise Selenium IDE which is a browser extension application that can be installed on most popular browsers and has the ability to record tests and exports those tests in JavaScript to help assist our testers when writing tests for our application, we used Selenium IDE to assist in some aspects of writing our tests for our application, however there was a preference to manually write the majority of our Selenium tests with Selenium Web Driver, as Selenium Web Driver performs better when handling advanced interactions off our application such as handling our SSL Certification on our application and the ability to write assertion tests to simply verify a statement such as is the user visiting the right URL when running the application if not throw an error into the console if it fails the assertion tests, alongside that Selenium Web Driver is far more customisable over Selenium IDE which allowed our testers to write console commands that outputted to the console verifying to the tester that a specific test has been passed and is finished.

#### Open Application Integration Test 

```
const {Builder} = require("selenium-webdriver");
const chrome = require("selenium-webdriver/chrome");
const assert = require('assert');

async function openApplicationTest(){

    // Setting Google Chrome driver options to ignore the SSL certificates when opening the application
    const options = new chrome.Options()
    options.addArguments('--ignore-certificate-errors');

    // Launch the browser
    let driver = await new Builder().forBrowser("chrome").setChromeOptions(options).build();

    // Navigate to our mapping application
    await driver.get("https://opennms1uksouthcloudazureapp.brazilsouth.cloudapp.azure.com:8080/")

    // Assertion test in place to make sure we visit the right url which is our hosted application
    const actualUrl = await driver.getCurrentUrl();
    const expectedUrl = 'https://opennms1uksouthcloudazureapp.brazilsouth.cloudapp.azure.com:8080/';
    assert.strictEqual(actualUrl, expectedUrl, 'URL does not match expected value');

    // If the test is successfull in opening our applciation return a log success message into the console
    console.log('Test has passed successfully :)');

    // Adding a delay of 10 seconds since it kept on closing too fast to see the automation teesting
    await driver.sleep(10000);

    // Close the browser to complete the test
    await driver.quit();
}

openApplicationTest()
```
Here in this code snippet is an automatic integration test that our tester Danny created. It simply opens the application by launching a chrome browser, it then navigates to our mapping application, the test includes an assertion test that verifies that when Selenium opens the application on the with the chrome browser web driver that it is navigating to our application URL and not a different URL, if it happens to navigate to a different URL that isn't asserted then an error message will be displayed to the console stating that the URL does not match the asserted URL that it was expecting. The test is finalised by displaying a customised success message to the console that the test has passed successfully and closes the browser.

#### UI Test Sign In Test
```
const {Builder, By, Key} = require("selenium-webdriver");
const chrome = require("selenium-webdriver/chrome");
const assert = require('assert');

async function signInTest(){
    // Setting Google Chrome driver options to ignore the SSL certificates when opening the application
    const options = new chrome.Options()
    options.addArguments('--ignore-certificate-errors');

    // Launch the browser
    let driver = await new Builder().forBrowser("chrome").setChromeOptions(options).build();

    // Navigate to our mapping application
    await driver.get("https://opennms1uksouthcloudazureapp.brazilsouth.cloudapp.azure.com:8080/")

    // Adding a delay of 5 seconds so that the application is fully loaded to allow a successfull 
    // interaction between selenium webdriver and the mapping web application
    await driver.sleep(5000);

    // Input Username to sign in to the mapping application
    await driver.findElement(By.id("username")).sendKeys("tim");

    // Input Password to sign in into the mapping application
    await driver.findElement(By.id("password")).sendKeys("tim123");

    // Click the sign in button to sign into the mapping application with the username and password mentioned above.
    await driver.findElement(By.id("login")).click();

    // Assertion test in place to make sure we visit the right url which is our hosted application
    const actualUrl = await driver.getCurrentUrl();
    const expectedUrl = 'https://opennms1uksouthcloudazureapp.brazilsouth.cloudapp.azure.com:8080/';
    assert.strictEqual(actualUrl, expectedUrl, 'URL does not match expected value');

    // Adding a delay of 10 seconds since it kept on closing too fast to see the automation teesting
    await driver.sleep(10000);

    // If the test is successfull in signing in on the mapping application return a log success message into the console.
    console.log("Sign In test has passed successfully");

    // Close the browser to complete the test
    await driver.quit();
    
}

signInTest()
```
Here is a crucial UI test that Danny has created which tests the signing in functionality off our application, in the code snippet above Selenium is used to interact with specific elements on our mapping application to test the signing in functionality. As you can see in the `await driver.findElement` function, Selenium finds and interacts with specific UI elements by an ID and interacts with them to run this test automatically.

#### UI Test Sign Up Test
```
const {Builder, By, Key} = require("selenium-webdriver");
const chrome = require("selenium-webdriver/chrome");
const assert = require('assert');

async function signUpTest(){
    // Setting Google Chrome driver options to ignore the SSL certificates when opening the application
    const options = new chrome.Options()
    options.addArguments('--ignore-certificate-errors');

    // Launch the browser
    let driver = await new Builder().forBrowser("chrome").setChromeOptions(options).build();

    // Navigate to our mapping application
    await driver.get("https://opennms1uksouthcloudazureapp.brazilsouth.cloudapp.azure.com:8080/")

    // Input Username to sign up to the mapping application
    await driver.findElement(By.id("newUsername")).sendKeys("danny");

    // Input password & confirm password to sign up to the mapping application
    await driver.findElement(By.id("newPassword")).sendKeys("password");
    await driver.findElement(By.id("confirmPassword")).sendKeys("password");

    // Click the sign up button to sign up to the mapping application with the above credentials
    await driver.findElement(By.id("signup")).click();

    // // Assertion test in place to make sure we visit the right url which is our hosted application
    const actualUrl = await driver.getCurrentUrl();
    const expectedUrl = 'https://opennms1uksouthcloudazureapp.brazilsouth.cloudapp.azure.com:8080/';
    assert.strictEqual(actualUrl, expectedUrl, 'URL does not match expected value');

    // Adding a delay of 10 seconds since it kept on closing too fast to see the automation teesting
    await driver.sleep(10000);
    
    // If the test is successfull in signing up on the map application return a log success message into the console
    console.log("Sign Up test has passed successfully");

    // Close the browser to complete the test
    await driver.quit();

}

signUpTest()
```
UI Test that was created to test the signing up functionality of our application.

#### UI Test Find Points Of Interest by Region Test

```
const {Builder, By, Key} = require("selenium-webdriver");
const chrome = require("selenium-webdriver/chrome");
const assert = require('assert');

async function findByRegionTest(){
    // Setting Google Chrome driver options to ignore the SSL certificates when opening the application
    const options = new chrome.Options()
    options.addArguments('--ignore-certificate-errors');

    // Launch the browser
    let driver = await new Builder().forBrowser("chrome").setChromeOptions(options).build();

    // Navigate to our mapping application
    await driver.get("https://opennms1uksouthcloudazureapp.brazilsouth.cloudapp.azure.com:8080/")

    // Adding a delay of 5 seconds so that the application is fully loaded to allow a successfull 
    // interaction between selenium webdriver and the mapping web application
    await driver.sleep(5000);

    // Input Username to sign in to the mapping application
    await driver.findElement(By.id("username")).sendKeys("tim");

    // Input Password to sign in into the mapping application
    await driver.findElement(By.id("password")).sendKeys("tim123");

    // Click the sign in button to sign into the mapping application with the username and password mentioned above.
    await driver.findElement(By.id("login")).click();

    // Assertion test in place to make sure we visit the right url which is our hosted application
    const actualUrl = await driver.getCurrentUrl();
    const expectedUrl = 'https://opennms1uksouthcloudazureapp.brazilsouth.cloudapp.azure.com:8080/';
    assert.strictEqual(actualUrl, expectedUrl, 'URL does not match expected value');

    // Inputting text to search a POI by region
    await driver.findElement(By.id("regionIn")).sendKeys("Southampton");

    // Click the search button to search POI's by region with the inputted text above
    await driver.findElement(By.id("btn1")).click();

    // Adding a delay of 10 seconds since it kept on closing too fast to see the automation teesting
    await driver.sleep(10000);

    // If the test is succesfull in presenting POIs that are searched by region, then return a log success message into the console.
    console.log("Finding POIs by region test has passed successfully");

    // Close the browser to complete the test
    await driver.quit();
    
}

findByRegionTest()
```
UI Test that was created to test finding Points of Interest by getting Selenium to automatically input a region in this case the region was "Southampton".

#### UI Test Add a Point Of Interest Test
```
const {Builder, By, Key} = require("selenium-webdriver");
const chrome = require("selenium-webdriver/chrome");
const assert = require('assert');

async function addPOITest(){
    // Setting Google Chrome driver options to ignore the SSL certificates when opening the application
    const options = new chrome.Options()
    options.addArguments('--ignore-certificate-errors');

    // Launch the browser
    let driver = await new Builder().forBrowser("chrome").setChromeOptions(options).build();

    // Navigate to our mapping application
    await driver.get("https://opennms1uksouthcloudazureapp.brazilsouth.cloudapp.azure.com:8080/")

    // Adding a delay of 5 seconds so that the application is fully loaded to allow a successfull 
    // interaction between selenium webdriver and the mapping web application
    await driver.sleep(5000);

    // Input Username to sign in to the mapping application
    await driver.findElement(By.id("username")).sendKeys("tim");

    // Input Password to sign in into the mapping application
    await driver.findElement(By.id("password")).sendKeys("tim123");

    // Click the sign in button to sign into the mapping application with the username and password mentioned above.
    await driver.findElement(By.id("login")).click();

    // Assertion test in place to make sure we visit the right url which is our hosted application
    const actualUrl = await driver.getCurrentUrl();
    const expectedUrl = 'https://opennms1uksouthcloudazureapp.brazilsouth.cloudapp.azure.com:8080/';
    assert.strictEqual(actualUrl, expectedUrl, 'URL does not match expected value');

    // Use this to find the map and click on the map to be able to create a new POI
    await driver.findElement(By.id("map1")).click()

    // Sending POI details to be used to create/add a new POI to the database
    await driver.findElement(By.id("name")).sendKeys("New POI");
    await driver.findElement(By.id("type")).sendKeys("Test POI");
    await driver.findElement(By.id("country")).sendKeys("UK");
    await driver.findElement(By.id("region")).sendKeys("Southampton");
    await driver.findElement(By.id("desc")).sendKeys("New Test POI");
    await driver.findElement(By.id("addPOI")).click();
    
    // Adding a delay of 10 seconds since it kept on closing too fast to see the automation teesting
    await driver.sleep(10000);

    // If the test is succesfull in presenting POIs that are searched by region, then return a log success message into the console.
    console.log("Adding a POI test has passed successfully");

    // Close the browser to complete the test
    await driver.quit();
}

addPOITest()
```
UI Test that was created to test adding a new Point Of Interest by using Selenium to interact with UI elements which in this case was text boxes to fill in text for the Point Of Interest details and buttons to press on the map and to create a new POI.

Both the Find By Region Test and the Add a Point Of Interest Test utilise the Sign In Test as I wanted to test these functionality whilst signed in as a user.

![Tests](https://github.com/GDoesCode/COM619DevOpsGroupWork/assets/91552769/764d83c4-de72-4fb8-9656-f782585660fb)

Here are all the Selenium Tests that our Software Tester Danny wrote to test our Mapping Application.

### Mobile UAT Testing

To test that our features and functionality were working correctly on a Mobile Device we implemented UAT Testing the application on our personal devices, we either documented or informed the team with any issues or errors that have cropped up when testing.

https://github.com/GDoesCode/COM619DevOpsGroupWork/assets/91552769/a2afc62e-5cef-4f53-9ddb-53160c171bd0

Here is a quick demo of some UAT tests that Danny performed on his personal device.

