# The Basics of Newton

Cleverly the package inside of newton is actually called `genius` (it's because I am one)

To retrieve objects we will want to work with we will need to import the `genius` library

```python
# full import
import genius
# or 
from genius import GeniusManager
# All importable items
from genius import GeniusManager, BasicAuth, ProjectConfig, TokenConfig, FeedPayload
```

## BasicAuth, ProjectConfig, and TokenConfig
These are the basic classes that allow for creation, and utilization of projects with newton.

### BasicAuth:
BasicAuth contains two fields that will need to be used when making **new** projects. 
1. username
2. password

These can come from a file, loaded in via `dotenv` or just passed as a raw string.
> Valid usernames and passwords will be given during the hackathon to utilize the genius backend. Random or custom strings will not work here.

**Example**
```python
from genius import BasicAuth
from dotenv import load_dotenv
import os

# Raw Strings
basic_auth = BasicAuth(username="myusername", password="password")

# Loaded JSON
basic_auth = BasicAuth.load_from_file("file_with_my_creds.json") # Json file should have following format { "username": <username>, "password": <password> } 

# Using `dotenv` package
load_dotenv() # assume we have a .env file in our directory, and also have the `python-dotenv` library installed in our venv
username = os.environ.get("USERNAME") # assuming our .env file has a correct username in the var USERNAME
password = os.environ.get("PASSWORD") # assumging our .env file has a correct password in the var PASSWORD

basic_auth = BasicAuth(username=username, password=password)
```

### ProjectConfig:
The ProjectConfig class provides metadata and important project information for the genius system. The main fields for this class are:
1. project_name
2. project_summary
3. hacker_email

Much like the BasicConfig class these can be loaded from a file, or strings.

**Example**
```python
from genius import ProjectConfig

# Raw strings
project_config = ProjectConfig(
    project_name="MyCoolProjectv0",
    project_summary="My super cool project focuses on recommending awesome items for users",
    hacker_email="mycoolemail@cool.com"
)

# From a file
project_config = ProjectConfig.load_from_file("my_project_config.json") # must have format { "project_name": <name>, "project_summary": <summary>, "hacker_email": <email> }
```

> The email is used to let you know when your model is ready, and can also be used to send you a new access token if you lose yours.

### TokenConfig
The TokenConfig allows you to utilize existing projects with the GeniusManager class. Whereas the previous BasicAuth and ProjectConfig are required to make new projects. If you have an access token you will **NOT** need to use BasicAuth and ProjectConfig. 

The TokenConfig class has two required fields:
1. project_name
2. token

Like both previous classes these can be passed as strings, or loaded in from a file.
> If you create a new project with the GeniusManager a `token.json` will be placed in your `project_dir` that can be loaded here

```python
from genius import TokenConfig

# simple
token_config = TokenConfig(project_name="MyCoolProjectv0", token="12345...")

# file
token_config = TokenConfig.load_from_file("my_project_dir/token.json")
```

## The GeniusManager
This is the main workhorse of the module. The GeniusManager provides easy abstractions to create new projects, or edit and utilize existing ones. I will dive more into this in another wiki but I will show the creation of the class here for reference.

```python
from genius import GeniusManager, TokenConfig, BasicAuth, ProjectConfig

# Making a new project
# We need ProjectConfig and BasicAuth
manager = GeniusManager(basic_auth=BasicAuth.load_from_file("mycreds.json"), project_config=ProjectConfig.load_from_file("my_config.json"))

# Using an existing project we only need TokenConfig
manager = GeniusManager(token_config=TokenConfig.load_from_file("my_project_dir/token.json"))
```

### Important Note
I will re-iterate this in a lot of places.

If you are making a **new** project. You **need** both a `ProjectConfig` and `BasicAuth` class to be passed into `GeniusManager`
i.e `GeniusManager(project_config=ProjectConfig(...), basic_auth=BasicAuth(...))`

If you are using an **existing** project. You will **only** use `TokenConfig` 
i.e `GeniusManager(token_config=TokenConfig(...))`

