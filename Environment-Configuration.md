# Environment
## Different Names for environment:
- Local 
- Development / integration
- Test
- Staging
- Production

These are some of the common environment names but there can be a limitless number and each organization has their own configuration.

# why do we need environments?
We can’t get to the “why” of testing environments, without mentioning the “what.” Meaning, before we cover the reasons why several environments are needed, we need to understand what the types of testing environments are.

![Environments](https://github.com/csemanish12/python-web-development/blob/master/media/environment_v2.png)

## Local Environment:
- This is used by developers for building features.
## Development environment
- This is used by the developers.
- Developers use this environment to—hopefully—unit test their code before it gets to the next stage.
## QA/Testing Environment
- This environment is used by testers, QA analysts, or other testing professionals.
- They use this environment end-to-end testing, load testing, integration testing, etc.
## Staging environment
- This is a copy of the production environment.
- The reason this environment is a copy of production is to validate that the application will run as intended after its deployment.
## Production Environment
- This is used by end-users.

# Environment Configuration
We need to properly configure the development, test, or production environment so that our application can run smoothly.

# Basic Configuration
- The Flask usually requires the configuration to be available when the application starts up.
- You can hard code the configuration in the code.

```python
app = Flask(__name__)
app.config['SQLALCHEMY_DATABASE_URI'] = 'postgresql://snc:csit@localhost/csit-snc'
app.config['SQLALCHEMY_TRACK_MODIFICATIONS'] = False
app.config['JWT_SECRET_KEY'] = 'secret'
```
Flask has an attribute called config, which is a subclass of dictionary, for keeping track of configuration values.
This is used by extensions such as jwt, sqlalchemy to store their configuration values.
We can also keep our own custom configuration in here.

config object can be manipulated(modified) like any other dictionary type objects.
```python
app.config['JWT_SECRET_KEY'] = 'secret'
```

We can also update multiple keys at once using update method of dictionary
```python
app.config.update(
    TESTING=True,
    SECRET_KEY='somesecretkey'
)
```

## Built-in Configuration Values:
- DEBUG
- TESTING
- SERVER_NAME
- etc

# Different Approach For Environment Configuration

## Configuration from Files 
Configuration becomes more manageable when we store it in separate files.
We can create a file for each type of environment such as development.py, production.py, etc

```python
app = Flask(__name__)
app.config.from_object('config.default')
app.config.from_envvar('CONFIGURATION_FILE')
```
This first loads the configuration from the "config.default" file and then overrides the values with the contents of the file that the  environment variable "CONFIGURATION_FILE" points to.

Example of configuration files

config/default.py
```python
JWT_SECRET_KEY = 'mysecretkey'
SQLALCHEMY_DATABASE_URI = 'postgresql://snc:csit@localhost/csit_snc'

```
config/development.py
```python
DEBUG = True
SQLALCHEMY_ECHO = True
CUSTOM_VARIABLE = 'development'

```
### Note: The configuration files themselves are actual Python files. Only values in uppercase are stored in the config object later on. So make sure to use uppercase letters for your config keys.


## Configuring from Environment Variables
Now that we have separated our configuration values according to our environment,
there is still an issue. Our configuration values are exposed.

Solution: We can use configuration files in conjunction with environment variables to control our configuration values directly from the environment.
We can store our configuration values in the environment which then can be accessed by our application
Environment variables can be set on Linux or OS X with the export command in the shell before starting the server:
```python
export JWT_SECRET_KEY='5f352379324c22463451387a0aec5d2f'
export CONFIGURATION_FILE=config/development.py
export SQLALCHEMY_DATABASE_URI='postgresql://snc:csit@localhost/csit_snc'
```
### Note: Make sure the above command does not has any space before or after '='.
Once it is added in our environment, we can access this variable using the "os" module and our configuration file will look like this

config/default.py
```python
import os
JWT_SECRET_KEY = os.environ.get('JWT_SECRET_KEY')
SQLALCHEMY_DATABASE_URI = os.environ.get('SQLALCHEMY_DATABASE_URI')

```
You can find the implementation over this [commit](https://github.com/csemanish12/python-web-development/commit/8a706904fb812ab48619de11d05384f112539e42)
