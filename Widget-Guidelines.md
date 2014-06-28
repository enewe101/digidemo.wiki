 use javascript In addition to content, web pages generally include widgets, which provide some kind of interactivity and functionality.  One example of a widget might is the upvote/downvote thing lets the user vote on proposals and open-letters, and also displays the current score.  Another might be a tabbed section that shows different content based on which tab is clicked.  In general a widget
- is a small re-usable bit of a rendered website
- usually has some javascript to manage it's state and behavior
- might also have some associated css

In general, we want widgets to be re-usable and modular.  To achieve this, widgets can be written as includable templates.  To make it easier to distinguish widget templates from extendable templates, or page templates, you can prefix the name with "_w_", e.g.: `_w_<name-of-widget>.html`.

We should write widgets in such a way that they can be included in a page with a simple `{% include ... with ... %}` tag.  So, widgets should not make assumptions about the structure of the page that includes them -- any html structure that the widget interacts with should be contained in the `_w_some_widget.html` file itself.

To encourage readable and maintainable code, we should adopt object oriented coding practices for our widgets.  That is, the state and behavior of a widget should be managed by a javascript object.  To achieve this, you can create your widget class definition in `lib.js`, using the following convention:

    function MyWidget(wrapper, init_state) {

        # instance variables are assigned using 'this' keyword
        this.wrapper = wrapper;
        this.cur_state = init_state;

        # methds are just functions that are assigned to the 'this' namespace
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

Then, inside the template, a small bit of javascript can be used to create a new javascript widget, and bind some html elements in the template to the javascript representation:

    <div id="my_widget_{{ include_id }}"></div>

    <script type="text/javascript>
        var my_widget_wrapper = $('#' + my_widget_{{ include_id }});
        var my_widget = new MyWidget(my_widget_wrapper, 'a'); # initialises the js widget and binds its html

        register_widget('my_widget_{{include_id}}', my_widget, 'my_widget')    
    </script>

Now, because the widget has been registered to the global widgets object, it is possible to reference it elsewhere in the parent template.  So, for example, if we wanted the page to have some additional behavior in response to some `my_widget` state-change, we could set that up as follows:

    <div id="widget_slave"></div>

    {% include "digidemo/_w_my_widget.html" with include_id=0 %}

    <script type="text/javascript">
        $(document).ready( function() {
            widgets['my_widget_0'].widget.pagehooks.enter_a = function() {
                $('#widget_slave').text('widget is in state a');
            };
            widgets['my_widget_0'].widget.pagehooks.enter_b = function() {
                $('#widget_slave').text('widget is in state b');
            };
        });
    </script>

So, the widget can be included in the page, and arbitrary page behavior can be linked to widget behaviors by setting the widget's `pagehook`s.  Note that we bind the widget behavior to the page behavior using the `$(document).ready()` --- this ensures that all of the widgets on the page have been registered before we try to bind behaviors to them at the page-level. Using this approach, we can also bind one widget's behavior to another, without violating encapsulation.  Of course, one can only bind functions to widget-events using the `pagehook`s that the widget offers.  Thus, to really make a widget reusable, the author has to exercise good foresight in providing useful `pagehook`s.  An advantage, though, is `pagehook`s themselves don't have side effects inside the widget, adding new `pagehook`s to a widget later shouldn't disrupt their functionning in other pages.