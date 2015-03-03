## Selenium ##
[Selenium](http://www.seleniumhq.org/) is a tool for automating the testing of websites by controlling a browser.  This is good for doing end-to-end tests of functionality involving user interactivity or the rendering of a page.  We use the python bindings ([unoficial docs](http://selenium-python.readthedocs.org/), [official docs](http://selenium.googlecode.com/svn/trunk/docs/api/py/index.html)) to the selenium webdriver api.  You installed selenium during the installation process for digidemo.

## Making a new test ##
All of our tests are located in `~/src/digidemo/test.py`, where `~` means the path to the folder that was created by git when you cloned the project.  Open up `test.py` and have a look.  The first thing you should notice is that this is a file filled with classes.  That's because tests are defined by classes (test cases).

Some of the classes inside `test.py` are not actual tests, but are base classes that you extend in order to make test cases.  You'll notice that many tests extend the class `SeleniumTestCase`.  By doing that, these tests are able to simulate user behavior in a browser.  Most of the time, you'll want to simulate user behavior in your test, so you'll want to make your test case extend the `SeleniumTestCase` too.  Let's assume that you're making a new test to make sure that a form is working properly.  Here's how you would start:

    class MyNewTest(SeleniumTestCase):

        def test_my_form(self):
            pass

Within the test class, there's a method.  Notice that the name of the method starts with `test_`.  That's necessary for the test runner to interpret the method as a test.  Methods that don't start with `test_` will be ignored by the test runner.  Currently, this test would do nothing, so it would pass.  You can run the test by going to `~/src` and running `python manage.py test digidemo.test.MyNewTest.test_my_form`.  You would see something like this:

    you$ python manage.py test digidemo.test.MyNewTest.test_my_form
    Creating test database for alias 'default'...

    Installed 215 object(s) from 1 fixture(s)
    .
    ----------------------------------------------------------------------
    Ran 1 test in 4.542s

    OK
    Destroying test database for alias 'default'...
    you$

Obviously the test is not doing anything.  Let's actually do something.

# Navigating with Selenium #
Every test case that inherits from `SeleniumTestCase` has an instance of the Selenium Firefox webdriver, which can be accessed within a test function as `self.driver`.  To open a browser and navigate to a particular page, you do the following:

    my_url = self.live_server_url + reverse('name_of_view')
    self.driver.get(my_url)

Let's dissect that.  First, the attribute `self.live_server_url` provides the correct domain for the *test* server (`http://localhost:8081` -- note that that is different from the development server).  Then, this is added to whatever is returned by `reverse('name_of_view')`.  The `reverse` function is a way to get the url for a particular view, based on the *name* of that view as specified in `urls.py`.  You can read more about that in [the docs](https://docs.djangoproject.com/en/1.7/ref/urlresolvers/).  If the url entry [has a keyword argument](https://docs.djangoproject.com/en/1.7/topics/http/urls/#named-groups), then you'll need to pass that to reverse too.  Since this is so common, you can use this shortcut:

   self.go(reverse('name_of_vew'))

Once the browser navigates to the desired page.  You can get elements on the page and inspect them programatically.  For example, suppose that there was a `div` in the html of the page which had the id `some_div_i_want`.  You can get ahold of that div by doing

    some_div = self.driver.find_element_by_id('some_div_i_want')

Again, since this is so common, there's a shortcut:

    some_div = self.find('some_div_i_want')

You could then inspect its text, or simulate the user clicking it:

    some_div.click()
    print some_div.text

There's tons of ways of getting elements, inspecting their attributes, and simulating user behaviors.  Check out the 