Playwright is a test automation tool. It allows us to create a tests that cover how the application should always behave. 
It is mostly used in regression testing i.e we write tests and if they fail then the team will decide if the original application has regressed or whether the test just needs to be updated. 
Playwright mainly runs on 3 default browsers Chrome, Firefox, Webkit (safari) 
There are also options to run the same browsers on mobile viewports.  

Main commands to run 
`npx playwright test` within the air-quality-ui directory will run all tests on all 3 browsers. Also mandatory in order to properly run snapshotted tests
User can then specify any specific test file to run by naming them e.g. `npx playwright test breadcrumb.spec`
User and also add `--debug` to see the test steps visually when trying to fix or see exactly where the test is failing. 
`--ui` to see where the test executing in real time and be able to scroll through the timeline of the test execution.


A basic playwright test ui test will navigate to the specified page and carry out various actions or user flows. 
We can have 10 things that the application must always do. Then instead of doing every single step manually when there are new changes, a test suite can take care of it by either running it on the new feature or actually having it as part of a pipeline to stop potentially application breaking code from being committed into the main branch.

![image](https://github.com/ECMWFCode4Earth/vAirify/assets/142179888/47b626b9-13d5-45b6-a3c1-3317bf3e988b)

Here is the folder structure for playwright ui/e2e tests. 
End to end (e2e) - These tests navigate through the application invoking many different methods and functions. Ideally tests will cover the "Happy path" and the "Unhappy Path": What should happen ideally and what shouldn't happen. An example of a happy path is "As a user I open up the application and I should see a grid of many cities with pollutant information. An unhappy path could be, "If I try to search for a city that doesn't exist then I should be met with a clear error message".

UI - These tests are mainly focusing on how things should look as opposed to what should happen.
For example there is a test that cycles through each of the grid cells and returns an array. By looking at the data you have mocked as a tester you should be able to create another array of how you expect the data to look. Then finally you will have something that will compare the two arrays.

In a typical playwright test we will have the test itself locating the page elements in various ways. e.g. by role, label or text. 
We have still done this but instead we have used a page object model in which we construct all of the various elements we would like to locate and use in various tests. This means that we can just use the methods and constructed locators from that page object. 
Pros
- Reduces repetitive code 
- Cleans up test files to only actually setup assertion data and assertion action
- If an element is changed in some way then all we have to do is update the locators in the page object model ( saves us from having to manually edit many tests) 
- If the functionality somehow changes, all we have to do is change some of the functions within the page object and the tests that use said functionality can mostly stay untouched.

API mocking in utils
By mocking the API response we make sure to use the same data each time. This is useful as it becomes increasingly difficult to write tests for data that is always changing. Mocking makes it easier to write tests as you are always expecting the same data. Making it easy to write assertions against it.



