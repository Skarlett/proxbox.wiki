# PX Framework
PX is a multi-threaded framework like tool that uses SQLite3 to store proxies - Written in Python 2.5 =>.

### Description
PX is a tool used to scrape, collect, and check proxies on a regular basis. Its configurable, modifiable and flexible enough to run on most machines or crappy servers.

### Warnings
1. PX is still poorly tested - Please give feedback.
2. PX uses sockets tied to localhost interface to communicate through commandline applications

### Features
1. PX is made to be modified. Structure has been implemented to dynamically load "Modules" (as of 1.1.0 no reload exists)
2. PX is for python fans. If you like python, you'll like the extensions ability.
3. PX is easy to use, easy to understand, and easy to mod.
4. PX includes portable json files that give information about websites, these files can also use logic. Which again, that logic can be extended upon.
+ Geo IP look ups


## SRC Folder
 In Here - is the source files. `px-daemon.py` is our main file. Assert you have installed all our libraries required. All the continuing directories in this directory are extensions locations for PX. We will go through them.

The following are the moddable sections you'll encounter | You will find that many of the extension mechanisms are very similar

