# BIT MS-test-dev

BridgeInTech (BIT) MS-test-dev is a testing branch aimed to test multiple schemas and db migrations of BIT project. It is made as an extension of the existing Mentorship System (MS) `develop` branch. The backend architecture used in this branch is similar to the existing Mentorship System backend which is using Python language and Flask-SQLAlchemy framework. Unlike MS, the database type of this test-branch is only using PostgreSQL database.

The difference from BIT to the Mentorship System backend is that BIT MS-test-dev using 2 schemas (MS and BIT) in one database. This architecture design is explained in option 3 of the [Project Proposal Application Flow (p. 14)](https://docs.google.com/document/d/1ZZCOoWdn2yb6N3qrrgK0SRDQPcx2Pp7kz3yDXDRSHUs/edit#heading=h.h1xuf6xi92mt)'s. 

# Setting up

The following instructions are made under the assumption that you have already contributed to or at least familiar with the Mentorship System backend.

Before you start, you need to have the following installed:
- [PostgreSQL database](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
- [pgAdmin4](https://www.pgadmin.org)

If you have these already installed, you are ready to start.

## 1st, Create a new virtual environment 

1. Create a new virtual environment: `virtualenv venv --python=python3`. Note: Do not use the same virtual environment for Mentorship System and BIT MS-test-dev.
2. Activate the virtual environment: `source ./venv/bin/activate`

`source ./venv/bin/activate` may produce errors (no such directory errors) for Windows users who use Git Bash, because on Windows machines, virtual environments do not have the bin folder under venv. Instead, run the command `source ./venv/Scripts/activate`. This command only works on Git Bash on Windows machines. For Windows Command Line Users, run `.\env\Scripts\activate` instead. This command is for users running the program on Windows CMD.

Install all the dependencies in `requirements.txt` file: `pip install -r requirements.txt`

## 2nd, Create database

1. Run postgresql shell command: `psql`. 
2. Create database, name it "local_data": `create DATABASE local_data;`
3. If you are not currently connected as `postgres`, run the following to connect to the database you've just created as the superuser `postgres`.

<img width="590" alt="Screen Shot 2020-05-07 at 7 10 46 pm" src="https://user-images.githubusercontent.com/29667122/81277152-5c3a2f80-9097-11ea-99dd-ef40d3c66820.png">

4. Create the BIT schema: `create schema bitschema;`
5. Confirm to check the new schema has been added. 

You should see 2 schemas, public and bitschema.

<img width="232" alt="Screen Shot 2020-05-07 at 7 21 22 pm" src="https://user-images.githubusercontent.com/29667122/81332602-b0b8cb80-90e6-11ea-9807-e7bba4e26fe4.png">

You can now closed the psql shell by typing `\q` and hit `enter`.

## 3rd, Open **pgAdmin4**

* ### Set local_data permissions
You should see the local_data and when you expand the arrow, you should see the 2 schemas.

<img width="177" alt="Screen Shot 2020-05-07 at 7 40 56 pm" src="https://user-images.githubusercontent.com/29667122/81332474-7c450f80-90e6-11ea-9397-ccb0552f85e9.png">

By default, public schema will be accessible to PUBLIC and postgres users. We need to make sure `bitschema` and `local_data` also have the same permission settings.
To do this, click on `local_data` on the left sidebar, go to `Properties' (top navbar) > `Edit` (top right) and adjust the settings under the `Security` tab to look like the screenshots below. Do the same with `bitschema`.

<img width="620" alt="Screen Shot 2020-05-07 at 7 47 39 pm" src="https://user-images.githubusercontent.com/29667122/81332957-2f156d80-90e7-11ea-9e15-53a607542388.png">


Note: If you happened to create the `local_data` under your username instead of `postgres`, don't worry, don't change anything else, just add `PUBLIC` access on top of the existing one.

### Set local_data_test
To set up test database, do the same steps as creating `local_data` above, but change the name to `local_data_test` instead. Don't forget to also create `bitschema` as well as [2 other required schemas for PostgreSQL tests](https://github.com/sqlalchemy/sqlalchemy/blob/master/README.unittests.rst): **test_schema** and **test_schema_2**. Remember to change the permission settings to include `PUBLIC` in all added schemas.

Now we are ready to create the database using Flask-Migrate.

## 4th, Set up migration script
1. Go to your project folder and look for the `migrations` folder. 
<img width="336" alt="Screen Shot 2020-05-07 at 9 24 07 pm" src="https://user-images.githubusercontent.com/29667122/81289099-2a31c900-90a9-11ea-8b9d-4e23155547c0.png">

2. Copy and paste the folder (and its content) to the desktop.
3. Delete the original folder inside your project directory.
4. Run: `flask db init`. This should create a new `migrations` folder inside your project directory.
5. Replace the files in the newly created folder called `alembic.ini`, `env.py`, and `script.py.mako` with the same files from inside the `migrations` folder you placed on your desktop before.
6. Run: `flask db migrate -m 'initial migration'`. This will create an Alembic migration script under `versions` folder.
7. Open the migration script that newly created as well as the same file that has `......initial_migration.py` from the desktop `migrations` folder.
8. Except on the version informations, make the following changes to the new migration script inside the project folder:
   - copy paste lines 10 and 11 from the old file (on desktop) to the new one.
<img width="685" alt="Screen Shot 2020-05-07 at 9 25 56 pm" src="https://user-images.githubusercontent.com/29667122/81289242-6a914700-90a9-11ea-8360-bfe69d0ba10b.png">

   - change schema name (both on upgrade and downgrade) the auto-generate file will have 'bitschema' on all tables. Change to public on relevant tables (for example, it `tasks-list` should have `public` as schema name) 
<img width="663" alt="Screen Shot 2020-05-07 at 9 28 24 pm" src="https://user-images.githubusercontent.com/29667122/81289628-12a71000-90aa-11ea-882e-e9e74a72fe2b.png">
<img width="650" alt="Screen Shot 2020-05-07 at 9 41 26 pm" src="https://user-images.githubusercontent.com/29667122/81290554-9dd4d580-90ab-11ea-9108-ed540f25aa6e.png">

   - Add **public.** as schema name for `ForeignKeyConstraints` within tables of `public` schema
(for example, in `companies` table, instead of [users.id] you should have [public.users.id]
<img width="752" alt="Screen Shot 2020-05-07 at 9 32 05 pm" src="https://user-images.githubusercontent.com/29667122/81289735-3d916400-90aa-11ea-9343-1c7378120261.png">

   - remove path reference on custom data type (JsonCustomType and ArrayOfEnum)) inside `tasks_list` and `program` tables to the followings
     for `tasks_list` table:
<img width="568" alt="Screen Shot 2020-05-07 at 9 35 46 pm" src="https://user-images.githubusercontent.com/29667122/81290232-0bcccd00-90ab-11ea-9fb5-dc50589e880b.png">

     for `program` table:
<img width="692" alt="Screen Shot 2020-05-07 at 9 37 36 pm" src="https://user-images.githubusercontent.com/29667122/81290357-46366a00-90ab-11ea-98d8-80ae7a01b656.png">

9. Do final check by comparing the old file vs new file of migration scripts.
10. Once done, run: `flask db upgrade`. This will create the tables inside your database.

Note: The steps above are only for creating the local_data, not the local_data_test. The local_data_test will be created and populated by running the test cases (this is still work-in-progress).

Important!!
At the moment the test cases haven been modified completely, so running the tests will likely to result in a failure. However, a successful set up should allow you to run `python run.py` successfully and open the Swagger UI.


Happy hacking 👌


