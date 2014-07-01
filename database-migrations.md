## The need to manage database migrations

There is an good post about [why database structure needs to be versionned](http://odetocode.com/blogs/scott/archive/2008/01/30/three-rules-for-database-work.aspx).  Briefly the structure of a database goes together with the code that works with it, so, as when you change to a different version or branch of your codebase, you want your database to migrate with you.

There is an extra reason for having database migrations in django: the models.py file is meant to serve as the authoritative schema for your database, but, the django software doesn't actually observe the incremental changes that you make to models.py, and it does not apply them to your actual database structure.  Another software has to be used to handle this, which is "south".

## How south works, basically

South creates migration files, that contain instructions for transforming your database as your models.py file changes.  So, if you make a change to models.py, south will first make a file containing instructions to migrate from the old version of your database to the new structure implied by your models.py file.  It will then apply those changes.

Because it stores the incremental changes to the database as files, and these files can be put under version control,  It is always possible to get back to the version of your database that corresponds to any given commit.

## South manages schema, not data

South only manages the structure of the database.  A related, but different need that arises during development is the need for testing data -- dummy data that actually occupies the database structure and allows you to test the app.

This can easily be handled by keeping a `test_data.sql` dump of the test data, which we keep in `<proj_root>/data/`.  So, whenever you make a change to the a model in `models.py`, you should run the migrate commands:
    # python manage.py schemamigration digidemo --auto 
    # python manage.py migrate digidemo
Then you should add some reasonable test data, and dump that to the test file
    
    # mysqldump -u <username> -p<password> --no-create-info --replace digidemo > test_data.sql

The `--no-create-info` switch prevents the dump from creating tables (that should be done by south), and the `--replace` option makes it so that when the dump is applied to the database, any existing data with the same primary or unique key gets replaced (rather than triggering a duplicate key error).

# Workflow to migrate to a new db schema
In general you should work like this:
1. Check out the new code.  Any alterations to the database schema will be reflected in models.py.
1. If there are changes to models.py, you are going to need to do a migration.  Either
  - run `# python manage.py schemamigration digidemo --auto; python manage.py migrate digidemo` to create your own
migration, OR
  - migrate back to a common migration `#python manage.py migrate digidemo 0004` (assuming migration 0004 is before the split between your code and that of the new branch), then simply run `# python manage.py migrate digidemo` to migrate to the latest version provided by their migration.
  - load any testing data they have added by running `# mysql -u <username> -p<password> digidemo < <proj-root>/data/test_data.sql`

# Merging 
Merging divergent database schemas gets a bit tricky.  A bit more practice will be needed.  For this reason, if you are making edits to the models.py file, you should broadcast your intentions, and merge the new models.py, migrations, and test_data.sql into master sooner rather than later.