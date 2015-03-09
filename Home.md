Welcome to the bridgeap wiki!

# FAQ:

## *** How do I install bridgeap?
### The preferred method is as follows:
1. The repository should be cloned somewhere, typically /usr/local/src/ - the default config file is based on this directory.
2. create the directory /etc/bridgeap
3. copy all of the configuration files from the git repo into it.
4. create a symlink from the bridgeap script into /usr/local/sbin/  
5. customize the /etc/bridgeap/bridgeap.conf file for your system

## *** How do I use bridgeap?
### There are two options, depending on your use case
1. On-Demand:  simply run the bridgeap script (with root privileges) to start the bridge  
    $ sudo bridge start
2. At boot:  create a symlink in /etc/init.d to the bridgeap script, according to startup convention.  
    $ ln -s /usr/local/src/bridgeap /etc/init.d/S99bridgeap


