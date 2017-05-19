Our framework currently supports testing Chrome, Firefox and InternetExplorer. It uses a highly generic POM, designed for maximal code reuse. In order to take advantage of its features you need to follow a few conventions when adding your tests.

* All test data comes from the _TestData.xlsl_ file in the _TestData_ folder.
    * Each sheet contains the data for a TestFixture and its name must match the name of the **Model** class it will be filling.
    * The first column must be named **Key** and every subsequent column must match the name of a property in the model.    
    * The Key column of each row must have the name of whichever **Test** will be using the row's data.
    * Every column after that may be left blank or contain a string. For booleans the recommended values are _1_ or _0_, and list properties can be represented with a _comma-separated string_.
* The model goes in the _Models_ folder.
* The page classes go in their own subfolder of the _Pages_ folder.
    * Each page should be a partial class broken into three files - a main file with the user interactions methods, a map with all the IWebElements of interest and an Asserter to perform the assertions.
    * The class should inherit from **AbstractPage**, this will give you access to Selenium's Driver, Waiter and ActionsBuilder as well as few basic methods.
    * You need to override the **URL** property to `protected override string URL => base.baseUrl + [PageRoute]`
* Test themselves go in the _TextFixtures_ folder.
    * The test class must be declared as a generic `Tests<TDriver>` and must inherit from `AbstractSeleniumTests<TDriver, TPage, TModel> where TDriver : IWebDriver`, where **TPage** and **TModel** are the page and model classes you created previously.
    * You do not need to decorate the class as a `[TestFixture]`.


If you followed all that the framework should take care of the following things for you:
1. NUnit will see a copy of your Test Fixture and Test methods for each of the supported browsers.
2. Start the correct WebDriver (and an IIS Express server if it's not already running) if and when it is first needed and keep it opened until the end of the testing session.
3. Initialize the **Driver**, **Page** and **Model** properties of the Test Fixture.
4. At the start of each Test, send the browser to the **Page**'s initial **URL** and refill the **Model** with data from the Excel file.
5. At the end of the testing session, close all the browser windows and shut down the IIS Express server (if it was started by the testing framework).


Happy testing!
