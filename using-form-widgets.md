> **Disambiguation**:  You'll find "widget" getting used at least three ways in this app.  That's unfortunate, but usually it should be easy to figure out what is meant.  
>
> - "widget": a kind of Django-defined object, used to determine how fields render and how data coming from fields is initially processed
> - "widget": a re-usable snippet of template code, usually containing a coupling to javascript
> - "widget": a JavaScript class (yes, you can do OOP in JS) that handles state transitions for custom controls and
behaviors.  (often template widgets and javascript widgets come in pairs.)

#### Intro
This page describes how to use Digidemo template widgets, and JavaScript widgets in order to render forms.  It should be noted that template and JS widgets aren't limited to forms, but their usage in forms will be the focus here.  

We won't discus Django widgets, which also (confusingly) are related to the rendering of forms.  You can [read about those in django's documentation](https://docs.djangoproject.com/en/1.6/ref/forms/widgets/).  Just understand that, here, we are talking about our app-specific notion of template and JS widgets, which is completely different from Django's concept of widgets.

In Digidemo, widgets allow for the reuse of code at the template level.  Any time you have a little bit of html and javascript that is structurally and behaviorally self-contained, you should consider using the widget pattern to include the element in your page.  To give you a concrete idea, here are some elements that are actually implemented as widgets now:
 - the voting arrows and score indicators use a widget found at `~/templates/digidemo/_w_vote_form.html`
 - the tabs near the top of many pages use `~/templates/digidemo/_w_tabs.html`
 - most forms that are submitted by ajax use the template widget in `~/templates/digidemo/_w_ajax_form.html`
 - most forms that are submitted synchronously use a widget in `~/templates/digidemo/_w_simple_form_wrapped.html`

As you can see, all widgets are stored in the same place, and have the prefix `"_w_"` in their filename.  You will also find widgets that have the prefix `"_i_"`.  This is not really a meaningful distinction right now because there has been some confusion about the difference between the general notion of "includes" vs the specific case we are calling "widgets".  But for the most part, a widget is a small, structurally and behaviorally self-contained piece of a web page, whereas "includes" are whole sections of a page which were could have been separated into their own file for a variety of reasons, such as to having a super-long file, or for re-use.

#### When to use a template widget
If you are wondering whether a particular part of a page should be sectioned off as a widget, in most cases, a good general answer is "probably".  Excessive fragmentation of the code should be avoided, but modularity is desirable in templates, just as in code.  Here are some things to ask yourself:
 - is the part structurally self contained.  Does the whole thing live inside one div, or could it in principle?
 - is the part likely to be reused elsewhere?
 - Does the part have no interaction with other elements on the page, or only loosely coupled interactions?

A yes answer to these questions is a strong vote for using the widget pattern.

Now, with regard to forms, the answer to each of these questions almost definitely "yes".  In fact, the templating language is general enough that just a few kinds of widgets are needed for most of the forms in the app.

#### Including a widget in your page
Use the usual approach to including files in your page:

    {% include "digidemo/_w_my_widget.html" with some_var=some_val %}

#### Using a widget to render your form
In the case of using a widget to represent your form, you do this:

    {% include "digidemo/_w_simple_form_wrapped.html" with form=my_form %}

Here `my_form` should be an instance of `Form` or `ModelForm`.  The widget will take care of rendering the fields in the form, and will also render any errors in a stylistically consistent way.  Right now, there are three form widgets to choose from:
 - `_w_simple_form_wrapped.html`
 - `_w_simple_form.html`
 - `_w_ajax_form.html`

#### When to use `simple_form_wrapped`
`simple_form` will render a complete, ready-to-eat form, with all the fields wrapped in a `<form>` element whose target is set to the url specified in `Form` that was passed to the widget (above this is `my_form`), and it will provide a submit button with `id` and `class` attributes consistent with the pattern used for fields.  Note that this works for POSTing synchronously to ordinary endpoints, specified by url (i.e. not ajax)

#### When to use `simple_form`
When you use `simple_form`, you don't get any bun or mustard.  The fields will render, and errors will render with nice styling, but there is no surrounding `<form>`, no use is made of the `endpoint` designated by the `Form`, and there's no submit button.  Use this when you're doing something fancier, like making a super-form from smaller forms.  When you use this, you need to manually surround the form with `<form>` tags, and set the `action` to whatever you want it to be (usually you still derive it from the instance of your `Form`, e.g. by coding `action="{{ my_form.endpoint }}"`).  You will also need to include your own submit button.  Its a good idea to keep the `id` and `class` attributes as they would render in a `simple_form_wrapped`, e.g. `id="FormClassName__field_name"`.

#### When to use `ajax_form`
Use `ajax_form` when you want the form to be posted by ajax.  The `ajax_form` automatically adds the JavasScript necessary to post the form data via asynchronous request to a handler registered in `~/ajax.py`  For this to work, the `Form` needs to have its `endpoint` attribute set equal to the name of the function in `~/ajax.py` that you want to handle the post, and that function needs to be registered as an ajax handler using either the `@ajax_endpoint` or `@ajax_endpoint_login_required` decorators.  

#### Ajax forms are nice
Ajax forms come with some nice features.  First, they automatically hook up some nice error messaging.  All ajax forms automatically listen for a JSON-formatted reply from the server, and recognize the propoerties `error`, `msg`, and `success` (these properties are **required** in the JSON response).  Normally, if the endpoint returns `success: true`, the form widget won't do anything more.  If `success` is `false`, and if the website is in debug mode, then `msg` will be displayed as an alert.  If the app is in debug mode, any exception raised by the endpoint function will be caught and a description of the error will be alerted on the page via this mechanism.  This is really handy for debugging.  When not in debugging mode, `msg` will not, by default, be alerted.  

Ajax forms are also designed to work with the [[page hooks system]].  Ajax forms self-register to the `widgets` global, and have the hooks `success` and `error` defined.  It is also planned to support `before` and `after` hooks (they are defined but not tested). By default, if the app is in debug mode, the `error` hook is set to `alert_ajax_error`, which is what causes error messages to be displayed as alerts.

If the app is in debug mode and the server's reply has an error status code, or if non-well-formed json is returned, then the `error` hook will still get fired with the raw response body text.

If you know about page_hooks already, you will probably have guessed that `ajax_form`s self-register.  right now they support the hooks `success` and `error`, along with two others that are planned: `before`, which would fire with the form contents right before asynchronous posting, and `after` which would fire after all processing regardless of whether `success` was `true` or `false`.

#### what about JavaScript widgets?
We've discussed the idea of template widgets, like `simple_form_wrapped`, but what about the so-called JavaScript widgets mentioned at the beginning?  Much of the JavaScript for this project is collected in a file at `~/src/digidemo/static/digidemo/js/lib.js`.  This file accomplishes a few things.  First, it takes care of integrating Django's CSRF protection system with jquery, which makes sure that ajax posts are CSRF-protected.  Another section provides some functions that support the `ajax_form`s and the page-hooks system.  But most of the other code comprises class definitions for JavaScript classes, which also end up getting called widgets.  It is a little trickier to enforce encapsulation in JS than in other languages, but JS does allow you to make objects with private methods and state.  It is always important to think carefully about what methods and state to expose publicly.

When coding in Digidemo, we strictly adopt two conventions for writing javascript.  You can read about it in full [here], but it's worth repeating. The first convention is to never use globals, and to run all procedural code inside an anonymous and immediately executed function to achieve that.  The second is that procedural code reduced to the barest minimum needed to provide html-javascript coupling and widget-widget coupling via hooks, while just about anything else should get placed in a JavaScript "class" that properly models your desired behavior with cleanly encapsulated state and implementation.  These classes get called widgets.  Often, it is the case that a template widget needs to behave like a little state machine, and so it needs a JS widget to drive its behavior.  In that case, the pattern to follow is to put as much logic into a JS "class", and then, at the bottom of the template widget, include a script that builds the JS widget and couples it to the html.  It is important to keep the code that couples the JS and HTML near the coupled HTML itself, because then if one changes the id's or class attributes in the HTML, one is likely to also spot the need to update the couplings that are based on these attributes in the script immediately below.  Another reason to do that is because the way that the coupling is achieved and the fact that a particular widget is used for a particular aspect of the page is a template concern, so the template widget is the natural place to put that coupling ind the invocation of the JS widget.

The `ajax_form` widget provides a good example of this template-widget-JS-widget design pattern.  Have a look at `~/templates/digidemo/_w_ajax_form.html`, and the functions `register_form` and `FormWidget` in `~/src/digidemo/static/digidemo/js/lib.js`.