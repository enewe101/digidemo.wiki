## What are widgets?
Web pages generally include "widgets" -- little bits of html driven by JavaScript that provide some kind of interactivity and functionality.  As an example, the up-/downvote arrows and score displayed next to proposals and open letters in digidemo are part of a voting widget.

To encourage modularity and re-usability, you can bundle together the minimal units of html and and JavaScript that constitute a functional unit into a self-contained, includable widget template.  The following provides some guidelines for doing this in a way that will lead to code that is more modular, reusable, and maintainable.

## Why use the widget guidelines?
The advantages of the widget design pattern go beyond code reuse.  If you've worked on web front end before, you have probably encountered the spaghetti mayhem that can result when various JavaScript functions, bound to various html element events, access and modify the same page.  Without clear lines of ownership of the DOM, it's common to get bugs where one javascript function modifies DOM elements accessed by another function.  Other badness can arise, like stashing widget state in the DOM, or the fragility of references to HTML elements by id or class, when those references are sprinkled far and wide throughout code.  The widget design pattern treats JavaScript and the HTML with which it interacts as a single object, and bundles them together in a single includable file, while keeping them separate from other widgets.

## The guidelines
1. **Create a dedicated template for your widget, and call it `_w_<widget_name>.html`.**  The first underscore signals that the template is includable, and the 'w_' signals that, furthermore, it is a widget.  So, if you are creating a widget called MyWidget, you could call the template `_w_my_widget.html`.
1. **Adhere to encapsulation.**
All of the html accessed and manipulated by the widget should be completely contained in `_w_my_widget.html`.  Avoid including any HTML in the template that isn't closely connected with the widget's function -- this surrounding structure can be provided by the page, which also adds to reusability.  The HTML in this template should be considered as the widget's private data, not to be accessed by JavaScript code outside the widget.
  - If you want to have other aspects of the page respond to the widget or trigger behavior in it, refrain from breaking encapsulation!  The widget manager provides a way for the page to wire widgets together using "pagehooks".  More on this below. 
1. **Write a javascript class to control your widget.**
Take an object oriented approach to your JavaScript.  Write a class definition for your widget, and put that in in `lib.js`.  Usually the class constructor will accept references to the HTML elements that it needs to access.  All of the widget functionality can be defined inside the widget's class definition -- including the storage of state, state transitions, and manipulation of the widget's HTML.
1. **Put glue javascript in the widget template.** With all of the behavior of the widget modeled in its javascript class, only a minimal amount of JavaScript is needed in the `_w_my_widget.html` template.  This code expresses the bindings between the widget's HTML and JavaScript, and puts this near the HTML itself, rather than burried within the widget's logic.  Generally this "glue code" does the following: 
 - obtains references to the HTML to be bound to the widget's JavaScript
 - constructs a `new MyWidget()` instance, generally passing references to the HTML, and possibly passing references from other template variables.
 - registers the widget to the page using `register_widget(widget_id, widget, widget_class`).  More on registration next
1. **Register your widget.** As mentioned, widgets should be registered by calling `register_widget(widget_id, widget, widget_class)` inside the widget's template.  This makes a page's widgets globally accessible in a standardized way that doesn't clutter the global namespace.  `widget_id` must be unique on the page, and is useful to distinguish different instances of the same widget. `widget_class` identifies the kind of widget, and can usually just be the name of your widget, e.g. 'my_widget'.  This provides easy access to all widgets of a given type. `widget` stores a reference to the actual widget instance.  Registering your widget allows it to be wired to other widgets or behaviors on the page using "pagehooks", which are kind of like DOM events, but for widgets.
1. **Use pagehooks.** Your class should provide placeholders for javascript callback functions, in the form of a dictionary of callbacks named `this.pagehooks`.  Typically its useful to define a named pagehook for every state change, and for ajax requests.  Inside the widget's class definition, the pagehook functions should be initialized as noops (i.e. `function(){}`).  Then, in a script running on the including page, a callback can be provided to the pagehook using `widgets[widget_id].widget.pagehooks = custom_callback`.  In the widget class, the pagehook (initially a noop) should be called whenever the appropriate event or state change occurs.  If that pagehook has been overridden, it will get fired, otherwise the noop gets fired.
1. **Indicate functions that are private.** In JavaScript an objects functions are generally public. One way to signal that a widget function should be treated as private is to start it with an underscore, as in `_my_private_func()`. 
1. **Use `widget_id` to get unique names.** Generally the easiest way to bind some HTML element to JavaScript is to reference it by id, e.g. to get a div whose id is "my_div", you'd use `$('#my_div')`. If this is done to bind a widget's HTML to its JavaScript, the id's need to be unique, even if many copies of the widget are included.  Also, the widget needs to provdide a unique id for itself when registering using `register_widget(...)`.  The need for unique names is handled using the convention of always passing a `widget_id` template variable when including widgets.  So, you would include the 5th copy of your widget in a page using this template tag: `{% include digidemo/_w_my_widget.html with widget_id=5 %}`.  If you're including many copies of your widget using a loop, then use `widget_id=forloop.counter`. By following this convention, widgets can concatenate the widget_id with their name to create unique ids for HTML elements and for widget registration.  

## Example
To illustrate this approach, we'll create a super-simple widget.  The widget will have two states ('a' and 'b').  When in state 'a', a div owned by the widget will say 'In State A', and similarly for state 'b'.  Clicking this div will toggle the widget to the other state.  To demonstrate the use of pagehooks, we'll have the page track the widget's state in another div (outside of the widget).

First, we'll write the widget template.  This will just have the div that displays the widget's state as well as a bit of javascript glue.  The actual logic for controlling the widget is relegated to its class definition.

### `_w_my_widget.html`

    <div id="my_widget_{{ widget_id }}"></div>

    <script type="text/javascript>
        var my_widget_wrapper = $('#' + my_widget_{{ include_id }});
        var my_widget = new MyWidget(my_widget_wrapper, 'a'); # initialises the js widget and binds its html

        register_widget('my_widget_{{include_id}}', my_widget, 'my_widget')    
    </script>

As you can see, the javascript just makes the new widget instance, and passes it a reference to its div.  It then registers the widget.  Notice the use of `{{ widget_id }}` to achieve uniqueness in various id's that the widget uses.  This is used both to make the widget id unique during registration, as well as making it easy to uniquely address the the widget's div even if there are lots of such widget's in the page.  

Now let's see what is in the widget's class definition.  This is put in `lib.js` so we can be sure it's included in all pages that extend the `__base.html` template.

### `lib.js`
    ...

    function MyWidget(wrapper, init_state) {

        # instance variables are assigned using 'this' keyword
        this.wrapper = wrapper;
        this.cur_state = init_state;

        # initialize the pagehooks to be noops
        this.pagehooks = {
            'enter_a': function(){},
            'enter_b': function(){}
        };

        # methods are just functions that are assigned to the 'this' namespace
        this.enter_state_a = function() {
            this.wrapper.text('State A');
            this.cur_state = 'a';
            this.pagehooks.enter_a();
        };

        this.enter_state_b = function() {
            this.wrapper.text('State B');
            this.cur_state = 'b';
            this.pagehooks.enter_b();
        };

        # when binding a function to an event on some html element, pass the call through
        # $.proxy( <func-def>, this), so that references to `this` refer back to your widget object, not the html
        # element.
        this.wrapper.click( $.proxy(
            function() {
                if(this.state == 'a') {
                    this.enter_state_b();
                } else if(this.state == 'b') {
                    this.enter_state_a();
                } else {
                    js_error('MyWidget: unexpected state: ' + this.state);
                }
            },
            this
        ));
    }

    ...

As you can see, the widget keeps its reference to its html div, whose content gets updated when the widget executes its state changes.  During state changes, it also fires its pagehooks, which at first do nothing.  

One gotcha in binding JavaScript to HTML is that when a function bound to some html elements event (like click), it won't get executed in the scope in which it was bound.  Instead, it gets executed in the html element's scope, meaning that a reference to `this` inside such a function will refer to the html element, not to the instance of `MyWidget`.  There is an easy fix, which is to pass the function through jquery's `$.proxy(f, ctx)`, where `f` is the function and `ctx` is a reference to the object you want to be `this`.

Based on our example so far, a page could include the widget with the line `{% include "digidemo/_w_my_widget" with widget_id=0 %}`, and it would be fully functional.  Using `widget_id=0` is a natural choice when only one widget is included.  When many copies of the same widget are included using a loop, you could pass in the forloop counter: `widget_id=forloop.counter`.

We'll next include the widget in a page.  To show off the pagehooks pattern, we'll have a div in the page that tracks the widget state:

### `show_off_my_widget.html`

    <div id="widget_slave"></div>

    {% include "digidemo/_w_my_widget.html" with include_id=0 %}

    <script type="text/javascript">
        $(document).ready( function() {
            widgets['my_widget_0'].widget.pagehooks.enter_a = function() {
                $('#widget_slave').text('The widget is in state A');
            };
            widgets['my_widget_0'].widget.pagehooks.enter_b = function() {
                $('#widget_slave').text('The widget is in state B');
            };
        });
    </script>

As you can see, the page contains a div called "widget_slave", which will track the widgets behavior.  So, when the widget updates its own div during a transition into, say, state 'b', its div will say "State B" and the widget slave div will say "The widget is in state B".  This linkage is achieved by assigning a callback to the widget's pagehooks.  Note that this wiring is performed by a function bound using $(document).ready(), which ensures that it is done only after all the widgets on the page are registered.

Using this approach, we can also bind one widget's behavior to another, without violating encapsulation.