This page offers basic guidelines for making contributions to the front-end of the website.

## Extend `__basic.html`
Making a new page involves writing a view (in `views.py`), and creating a template for that page.  To match the overall structure of the site, and include common assets like the site's js libraries and css files, make use of the extendable template `__basic.py`.  Read about [how template inheritance works](https://docs.djangoproject.com/en/1.6/topics/templates/#template-inheritance).

## Use forms to communicate with the server, even for ajax!
Django provides a great set of classes and utilities for creating, rendering, validating, and processing forms.  So, if you're designing a new client-server interaction on your new page, start by writing a new form.  Any client-server interaction can take advantage of this, even when using ajax (in which case you'll want to check out the `ajax_form()` decorator and ajax endpoints).

[[ Guidelines for ajax forms || ajax guidelines ]]. 

## Make widgets re-usable
Modularity and reusability is always the way to go.  If you are including some functional elements in your page that react to user actions using javascript, you can package the html and javascript together as a widget.  The widget design pattern makes it possible to include such dynamic elements in other pages using a single `{% include ... with ... %}` tag.

Even if you don't think you're widget will be used in other pages, using the widget design pattern keeps the widget modular.  Writing object-oriented code that honours encapsulation using javascript is pretty tough, and the widget design pattern will help prevent a jquery spaghetti mess.

[[ Guidelines for making dynamic page elements as widgets || Widget Guidelines ]]
 
