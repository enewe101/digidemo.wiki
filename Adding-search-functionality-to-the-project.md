In order to get the search functionality working for digidemo, we will be making use of Haystack (Primarily the framework used for search in general which can run with any compatible search engine) and whoosh(The actual search engine used) .

In order to get the Haystack and Whoosh working following are the packages which need to be installed. This can be installed easily using 'pip'.

**pip install django-haystack==2.0.0**

**pip install whoosh==2.4**

(The reason for using 2.4 currently is since Whoosh is being developed continously, the last stable release is 2.4. Using the latest package throws an error of "SpellChecker" as of 24 July 2014)

The settings.py has been changed to automatically work with these changes. Haystack is added to the installed packages and configuration is as specified. 

Following are the changes to be made in setting.py 

INSTALLED_APPS = (<br>
.<br>
.<br>
.<br>
.<br>
    'django.contrib.staticfiles',<br>
	'digidemo',<br>
	'south',<br>
       **'haystack'**<br>
)<br>
<br>
Haystack configuration<br>
_Add anywhere in settings file_ <br>
**import os**<br>
HAYSTACK_CONNECTIONS = {<br>
    'default': {<br>
        'ENGINE': 'haystack.backends.whoosh_backend.WhooshEngine',<br>
        'PATH': os.path.join(os.path.dirname(__file__), 'whoosh_index'),<br>
    },<br>
}<br>



The search_indexes.py contains all the model fields which are needed for searching. This document can be altered to control. which fields are actually searched (One primary field with document==True, so that the searcher can index based on objects -- In reality does not really matter which field it is, but it is absolutely mandatory that one field has this). Since we are using another textFile for helping the indexer. We use the use_template == true. 

The template file is located at templates\search\indexes\digidemo\proposal_text.txt . 
The search\indexes\_app-name_ is default as required by the engine. The template file contains the fields which need to be indexed. Excludes the fields in the template file but still included in search_indexes.py, still removes the field from search. The final fields in the template file are the fields which are used for indexing. 

**python manage.py rebuild_index**

**python manage.py update_index**

The rebuild index builds the index for the first time based on the model structure in search_indexes.py. 
The update_index creates the indices according to each change. The update_index has to be run each time the database gets changed, or at suitable time intervals. 

The views and forms for the search are self-explanatory. Haystack uses a built-in data structure called SearchForm for search purposes. Calling the search operation on SearchForm gives back a list of results which can be adapted to user display.