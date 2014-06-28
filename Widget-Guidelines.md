## What are widgets?
Web pages generally include "widgets" -- little bits of html driven by javascript that provide some kind of interactivity and functionality.  As an example, the up-/downvote arrows and score displayed next to proposals and open letters in digidemo are part of a voting widget.

To encourage modularity and re-usability, you can bundle together the minimal units of html and and javascript that constitute a functional unit into a self-contained, includable widget template.  The following provides some guidelines for doing this in a way that will lead to code that is more modular, reusable, and maintainable.

## Why use the widget guidelines?
The advantages of the widget design pattern go beyond code reuse.  If you've worked on web front end before, you have probably encountered the spagghetti mayhem that can result when various javascript functions, bound to various html element events, access and modify the same page.  Without clear lines of ownership of DOM, it's common to get bugs where one javascript function modifies DOM elements accessed by another function.  Other bad situations can arise, like stashing widget state in the DOM, or writing javascript that assumes some distant html element has some particular child element, or id or class, an assumption that can be pretty fragile if the javascript is not closely bundled with the html that it manipulates.

## The guidelines
1. **Name your widget `_w_<widget_name>.html`.**  The first underscore signals that the template is includable, and the 'w_' signals that, furthermore, it is a widget.  So, if you are creating a widget called MyWidget, you could call the template `_w_my_widget.html`.
1. **Adhere to encapsulation.**
All of the html accessed and manipulated by the widget should be completely contained in `_w_my_widget.html`.  Also, you shouldn't include any html in there that isn't closely connected with the widget's function -- other leave those up to the parent template that includes the widget.  JavaScript outside the widget should not directly access the widget's html.
  - If you want to have other aspects of the page respond to the widget or trigger behavior in it, refrain from breaking encapsulation!  The widget manager provides a way for the page to wire widgets together using "pagehooks".  More on this below. 
1. **Write a javascript class to control your widget.**
Take an object oriented approach to your javascript.  Write a class definition for your widget, and put that in in `lib.js`.  This class should get references to the html elements that it needs to access, which can be passed as jqueries to its constructor.  The class definition should provide all of the widget functionality -- including the storage of state, state transitions, and manipulation of the widget's html.
1. **Put glue javascript in the widget template.** With all of the behavior of the widget modeled in its javascript class, only a minimal amount of JavaScript is needed in the `_w_my_widget.html` template.  This code will create a `new MyWidget()` instance, supplying it references to its html, and pass any other necessary data from the template into the widget constructor.  This code should also register the widget to the page, which is explained next.
1. **Register your widget.** Widgets should be registered by calling `register_widget(widget_id, widget, widget_class).  This makes the widgets globally accessible after the DOM is ready, in a standardized way that doesn't clutter the global namespace.  `widget_id` must be unique on the page, and is useful to distinguish different instances of the same widget. `widget_class` identifies the kind of widget, and can usually just be the name of your widget, e.g. 'my_widget'.  This allows code running elsewhere on the page to iterate over all widgets of a given class. `widget` stores a reference to an instance of your widgets javascript class.  Registering your widget allows it to be wired to other widgets or behaviors on the page using pagehooks.
1. **Use pagehooks.** Your class should provide placeholders for javascript callback functions, in the form of a dictionary of callbacks named `this.pagehooks`.  Typically its useful to define a named pagehook for every state change, and for ajax requests.  In the class, the pagehook functions should be initialized as noops (i.e. `function(){}`).  Elsewhere, a callback can be provided to the pagehook using `widgets[widget_id].widget.pagehooks = custom_callback`.  In the widget class, the pagehook (initially a noop) should be called when the appropriate event or state change occurs, so that if that pagehook gets replaced by a callback, it will be fired.
1. **Indicate functions that are private.** In JavaScript an objects functions are generally public. One way to signal that a widget function should be treated as private is to start it with an underscore, as in `_my_private_func()`. 

## Example
To illustrate this approach, we'll create a super-simple widget.  The widget will have two states ('a' and 'b').  When in state 'a', a div owned by the widget will say 'In State A', and similarly for state 'b'.  Clicking this div will toggle the widget to the other state.  To demonstrate the use of pagehooks, we'll have the page track the widget's state in another div (outside of the widget).

First, we'll write the widget template.  This will just have the <div> that displays the widget's state as well as a bit of javascript glue.  The actual logic for controlling the widget is relegated to its class definition.

### `_w_my_widget.html`

    <div id="my_widget_{{ widget_id }}"></div>

    <script type="text/javascript>
        var my_widget_wrapper = $('#' + my_widget_{{ include_id }});
        var my_widget = new MyWidget(my_widget_wrapper, 'a'); # initialises the js widget and binds its html

        register_widget('my_widget_{{include_id}}', my_widget, 'my_widget')    
    </script>

As you can see, the javascript just makes the new widget instance, and passes it a reference to its <div>.  It then registers the widget.  Notice the use of `{{ widget_id }}` to achieve uniqueness in various id's that the widget uses.  This is used both to make the widget id unique during registration, as well as making it easy to uniquely address the the widget's <div> even if there are lots of such widget's in the page.  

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

As you can see, the widget keeps its reference to its html div, whose content gets updated when the widget executes its state changes.  During state changes, it also fires its pagehooks, which, to start, do nothing.  

One gotcha in binding javascript to html is that when a function bound to some html elements event (like click), it won't get executed in the scope in which it was bound.  Instead, it gets executed in the html element's scope, meaning that a reference to `this` inside such a function will refer to the html element, not to the instance of `MyWidget`.  There is an easy fix, which is to pass the function through jquery's `$.proxy(f, ctx)`, where `f` is the function and `ctx` is a reference to the object you want to be `this`.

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

As you can see, the page contains a div called "widget_slave", which will track the widgets behavior.  So, when the widget updates its own div during a transition into, say, state 'b', its div will say "State B" and the widget slave div will say "The widget is in state B".  This linkage is achieved by assigning a callback to the widget's pagehooks.  Note that this wiring is performed by a function bound to document.ready(), which ensures that it is done only after all the widgets on the page are registered.

Using this approach, we can also bind one widget's behavior to another, without violating encapsulation.  To trigger a widget behavior, one can just access the widget using the global widgets registry, and call the funciton on it.  One problem is that in JavaScript, it is not easy to create private functions, so there is no way to protect a widget against access to its methods that cause side effects and put it into an invalid state.  One way to handle this by convention, is to name private methods beginning with an underscore.