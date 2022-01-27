 _Trying to run I: COA on a local machine? [See here](https://github.com/Indiana-Crossroads-Of-America/indiana-crossroads-of-america/wiki/Building-I:-COA-on-your-local-machine.)_
> I: COA can run on ubuntu

# Prerequisites

* You need SUDO to launch these builds
* Ensure the machine you're using is __YOUR__ machine
* Ensure you're using Ubuntu 18.04 *Minimum* 
* You don't need enterprise-grade hardware, but we recommended a medium-based VPS/Cloud Compute to handle each dependency.


# Getting Dependencies 

First, update `` sudo apt update``

![](https://img.rlmtech.xyz/a8OKqejev8.png)

Second, npm, git and tmux installs

``sudo apt install npm``
 
``sudo apt install git``

``sudo apt install tmux``

# Getting proper versioning
> For some reason, node installs a really old version.

The first command you'll run is ``npm cache clean -f``

The next command you'll run is ``npm install -g n``

After that, run ``sudo n stable`` and then ``sudo reboot``

You'll want to check your version using ``node --version`` 
>As of 1/27/22 node is suppose to be ``v16.13.* (May be 13.2 or 13.3)``

![](https://img.rlmtech.xyz/KHs4dvRERy.png)

# Getting The Repo and going to it

First, run ``sudo mkdir /home/vue/ && cd /home/vue``

Next, run ``git clone https://github.com/Indiana-Crossroads-Of-America/indiana-crossroads-of-america.git`` in /home/vue

After that type ``sudo mv indiana-crossroads-of-america project`` then type ``cd project``

# Install Dependencies using npm 

First you'll want to run ``sudo npm i`` in the project directory

Next you'll want to run ``npm install -g serve``

# Starting
type ``tmux``
Press ``CTRL + B then ,`` name it HTTP.

Then follow the steps above, navigate to the /vue/project then run ``sudo serve -s dist -l 80`` to serve it via 80.

*[TMUX](https://tmuxcheatsheet.com/)



# Secondary Commands

> We ask that you consult somebody before utilizing these on a master-server host/live instances. These commands are anticipated for developers if they're experiencing issues. The command list above^ will work best and quicker than other commands.


-M1: ``sudo PORT=80 npx vue-cli-service serve --port 80`` > forces bind to 80.

-M2: ``sudo npm run serve`` > binds to next available open port

-M3: ``serve -s dist -l 80`` < REQUIRES: -g serve, and a dist directory with built program.

-M4: ``npm run build serve -s dist -l 80``

# Contacts:

If you're having issues, see the contact form on the homepage-wiki.

