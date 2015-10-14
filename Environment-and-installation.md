This page contains information for developers wanting to contribute to our community and who require support with setting up their environment and installing a local of Solomon locally.

##Contents
* [Installation on UNIX and Linux machines](#installation-on-unix-and-linux-machines)
* [Installation on Windows machines](#installation-on-windows-machines)

##Installation on UNIX and Linux machines 
###Step 1 - setting up your environment
The following items must be installed on your machine before you proceed with installation:
* [Git](http://git-scm.com/)
* [Node.js](http://nodejs.org/) with Node Package Manager (NPM)
* [Bower](http://bower.io/). With NPM installed you can execute `npm install -g bower` into your terminal.
* [Ember CLI](http://www.ember-cli.com/). With NPM installed your can execute `npm install -g ember-cli` into your terminal.

###Step 2 - clone this repository
Open your terminal and execute the following commands:
* `git clone https://github.com/hebeworks/Solomon.git`
* `cd` into the clone directory
* `npm install`
* `bower install`

To check if your installation has been successful try [[running|local-development]] Solomon.

[[Return to Documentation|documentation]]

##Installation on Windows machines:
*The following instructions have been tested on a generic Windows 7 installation.*

###Step 1 - setting up your environment
The following items must be installed on your machine before you proceed with installation:
* [Git](http://git-scm.com/download/win), making sure you check the "Use GIT from the Windows Command Prompt" option
* [Node.js](http://nodejs.org/) with Node Package Manager (NPM)
* [Bower](http://bower.io/). With NPM installed you can execute `npm install -g bower` into your command prompt.
* [Ember CLI](http://www.ember-cli.com/). With NPM installed your can execute `npm install -g ember-cli` into your command prompt.

###Step 2 - clone this repository
Open your command prompt and execute the commands listed below. Whenever possible, run your command prompt as Administrator to avoid speed and installation issues:
* `git clone https://github.com/hebeworks/Solomon.git`
* `cd` into the clone directory
* `npm install`
* `bower install`
* `ember windows`

To check if your installation has been successful try [[running|local-development]] Solomon.

### Windows performance
Windows rebuilds can be significantly slower than other platforms. We have added ember-cli-windows-addon to help improve matters. See [ember-cli-windows-addon](http://www.ember-cli.com/#windows) for more information.

[[Return to Documentation|documentation]]