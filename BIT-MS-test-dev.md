# BIT MS-test-dev

BridgeInTech (BIT) MS-test-dev is a development branch aimed as an extension of the existing Mentorship System (MS) `develop` branch. The backend architecture of this branch is similar to the existing Mentorship System backend which is using Python language and Flask-SQLAlchemy framework. As for database type, this test-branch is only using PostgreSQL database.

The difference from BIT to the Mentorship System backend is that BIT MS-test-dev using 2 schemas (MS and BIT) in one database. This architecture design is explained in option 3 of the [Project Proposal](https://docs.google.com/document/d/1ZZCOoWdn2yb6N3qrrgK0SRDQPcx2Pp7kz3yDXDRSHUs/edit#heading=h.h1xuf6xi92mt)'s Application Flow (p. 14). 

# Setting up

This instructions are made under the assumption that you have already contributed to or at least familiar with Mentorship System backend.

Before you start, you need to have the following installed:
- [PostgreSQL database](https://www.postgresql.org/download/)
- [pgAdmin4](https://www.pgadmin.org)

If this is already installed, you are ready to start.

## First, create a new virtual environment 

1. Create a new virtual environment: `virtualenv venv --python=python3`. Note: Do not use the same virtual environment for Mentorship System and BIT MS-test-dev.
2. Activate the virtual environment: `source ./venv/bin/activate`

`source ./venv/bin/activate` may produce errors (no such directory errors) for Windows users who use Git Bash, because on Windows machines, virtual environments do not have the bin folder under venv. Instead, run the command `source ./venv/Scripts/activate`. This command only works on Git Bash on Windows machines. For Windows Command Line Users, run `.\env\Scripts\activate` instead. This command is for users running the program on Windows CMD.

Install all the dependencies in `requirements.txt` file: `pip install -r requirements.txt`

## Second, create database

1. Run postgresql shell: `psql`. 
2. Create database, name it "local_data": `create DATABASE local_data`
3. If you are not currently connected as `postgres`, run the following to connect to the database you've just created as the user `postgres`.






