Installation
==============

In this repository you can find a et of tools to help in developing, deploying and testing FIWARE's IdM KeyRock using [Fabric](http://www.fabfile.org/). If you rather install it step by step on your own, please head to each component repository and follow their installation steps.

The IdM is made out of two components, the web-based front-end and the restful back-end. You can check specific documentation in their repos.

Back-end [ging/keystone](https://github.com/ging/keystone)  

Front-end [ging/horizon](https://github.com/ging/horizon)  

### Tools installation
For the instructions on how to install the IdM using the tools scroll down to the next section. This section covers the tools installation.

Install python and python-dev
`sudo apt-get install python-dev `

Clone the tools in your machine  
```
git clone https://github.com/ging/fi-ware-idm idm && cd idm
```

Create a settings file
```
cp conf/settings.py.example conf/settings.py
```

Install virtualenvwrapper. Follow the instructions here https://virtualenvwrapper.readthedocs.org/en/latest/index.html

Create a virtualenv and activate it
```
mkvirtualenv idm_tools
```
Install python dependencies
```
pip install -r requirements.txt
```

**Configuration**  
There is a configuration file template in /conf/settings.py.example. This provides as a good base configuration file that should be enough for a test/development installation. Some options you might have to pay some attention to are:
* IDM_ROOT: if the location of the keystone and horizon components in your system is not directly inside the folder where you have cloned the tools you will have to set this accordingly.
* HORIZON_DEV_ADDRESS: sets the address and port where the frontend will listen to. Default is localhost:8000, you might want to tweak it based on your set up.
* KEYSTONE_ADMIN_PORT and KEYSTONE_PUBLIC_PORT: if you need to use different ports for the keystone back-end

**Usage**  
_right now only localhost command works, dont use keystonehost or horizonhost_  
To see all available commands use 
```
fab --list
```

With the virtualenv activated (use [workon](https://virtualenvwrapper.readthedocs.org/en/latest/command_ref.html?highlight=workon)) you can run the commands using fab task1 task2. The first task must always be one to set the target host (localhost for example). The second task can be any of the other tasks. 
For example: 
```
fab keystonehost keystone.populate
```

Some tasks accept arguments that override the defaults from conf/settings.py. It is recommended to use settings.py to configure the tasks but you can use this arguments in a per-task basis if you find you need it. Other tasks might need explicit arguments like the path to a file. The way to pass arguments to tasks is simple and documented [here](http://docs.fabfile.org/en/1.10/tutorial.html#task-arguments)
For example: 
```
fab localhost keystone.task:one_arg='this',another='that'
```

Use the -p option to prevent Fabric from asking you for your password on every command when executing tasks on remote hosts:
```
-p PASSWORD, --password=PASSWORD

Sets env.password to the given string; it will then be used as the default password when making SSH connections or calling the sudo program.
```

### Steps to install the IdM using the tools
*Front-end*  
```
fab localhost horizon.install
```
You can check everything went OK running the development server, but you wont be able to log in until you install the backend.
```
fab localhost horizon.dev_server
```
*Back-end*  
```
fab localhost keystone.install
fab localhost keystone.database_create
fab localhost keystone.dev_server
```
You will need to populate the database with some data needed for the IdM to work properly. In another console and keeping the server on run
```
fab localhost keystone.populate
```
You can now log into the web using the administrative account (by default user idm pass idm). If you want some more data to play around run keystone.test_data. This will create some users and organizations to make it easier to try the IdM. Log in with user0@test.com (default password test).
```
fab localhost keystone.test_data
```
If at some point you want to clean up, run keystone.database_reset. It will delete the whole database, create it again and populate it.
```
fab localhost keystone.database_reset
```
Finally, if you want to run the keystone backend in the backgroud you can install it as a service

```
fab localhost keystone.set_up_as_service
```