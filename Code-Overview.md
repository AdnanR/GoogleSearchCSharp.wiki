1. GoogleSearchCSharp/GoogleTestProject/Infrastructure/Initialisation.cs (as the name suggests) is responsible for browser initialisation. TargetBrowser and BaseURL can be configured from app.config.

2. GoogleSearchCSharp/GoogleTestProject/Infrastructure/TestBase.cs creates a new browser session i.e. provides access to infrastructure as the framework grows and also has start up/clean up methods that are triggered when certain specflow events happen e.g. AfterTestRun

3. GoogleSearchCSharp/GoogleTestProject/Tests/SearchTest.feature file has gherkin steps
![Feature File](https://github.com/AdnanR/GoogleSearchCSharp/blob/master/docs/FeatureFile.PNG)

4. GoogleSearchCSharp/GoogleTestProject/Tests/UnitTest1.cs has the step definitions
![Step Defs](https://github.com/AdnanR/GoogleSearchCSharp/blob/master/docs/StepDefs.PNG)