# Running the application in a standalone mode

## Prerequisites (OSX)
You need to install the following dependencies. JDK version is important,
using latest version won't work.

```bash
# Install apache maveni as follows; Navigate to https://maven.apache.org/download.cgi
# Select a recent archive, the following is recommend/has been proven to work:
# https://dlcdn.apache.org/maven/maven-3/3.9.7/binaries/apache-maven-3.9.7-bin.tar.gz
# then...

cd $HOME
mkdir software && cd software
curl https://dlcdn.apache.org/maven/maven-3/3.9.7/binaries/apache-maven-3.9.7-bin.tar.gz --output apache-maven-3.9.7-bin.tar.gz
gunzip apache-maven-3.9.7-bin.tar.gz
tar -xvf apache-maven-3.9.7-bin.tar

# Set these environment variables
export TERM=xterm-color
export M2_HOME=$HOME/software/apache-maven-3.9.7
export M2=$M2_HOME/bin

# Use brew to install the right JDK
brew update
brew tap homebrew/cask --force
brew install --cask temurin@8

# The quickstart script should now compile and run the service (see below). The command is:
./quickstart
```

## Overview
The script `quickstart` will bootstrap the application from clean into a full running application
in a completely standalone setup. Mock versions of components to handle company search,
authentication and GDS notify will be wired in, and the application will use an in-memory
database instance, which will not be persisted between runs.

The first time you run this on a clean machine, the build tool, `sbt`, will download all the
dependency libraries and compile the application code. This can take a few minutes, but the
dependencies are cached and compilation is incremental, so subsequent runs will be a lot faster
to start up.

Play framework will be run in development mode. This means that if you make changes to project files,
scala, templates, sass, etc, then these will get recompiled when you refresh the page in your browser.

Once it is running, point your browser at http://localhost:9000

Use CTRL-D to shut down the application.
