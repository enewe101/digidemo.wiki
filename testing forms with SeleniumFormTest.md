## Selenium ##
[Selenium](http://www.seleniumhq.org/) is a tool for automating the testing of websites by controlling a browser.  This is good for doing end-to-end tests of functionality involving user interactivity or the rendering of a page.  We use the python bindings ([unoficial docs](http://selenium-python.readthedocs.org/), [official docs](http://selenium.googlecode.com/svn/trunk/docs/api/py/index.html)) to the selenium webdriver api.

## Python unittest ##
[unittest](https://docs.python.org/2/library/unittest.html) is a framework that facilitates writing tests for your code.  

It is possible to use Selenium to do end-to-end tests within unittest TestCases.  Currently, tests are found in `~/src/digidemo/test.py`.  The general approach to writing tests in unittest is to create testing classes which inheret from `unittest.TestCase`.  Any method in a class inhereting from `unittest.TestCase` that begins with "test_" will be automatically detected and run as a test when the command `~/src/manage.py test` is issued.  You can also define functions with the special names `setUp`, `tearDown`, `setUpClass`, and `tearDownClass`, which will be run before and after each test in the class, or before and after all the tests in the class, respectively.

## Django unittest ##
But Django provides extra functionality for testing django apps in the classes `django.test.TestCase` and `django.test.LiveServerTestCase`, and so you'll usually want to import and extend these classes, rather than just unittest.TestCase itself.  These special test classes take care of setting up and tearing down a separate testing database for use in tests.  Within `django.test.TestCase` you can query the database and generally perform any actions that can be performed in the `./manage.py shell` or by the server during normal operation.  It also gives access to some classes that simulate browser requests.

If you want to actually interact with the test server using a browser, then you need to extend the `LiveServerTestCase` instead.  This sets up a fully parallel testing server, which serves at localhost:8081.

## SeleniumFormTest ##
It's common to test forms because most user interaction is mediated by forms.  Some tests with forms are very repetitive.  For example, usually, you will want to test that submitting a form correctly redirects the browser to some kind of "success" page, and leads to certain side effects in the database.  You will also usually want to test that submitting a form incorrectly does not do this.

The SeleniumFormTest predifines some of these boilerplate tests, allowing you to concisely specify only the form data and expected effects.  It also provides some convinience functions that are helpful even when running tests of functionality that is specific to a given form.

*** Warning: this topic is out-of-date from this point on... :( ***
## Making a minimal SeleniumFormTest ##
Let's say you have a AppointmentForm that you want to test.  You begin by subclassing SeleniumFormTest:
```
class AppointmentFormTest(SeleniumFormTest):
    def setUp(self):
        ...
```
Next, define a `setUp` method, and inside that, populate self.FORM_DATA with a suitable set of data that would lead to a valid form submission.  `self.FORM_DATA` needs to have a special structure, which groups data "specs" according to the kind of form field that they need to go in.
```
def setUp(self):
    self.FORM_DATA = {
        'TEXTS' : [('id_of_firstname_input', 'John', 'pass'), ('id_of_lastname_input', 'Doe', 'require')],
        'SELECTIONS' [('id_of_weekday_input', 'Monday')],
        'SUBMIT': 'id_of_submit_button'
    }
```
`TEXTS` and `SELECTIONS` are lists of form data *specs*.  Each spec is a tuple of at lest two items.  The first is the html id of a form element, and the second is the data that should be populated or chosen in that element. Use `TEXTS` for filling text inputs and textareas.  Use `SELECTIONS` for populating drop down menus (`<select>`s).  The second item in select specs should be the visible text associated to the `<option>` you want seleected.

A third optional string can be included in form data specs.  If included, should either be 'require', or 'pass'.  This is used to generate different variations of valid and invalid submissions.  When the test case runs, it will
try submitting the form with all data, and test that the form validated.  It will also try submitting the form by omitting each datum marked 'pass', one at a time, and test that the form still validates.  You can use this to make sure that optional data is really optional.  The test case will also make form submissions which omit the data marked 'require', one at a time, and test that the form does not validate.

When the SeleniumFormTest tries to submit your form, it will look for an element whose html id is given by `self.FORM_DATA['SUBMIT']`, and simulate a user click on it.  If for some reason your form isn't submitted by clicking on an element, you can omit `self.FORM_DATA['SUBMIT']`, and instead override the method `submit_form()`. 

In order for these submission tests to work, you need to specify, you need to define two functions, `check_valid()` and `check_invalid()`.  These functions actually test for valid and invalid form submission.  For example, in `check_valid()` you could test that a new object was added to the database, or changed, and test that the browser was redirected to a "success" page.  In `check_invalid()` you can test that some objects is *not* added to the database, and that the browser was directed to an error page or that some expected error message was shown.

The `SeleniumFormTest` inherits from `SeleniumTestCase`, which in turn inherits from `LiveServerTestCase`.  `SeleniumTestCase` defines a `setUpClass()` method that makes a firefox WebDriver instance which can be referenced from `self.driver`.  This means that all the tests in a `SeleniumTestCase` share the same driver, which saves a lot of time.

If you want to make a test using Selenium but don't need or don't want the facilities in `SeleniumFormTest`, just extend `SeleniumTestCase` directly.

## Convenience methods of SeleniumFormTest ##
- `get_current_url()` -- gets the driver's current url
- `clear_fields(form_data_specs)` -- when provided with form specs in the same format as self.FORM_DATA, it finds 
  and clears the fields (it only makes use of the first element of each spec).  For `<select>` type elements, it
  selects the option whose visible is text is '---------', which is by default what Django puts as the "null"
  `<option>`.  (**TODO: make this configurable**).
- `fill_form(form_data_specs)`: takes data in the form of self.FORM_DATA, and populates the form.  You can use
  this to fill one or more fields
- `submit_form()`: submits the form by simulating a click on the element whose html id is given by
  `self.FORM_DATA['SUBMIT']`.  Override this if your form doesn't submit by clicking something.
- `fill_and_submit(form_data_specs)`: same as `fill_form`, but also submits after
- `fill_form_correctly_and_verify()`: fills the form using all the data found in `self.FORM_DATA`, submits the 
  form and then runs `check_valid()`.
