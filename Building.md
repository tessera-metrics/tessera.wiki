In order to get this project running from source, you will need to have [python](https://www.python.org/), 
[node.js](http://nodejs.org/), and a C compiler installed. node.js is used for building the web assets, 
but is not used for running the server. 

### Setting up the Python Environment

```shell
git clone git@github.com:urbanairship/cronenberg.git
cd cronenberg
virtualenv .
. bin/activate

# If you are on a Mac and have XCode 5.1 installed, you'll need this
# set before installing the dependencies from requirements.txt for
# SQLAlchemy's C extensions to compile.  export
export ARCHFLAGS=-Wno-error=unused-command-line-argument-hard-error-in-future

# Install dependencies
pip install -r requirements.txt
```

### Setting up the Javascript Environment

Javascript code is bundled using [Grunt](http://gruntjs.com/). To set
up grunt and generate the bundled .js files that the web app loads:

```shell
npm install -g grunt-cli
npm install
grunt
```

If you're going to edit the javascript files and wish to automatically
regenerate the bundled files as they're edited, run

```
grunt watch &
```

### Create the database and run

Cronenberg runs off of a sqlite backing store, which has to be
initialized, and can be populated with a bunch of demo dashboards. To
initialize the database and generate the demo dashboards:

```shell
./manage.py initdb
```

And to run it from source:

```
# Run it (defaults to http://localhost:5000)
./manage.py run
```