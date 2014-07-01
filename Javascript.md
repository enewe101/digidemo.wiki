## With great power
Javascript is quite a powerful langage.  But it lacks certain built in protections to prevent you from doing *bad things*.  Here are a couple suggestions for writting good JS that won't lead to terrible bug chasing.

### Always declare variables with `var`
The proper way to declare a variable called my_var and assign it the value 5 is

    var my_var = 5;

If you leave off the `var` part, no complaints will issue forth, however, whit will happen is very bad.  No matter what scope you have written that code in, if you omit `var`, then the variable `my_var` becomes a global.  Doing this repeatedly quickly leads to name collisions.

### Use shallow, object oriented coding
Javascript doesn't (easily) support inheritance, but the advantages of encapsulation are the same in JS as in any other programming language.  Usually inheritance isn't a big desire in JS anyway, and so an approach that uses classes to define behavioral units, while foregoing inheritance tends to be a good happy medium.

Usually, a page will have distinct behavioral elments, called widgets.  These react to user actions, and often have to maintain some internal state, but otherwise are mostly independent from one another.  It makes sense to encapsulate the state, bindings to html they access/modify, and methods of these elements in a single JS class.  From the perspective of a widget class, the HTML that the widget accesses should be thought of like any other instance data -- privately owned.  This can be achieved by passing in a reference (e.g. a jquery) to the class constructor, or by creating the HTML within the constructor or other class method.

### Example class
Writing classes in JS is as simple as writing a plain old function that will serve as a constructor.  To signal that the function is intended to be a class, use CamelCase.  Any variables in the constructor function scope declared with `var`, as well as the arguments, are private instance variables of the class -- they cannot be accessed outside the class.  Variables that are declared using `this.var_name`, are public -- given an instance of the class, say `my_class`, you can access the public variable as `my_class.var_name`, and assignment is allowed.  Here is an example class definition:

    function MyWidget(wrapper) {

        // A private instance variable
        var state = 0;

        // A public instance variable
        this.name = 'Fred';
        
        // A private Method
        var toggle = function() {
            if(state) {
                state = 1;
                wrapper.text("in state 1");
            } else {
                state = 0;
                wrapper.text("in state 0");
        };

        wrapper.click($.proxy(toggle, this));

        // a public method
        this.get_state = function() {
            return state;
        }        
    }

In this case, to get an instance of my class, you would call `var my_widget = new MyWidget(some_div)` assuming that `some_div` is a reference to an HTML element (e.g. `var some_div = $('#special_div');`).  You would then be able to access the classes state by calling `my_widget.get_state()`, whereas `my_widget.state` would be undefined.  Also, a direct call to `my_widget.toggle()` would raise an error, since it is a private method.

### Put procedural code in a function closure
In any object oriented code, there needs to be some procedural code that actually instantiates instances and does stuff with them.  In Java this happens inside a main method.  In javascript, basically everything in the global scope gets run.  However, lines of code being run might be from different files, which could be included in the head, or in the body, or written directly into included template files.  So even if one uses `var` religiously, one is still, generally, declaring global variables, which invites name collisions.

One trick to avoid this is to write all your javascript inside a function, and then only call the function from the global scope:

    function my_func() {
        var hidden_var = 'whadatay?';
        alert(hidden_var);
    }

    my_func()

In this example, `hidden_var` is safely hidden in function scope, so there is no way that it inadvertently overwrites a variable by the same name, used elsewhere (nor is it vulnerable to being overwritten).

Of course, this still puts the variable `my_func`, which stores the actual function, in the global scope.  We can still run this code without any creating any global variables, by using anonymous and immediately executed functions:

    (function(){
        var hidden_var = 'whadatay?';
        alert(hidden_var);
    }());

This may look weird, but it works.  It provides a function definition, and executes that function, without naming it!  No variables in the global scope!

### Conclusion
So, all your code should either be within an anonymous and immediately executed function (if it is procedural) or it should live in a class definition.