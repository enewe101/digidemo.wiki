## Selenium ##
[Selenium](http://www.seleniumhq.org/) is a tool for automating the testing of websites by controlling a browser.  This is good for doing end-to-end tests of functionality involving user interactivity or the rendering of a page.  We use the python bindings ([unoficial docs](http://selenium-python.readthedocs.org/), [official docs](http://selenium.googlecode.com/svn/trunk/docs/api/py/index.html)) to the selenium webdriver api.  You installed selenium during the installation process for digidemo.

## Making a new test ##
All of our tests are located in `~/src/digidemo/test.py`, where `~` means the path to the folder that was created by git when you cloned the project.  Open up `test.py` and have a look.  The first thing you should notice is that this is a file filled with classes.  That's because tests are defined by classes (test cases).

Some of the classes inside `test.py` are not actual tests, but are base classes that you extend in order to make test cases.  You'll notice that many tests extend the class `SeleniumTestCase`.  By doing that, these tests are able to simulate user behavior in a browser.  Most of the time, you'll want to simulate user behavior in your test, so you'll want to make your test case extend the `SeleniumTestCase` too.  Here is a simple test case:

    class MyNewTest(SeleniumTestCase):

        def test_basic_arithmatic(self):
            a = 1
            b = 2
            self.assertEqual(a+b, 3)

Within the test class, there's a method.  Notice that the name of the method starts with `test_`.  That means that when the test runner is started, it will see that method and run it.  This test will of course pass.  The assertion statement `self.assertEqual(a+b, 3)` is a way to ensure that a condition is met; if it weren't met, the test would fail, and a description of where the failure occurred would be given after all other tests had been run.  To run all tests in `test.py` you go to `~/src` and do `python test.py`.  If you just wanted to run the tests in your new class, you could do `python test.py digidemo.test:MyNewTest` (notice the use of a colon instead of a dot between `test` and `MyNewTest`).  If you did that, you'd see something like this:

    you$ python manage.py test digidemo.test.MyNewTest.test_my_form
    Creating test database for alias 'default'...

    Installed 215 object(s) from 1 fixture(s)
    .
    ----------------------------------------------------------------------
    Ran 1 test in 4.542s

    OK
    Destroying test database for alias 'default'...
    you$

Obviously the test is not doing anything very interesting.  To interact with the app, we'll need to be able to control a browser, and simulate user behavior, which is possible using Selenium.

## Navigating with Selenium ##
Every test case that inherits from `SeleniumTestCase` has an instance of the Selenium Firefox webdriver, which can be accessed within a test function as `self.driver`.  To open a browser and navigate to a particular page, you do the following:

    my_url = self.live_server_url + reverse('name_of_view')
    self.driver.get(my_url)

Let's dissect that.  First, the attribute `self.live_server_url` provides the correct domain for the *test* server (`http://localhost:8081` -- note that that is different from the development server).  Then, this is added to whatever is returned by `reverse('name_of_view')`.  The `reverse` function is a way to get the url for a particular view, based on the *name* of that view as specified in `urls.py`.  You can read more about `reverse` in [the docs](https://docs.djangoproject.com/en/1.7/ref/urlresolvers/).  If the url entry [has a keyword argument](https://docs.djangoproject.com/en/1.7/topics/http/urls/#named-groups), then you'll need to pass that to reverse too.  Since this is so common, you can use this shortcut:

    self.go(reverse('name_of_vew'))

You can then get elements on the page and inspect them programatically.  For example, suppose that there was a `div` in the html of the page which had the id `some_div_i_want`.  You can get ahold of that div by doing

    some_div = self.driver.find_element_by_id('some_div_i_want')

Again, since this is so common, there's a shortcut:

    some_div = self.find('some_div_i_want')

Once you have assigned that element to a variable, you can inspect its text, or simulate the user clicking it:

    print some_div.text
    some_div.click()

Of course, to get an element this way, you need to know its html id.  Usually the easiest way to find that is to open the app in your browser, navigate to the page in question, and right click the element, and choose `Inspect Element`.  You can do that in FireFox anyway, and something similar in Chrome.  You'll then be able to see the html for that particular element, from which you can read the element's id.  Of course, not all elements have an id, so in some cases you'll need to use another method to get the element, or else put an id on the element by editing the template for that page. There's tons of ways of getting elements, inspecting their attributes, and simulating user behaviors.  Check out the [various methods available on WebElement](http://selenium-python.readthedocs.org/api.html#module-selenium.webdriver.remote.webelement).  Everything listed there are things that can be called on a web element, just like `click()` in `some_div.click()`.

## Filling out forms ##
Very frequently you'll need to simulate a user filling out a form.  You can get each form element, and type stuff into it by doing `self.find('id_of_form_element').send_keys('stuff to put in form')`.  But since that's so common, there's two shortcuts.  First, you can do the above by the somewhat shorter `self.put('id_of_form_element', 'stuff to put in form')`.  Usually, there's several text inputs you need to fill out in a form, so you can use this shortcut:

    self.puts({
        'id_for_first_input': 'text to put in first element',
        'id_for_second_input': 'text to put in second element',
        'id_for_third_element': 'text to put in third element'
    })

And then, you can use the shortcut to click the submit button, using its id: `self.click('id_of_submit_button')`.

## Loging in ##
Many tests require a user to be logged in.  Since that is such a common need, there's a shortcut for that too:

    self.login('username', 'password')

Of course, the user has to actually exist in the database.  Currently, the test fixture contains only three users:  `regularuser`, `superuser`, and `notvalidateduser`.  Their passwords are the same as their names.  But, you don't need to know that, because to login as any of these, you can just use the shortcut `self.login_regularuser()` (and similarly for the other users).  The regularuser is, well, a *regular user*.  superuser has two special statuses: it has `is_staff==True` and `is_superuser==True`, which for most tests, doesn't actually matter.  The notvalidateduser is a user that has registered but has not validated its email.  It exists in order to test the email validation system.

## Testing conditions ##
So far, we know how to navigate to a page, get and inspect elements, and fill out forms.  Although this does some neat stuff, it doesn't actually *test* anything.

Tests use functions that start with 'assert'.  The simplest is `self.assertTrue(condition)`.  Here, if `condition` is `True`, then execution will continue.  If `condition` is `False`, then the test will be abandonned at this moment, and, after running all of the tests, it will be reported as an error.  There's lots of different assertions.  Some common ones are `self.assertFalse(condition)`, `self.assertEqual(thing_a, thing_b)`, which work as you'd expect.  In some cases you'll find you need something a bit more special.  Have a quick read through the [available assertions](https://docs.python.org/2/library/unittest.html#assert-methods) to see what's there.  You should know that there's a special way to assert that two lists-like objects contain the same elements (with or without regard to their order).  Another important one to know about is that you can assert that a certain error is raised.

## Providing data to your test ##
When you run tests, certain data is loaded into the test database and is available in the app, from what is called a fixture.  A fixture is basically a snapshot of data.  Our test fixture includes some users, some issues, some questions, etc.  Every time a new test method is run, the database reverts to the state specified by the fixture, so you can be sure that any changes you make to data (like creating a new user or a new letter) will have no effect on other tests.  Of course, the changes do persist within a given test method.

At some point, you may find that you need to add data to the fixture to support certain tests.  Generally, the easiest way to do that is to modify the database that's behind the app on the development server, adding whatever you need to it, and then dumping that data into a fixture.  If you've added some objects to the database, you can create a new fixture by going to `~/src` and running `./write_fixture.py`.  Next time you run the tests, the objects you created will be there.

Just make sure that before you start adding objects you do it with the database matching the existing fixture, so that you don't include any junky data that may have been created when you were interacting with the app on the development server to manually fiddle and test.  You can quickly bring the database back a state matching the fixture by going to `~/src` and running `./reset_db.sh`.

The easiest way to add objects to the database is to interact with the app while it's running on the development server.  For example, you could create a new user by registering.  You can also add objects to the database in the interactive shell, which is useful if you need to get in and change attributes that a user normally doesn't have access to.  To access the shell, go to `~/src` and do `python manage.py shell`.  It will start what looks like a normal python interpreter, but if you `from digidemo.models import *`, you'll be able to manipulate models.  Some examples of that are found in the intro tutorial [here](https://docs.djangoproject.com/en/1.7/intro/tutorial01/#playing-with-the-api).
