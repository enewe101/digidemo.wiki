> Before reading this, you should read about [working with forms](https://docs.djangoproject.com/en/1.6/topics/forms/) and [creating forms from models](https://docs.djangoproject.com/en/1.6/topics/forms/modelforms/).

### Introduction

This page is about using forms to manage browser-to-server interactions.  The Digidemo app contains special abstract classes that will help you manage these interactions in a way that is likely to adhere to our emerging project standards.

Of course, you can in theory just code up a plain old form using html.  If you've never done that before, you really should do so as a way to understand some basics of forms.  But for work on the app, there are good reasons ***not*** to do this.  Using our form classes rather than hardcoding forms into the template will make your forms adapt more easily to changes made to models, will allow for things like ajax handling and error handling to hook up automatically, and will provides hooks which allow us to implement new behaviors site-wide.  Basically, it is [DRYer](http://c2.com/cgi/wiki?DontRepeatYourself).

### When to use forms?
> **Question**: *When should one use a form, and when should one use the classes described here to make the form?*  
> **Answer**: *(Almost) any time you want to post user-data to from the browser to the server.*
 
Here are some examples of cases where forms are used in the project:
- user casts a vote
- user posts an answer
- user logs in

### Form lifecycle: the three layers of forms
Forms exist in three aspects of the the application: in the view layer, in the template layer as html, and in the template layer as javascript.  When the server is responding to request for a page containing a form, the app will first invoke the right `Form` object, and then this will get passed to the template to render both in HTML and javascript.  For the most part, all of the options in the form have been decided by the time the form is passed to the template, so usually rendering the form is almost automatic, and just requires you to choose one of the few form-rendering template widgets.

When the user fills out and submits the form, a POST request is made, either as an AJAX-style request or a normal synchronous request.  On the server, this POSTed data gets handled by a view-like function.  Usually, this is the same view that initially sent down the form.  The same `Form` class that was used to make the form can be used to process the data, making data validation and updating of the database almost automatic.

In our app, we should try to move decisions about the contents, rendering, and behavior "upstream" in the life cycle.  Only rarely is it necessary to write any html or javascript to render a new form.  In fact, ideally we decide everything about the form before the view is run (and before runtime), by specifying these details in a class that inherets form either `django.forms.Form` or `django.forms.ModelForm` inside the `~/forms.py` file.

### Using `Form` and `ModelForm`
`Form` and `ModelForm` are classes provided by Django that make handling forms convenient.  You must *always* use some subclass of these when rendering a form in a view.  For example, in our app, the view `AskQuestionView` creates a form using `QuestionForm` which extends `ModelForm`.  

To understand the difference between `ModelForm` and `Form`, you really need to read the links at the top of this page.  The django docs are excellent, it would be hard to do better.  Typically, if the information you are gathering from a user corresponds to fields on some model, you will want to use a `ModelForm` rather than a `Form`.

### Using `AugmentedFormMixin`
Hopefully, having read Django's docs about `Form` and `ModelForm` has convinced you that they are useful.  In this project, we go one step further.  (Nearly) all forms in Digidemo should also inherit from a mixin called `AugmentedFormMixin`.  Look at the top of the class definition of `QuestionForm` for an example:

    class QuestionForm(AugmentedFormMixin, ModelForm):
        ...

Notice that, in the list of parent classes, `AugmentedFormMixin` comes ***before*** the base formclass (which is `ModelForm` here, but can be `Form`).  This matters.

**Automatic error handling**.  When you mixin `AugmentedFormMixin`, your form will be set up to automatically generate nice, smartly styled error messages if the user tries to submit an invalid form.  To work, you will need to render your form using either the `_w_simple_form.html`, `_w_simple_form_wrapped.html` or `_w_ajax_form.html`.  We'll talk about what those template widgets do in a moment.

**Automatic wiring**.  When you mixin `AugmentedFormMixin`, your form gets a new attribute called `endpoint` which it uses to figure out what url the form should get posted to when the user submits.  This is very useful, because it means that you can code your form, as well as a handler (a view-like function) for posts coming from it, and then link the two by setting `endpoint = 'name_of_my_handler'`.  That means that anywhere that this form gets used, it will automatically be wired to post to the handler that you specified.  Sometimes there is no obvious endpoint, and the endpoint can instead be specified at runtime, using a keyword argument to the form constructor.  In the case of `QuestionForm`, we have not specified an endpoint in its class definition in `~/forms.py`, so we *must* specify it at runtime:

    my_form = QuestionForm(endpoint='/url/for/my/handler/')

If an endpoint was specified at runtime (as is done for `LetterForm`, for example), then providing an endpoint to the constructor will override it.

There are two kinds of valid endpoints, ajax-type endpoints which are specially-registered functions inside `~/ajax.py`, and ordinary view-type endpoints for normal http POSTs.  To post to a normal view-type endpoint, simply provide the url that maps to the view that you want.  Don't hardcode this ***under any circumstances*** because you never have to do that!  Use the `reverse()` function or, better, use a `get_url()` from a model, if one is defined for the url you want.  The url must be matched in `~/urls.py`, which is the place where we define mappings between urls and views.

The second kind of endpoint, ajax endpoints, consists of a function in `ajax.py` which has been decorated with either `@ajax_endpoint` or `@ajax_endpoint_login_required()`.  These decorators take care of registering the function as an ajax endpoint so that you can simply put the name of the function as the forms endpoint.  So, if you write an a function called `my_ajax_handler(request)` put it in ajax.py, decorate it with `@ajax_endpoint`, then you can direct posts from your form by setting its `endpoint = 'my_ajax_handler'`, and rendering it with the `_w_ajax_form.html` widget template.

**Smarter HTML id's and class's**.  By default, django sets the `id` attribute of form inputs when you render a `Form` using a template.  Unfortunately, by default, it generates this id from the name of the field.  So, if your form has some field called `'title'` which is a `CharField` that's rendered using a `TextInput`, you'll get an input like this:

    <input type="text" name="title" id="title_id" />

Trouble is, if you have another form on the page which also has a field called `'title'` (which is somewhat likely), then you have two HTML tags with the same id, *which is not valid*.  Django provides some ways to work around this, although I find those ways tedious, so the `AugmentedFormMixin` provides an easier approach.

First, a form class, say `MyPurchaseForm` that inherits from `AugmentedFormMixin` will automatically render with form ids based on both the name of the form class and the name of the field.  So, if `MyPurchaseForm` has a field called `'title'`, then you'll get something like this:

    <input type="text" name="title" id="MyPurchaseForm__title" />

This already makes id-collisions less likely, and is often good enough.  But what if you have many `MyPurchaseForm` instances on the same page?  What you do in that case depends on how those forms are supposed to be used.  If a user submits all of the forms at once (i.e. they are actually grouped under one `<form>`) then Django provides a method based on [prefixes](https://docs.djangoproject.com/en/dev/ref/forms/api/#django.forms.Form.prefix).  In my experience, it's more likely that a user is only supposed to submit *one* of the provided forms, and in that case, `AugmentedFormMixin` provides a simple solution.

If a user should submit only one of those forms, then `AgumentedFormMixin` allows you to specify an "id_prefix" as a keyword argument to the form's constructor.  So, the title field that will render for   `MyPurchaseForm(id_prefix='main')` will look like this:

    <input type="text" name="title" id="MyPurchaseForm_main_title" />

This will have no effect whatsoever on how the data is subsequently processed.  How does this differ from the prefix approach provided by Django?  If you instead do `MyPurchaseForm(prefix='main')`, the title field would render like this:

    <input type="text" name="main-title" id="id_main-title" />

Notice that this alters both the `name` and `id` attributes.  That is what makes it possible for the server to tell what information was entered into which form when multiple forms are globbed together and submitted as one.  Django also has a concept `formsets` to help with this situation.  Both the prefix and formset approaches are probably helpful if you actually need to build a super-form out of many little forms.

You can override exactly how the `class` and `id` get set for forms that mixin `AugmentedFormMixin` using keyword arguments, just have a look at the source for the `AugmentedFormMixin` definition near the top of `~/forms.py`

#### About `@bound_form`
A previous approach to adding the functionality of `AugmentedFormMixin` was to use the decorator `@bound_form`  This is in the process of being phased out --- you might still see it around, but don't use it when defining new forms.

#### Form Widgets
To round out your understanding of form handling in Digidemo, we'll need to talk about some peculiarities of how forms are rendered [[ using form widgets ]], which will be posted as a separate page.  