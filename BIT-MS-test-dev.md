# BIT MS-test-dev

BridgeInTech (BIT) MS-test-dev is a development branch aimed as an extension of the existing Mentorship System (MS) `develop` branch. The backend architecture of this branch is similar to the existing Mentorship System backend which is using Python language and Flask-SQLAlchemy framework. As for database type, this test-branch is only using PostgreSQL database.

The difference from BIT to the Mentorship System backend is that BIT MS-test-dev using 2 schemas (MS and BIT) in one database. This architecture design is explained in option 3 of the [Project Proposal](https://docs.google.com/document/d/1ZZCOoWdn2yb6N3qrrgK0SRDQPcx2Pp7kz3yDXDRSHUs/edit#heading=h.h1xuf6xi92mt)'s Application Flow (p. 14). 

# Setting up

This instructions are made under the assumption that you have already contributed to or at least familiar with Mentorship System backend.

Before you start, you need to have the following installed:
- [PostgreSQL database](https://www.postgresql.org/download/)
- [pgAdmin4](https://www.pgadmin.org)

If this is already installed, you are ready to start.

## 1st, Create a new virtual environment 

1. Create a new virtual environment: `virtualenv venv --python=python3`. Note: Do not use the same virtual environment for Mentorship System and BIT MS-test-dev.
2. Activate the virtual environment: `source ./venv/bin/activate`

`source ./venv/bin/activate` may produce errors (no such directory errors) for Windows users who use Git Bash, because on Windows machines, virtual environments do not have the bin folder under venv. Instead, run the command `source ./venv/Scripts/activate`. This command only works on Git Bash on Windows machines. For Windows Command Line Users, run `.\env\Scripts\activate` instead. This command is for users running the program on Windows CMD.

Install all the dependencies in `requirements.txt` file: `pip install -r requirements.txt`

## 2nd, Create database

1. Run postgresql shell: `psql`. 
2. Create database, name it "local_data": `create DATABASE local_data`
3. If you are not currently connected as `postgres`, run the following to connect to the database you've just created as the user `postgres`.

<img width="590" alt="Screen Shot 2020-05-07 at 7 10 46 pm" src="https://user-images.githubusercontent.com/29667122/81277152-5c3a2f80-9097-11ea-99dd-ef40d3c66820.png">

4. Create the BIT schema: `create schema bitschema`
5. Confirm to check the new schema has been added. 

You should see 2 schemas, public and bitschema.

<img width="232" alt="Screen Shot 2020-05-07 at 7 21 22 pm" src="https://user-images.githubusercontent.com/29667122/81277632-044ff880-9098-11ea-951e-cc116f1c4851.png">

You can now closed the psql shell by pressing `ctrl+d`.

## 3rd, Open **pgAdmin4**

* ### Set local_data permissions
You should see the local_data and when you expand the arrow, you should see the 2 schemas.

<img width="177" alt="Screen Shot 2020-05-07 at 7 40 56 pm" src="https://user-images.githubusercontent.com/29667122/81279721-da4c0580-909a-11ea-8281-d51d36c22ea6.png">

By default, public schema will be accessible to PUBLIC and postgres users. We need to make sure bitschema and local_data also have the same permission settings.
To do this, go to `Properties' (top navbar) > `Edit` (top right) and adjust the settings under the `Security` tab to look like the screenshots below.

<img width="620" alt="Screen Shot 2020-05-07 at 7 47 39 pm" src="https://user-images.githubusercontent.com/29667122/81280775-52ff9180-909c-11ea-8b66-3f07c2101079.png">

Note: If you happened to create the local_data under your username instead of `postgres`, don't worry, don't change anything else, just add `PUBLIC` access on top of the existing one.

### Set local_data_test
To set up test database, do the same steps as creating `local_data` above, but change the name to `local_data_test` instead. Don't forget to also create `bitschema` as well as [2 other required schemas for PostgreSQL tests](https://github.com/sqlalchemy/sqlalchemy/blob/master/README.unittests.rst): **test_schema** and **test_schema_2**. Remember to add the permission settings to include `PUBLIC` in all added schemas.

Now we are ready to create the database using Flask-Migrate.

## 4th, Set up migration script

--- (tbc)


