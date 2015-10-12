#Platform Support
This page contains information for developers wanting to contribute to our community and who require support with setting up their environment and installing a local of Solomon locally.

##Contents
* [Setting up your environment](##setting-up-your-environment)
* [Installation on UNIX and Linux machines](##installation-on-unix-and-linux-machines)
* [Installation on Windows machines](##installation-on-windows-machines)
* [Running and Development](##running-and-development)

##Setting up your environment
The following items should be installed on your machine before you proceed:
* [Git](http://git-scm.com/)
* [Node.js](http://nodejs.org/) (with NPM)
* [Bower](http://bower.io/)
* [Ember CLI](http://www.ember-cli.com/)

##Installation on UNIX and Linux machines 
Open your terminal and enter the following commands:
* `git clone <repository-url>` this repository
* `cd` into the new directory
* `npm install`
* `bower install`

To check if your installation has been successful try [running](##running-and-development) Solomon.

##Installation on Windows machines:
### Windows Installation Process
Tested on generic Windows 7 installation
Whenever possible run your command prompt as Administrator to help with potential speed and installation issues
* install git `http://www.git-scm.com/download/win` make sure to check the "Use GIT from the Windows Command Prompt' option
* install node & npm `https://nodejs.org/download/`
* install bower globally `npm install -g bower`
* install ember-cli globally `npm install -g ember-cli`
* open a command prompt and `cd` to the folder you want to install this app
* `git clone <repository-url>` this repository
* `cd` into the new directory
* `npm install`
* `bower install`

### Windows performance
Windows rebuilds can be significantly slower than other platforms
We have added ember-cli-windows-addon to help improve things
see [ember-cli-windows-addon](http://www.ember-cli.com/#windows) for more info
* When developing using Windows, after installation run `ember windows`
This should configure your project to run much faster
* Also, whenever possible run your command prompt as Administrator to help with potential speed and installation issues

##Running and Development
