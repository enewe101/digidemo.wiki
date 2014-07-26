***For the time being, we are no longer using migrations.  This is being kept for the day when we adopt a migration platform again, as a reminder of some of the issues we ran into.***

## The need to manage database migrations

There is an good post about [why database structure needs to be versionned](http://odetocode.com/blogs/scott/archive/2008/01/30/three-rules-for-database-work.aspx).  Briefly the structure of a database goes together with the code that works with it, so, when rolling back to an old commit, or checking out a different branch, you want the database to migrate with the code.

There is an extra reason for having database migrations in django: the `models.py` file is meant to serve as the authoritative schema for your database, but, the django software doesn't actually observe the incremental changes that you make to `models.py`, and it does not apply them to your actual database structure.  Another software has to be used to handle this, which is "south".

## How south works, basically

When changes are made to `models.py`, south will allow you to automatically alter the database structure to match it, and it will record the changes that were needed in the form of migration files.  Those migration files get versionned in git along with other changes to the codebase, so anyone checking out that commit can issue a south command and get the corresponding database structure.

## General Usage: Modifying and committing changes to `models.py` and the database 
If you modify `models.py`, first use the following code to create the migration file (run it from `<proj-root>/src/`):

    # python manage.py schemamigration digidemo --auto

That only makes the database migration instructions.  Next, apply the database migration by running:

    # python manage.py migrate digidemo

If you plan to make more changes before committing, then that will be enough.  Once you are ready to commit your code and database changes, you will need to also record the testing data, the *contents* of the database.  ***Make sure you do this before committing!*** Otherwise, people will get the right database structure, but the testing data won't match.  Run this inside `<proj-root>/data/`

    # mysqldump -u <username> -p<password> --no-create-info --replace digidemo > test_data.sql    

You can now commit as usual.  Anyone going to that commit will get code, database schema, and testing data that are all in sync.  Don't commit code without the corresponding database schema and testing data!

## Special Cases
### Recreate your database from scratch
If you get your database into a messed up state, and you want to recreate it from scratch, first, manually drop, and recreate your database in MySQL (it should normally be called "digidemo" unless you chose a different name).
Then, issue these two commands:

    # python manage.py syncdb
    # python manage.py migrate digidemo

This is also how you set up your database the very first time after cloning the repo.

### Switching branches
Before switching, you will obviously want to commit your current code, database schema, and testing data!  Do this using the instructions under **General Usage** above. 

What needs to be done when switching branches depends on where the new branch is relative to your commit.  You need to get your database back to the state of a commit that is a common ancestor between the new branch and your current branch.  If the new branch is ahead of your current branch, then you are already at a common ancestor, and you can safely checkout the new branch.  Otherwise, issue the following *before* switching branches:

    # python manage.py migrate digidemo 0004

But replace 0004 with the prefix for a migration file representing a database state for the commit which is a common ancestor between yours and the new branch.  Generally, you don't know that this will be (especially when you haven't even checked out the new branch yet) so you can do this (admittedly crude) approach

    # python manage.py migrate digidemo zero

to take you back to the very first database state recorded by south.  Then, checkout the other branch, and migrate forward with `# python manage.py migrate digidemo`.  You'll want to run `<proj-root>/data/load.sh` to restore the testing data for that commit.

## Merging 
Merging divergent database schemas gets a bit tricky.  Here is what I have had success doing:

1. Save your data using the `mysqldump` command in **General Usage**, except name it something else, say `temp.sql` (you don't need to commit it).
1. Merge the other branch in, `# git merge <other-branch>`.
1. If there were git merge conflicts, resolve them as usual.
1. Look in `<proj-root>/src/digidemo/migrations/` and, if there have been changes made to the database by both branches, you'll see that there are multiple migrations having the same migration number (these will be for the latest migrations, or nearly the latest).  Delete the migrations that have the same migration number, as well as any later migrations (even if there aren't duplicates).  You will make new migrations for the merged version of the database next.
1. Now take note of the highest migration number left after the deletion.  Migrate your database backwards to this: `# python manage.py migrate digidemo 0077` (replace 0077 with the actual migration number).
1. Create a new migration for the merged database structure: run the `schemamigration` command followed by the `migration` command, as indicated in **General Usage**, above.  Now attempt to load up your saved testing data, and then apply the data from the merged branch (go to `<proj-root>/data/`):

        # mysql -u <username> -p<password> digidemo < temp.sql
        # ./load.sh

    You may need to handle conflicts while loading the testing data, since the data dumps are intended for a slightly different database structure.  This might imply going into the sql files to add or remove fields that have been added / deleted.  It might be easier to just re-creating the testing data manually, provided you understand the test cases embodied in test data for the branch that you are merging in.
1. Now that you have a merged database structure and testing data to go with, make a proper dump of the sql data to `test_data.sql`, using the `mysqldump` command, and commit the merged state in git.  If all went well you can safely delete your `temp.sql` file.