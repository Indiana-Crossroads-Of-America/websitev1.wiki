> I: COA can run on ubuntu

**You will need SUDOER's permissions.**

# Getting Dependencies 

First, update `` sudo apt update``

![](https://img.rlmtech.xyz/a8OKqejev8.png)

Second, install NPM & git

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

# Getting The Repo

First, run ``sudo mkdir /home/vue/ && cd /home/vue``

Next, run ``git clone https://github.com/Indiana-Crossroads-Of-America/indiana-crossroads-of-america.git`` in /home/vue

After that type ``sudo mv indiana-crossroads-of-america project`` then type ``cd project``

Next you'll want to run ``sudo npm i`` in the project directory``
