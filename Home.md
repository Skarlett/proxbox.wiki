# PX Framework
PX is a multi-threaded framework like tool that uses SQLite3 to store proxies - Written in Python 2.5 =>.

### Description
PX is a tool used to scrape, collect, and check proxies on a regular basis. Its configurable, modifiable and flexible enough to run on most machines or crappy servers.

### Warnings
1. PX is still poorly tested - Please give feedback.
2. PX uses sockets tied to localhost interface to communicate threw commandline applications

### Features
1. PX is made to be modified. Structure has been implemented to dynamically load "Modules" (as of 1.1.0 no reload exists)
2. PX is for python fans. If you like python, you'll like the extensions ability.
3. PX is easy to use, easy to understand, and easy to mod.
4. PX includes portable json files that give information about websites, these files can also use logic. Which again, that logic can be extended upon.
+ Geo IP look ups

## ETC Folder 
 This folder contains a bunch of crap it needs, and stuff you can play with.
   Files Generated:
     + proxies.sqlite3 - Stores proxies + proxies info in proxy_list and stores time scraped from providers in renewal 
     + last_backup - stores epoch of last backup if any

### Provider JSON files.
Under `etc/providers` you will find your providers file. This file contains URLs, a second count (renewal), and a flag for use. You may modify this file directly.

#### Logic in JSON URLs
So you might notice our URLs look a little weird. (`https://link.com/socks5/{%d-%Y-%m}/{range(1,5)}`)
This is because logic is being ran through them for shorthand cuts and dynamic programming. Mods for this can be found at `src/factory_mods`

+ Precentage Replacement is based off `time.strftime`
+ range is builtin, others can be added.

#### Keyword Table in JSON

    {
      "use": False, # Use this file?
      "providers": { # Data
        "website.com": { # UUID of website in DB
          "use": true, # Use this website
          "renewal": 86400, # 24 hours in seconds
          "driver": "requests", # requests | cfscrape (CloudFlare scrape) | phantomjs
          "types": {
            "nonspecific":["https://website.com/1"], # Non specific URL category
            "socks5":["https://website.com/socks5"], # Categories from here.
            "http":["https://website.com/http"],
            "https":["https://website.com/https"],
            "socks4":["https://website.com/socks4"]
          }
       }
    }


## SRC Folder
 In Here - is the source files. `px-daemon.py` is our main file. Assert you have installed all our libraries required. All the continuing directories in this directory are extensions locations for PX. We will go through them.

The following are the moddable sections you'll encounter | You will find that many of the extension mechanisms are very similar
### crawlers
 So this is an extension of a website scraper object. You can see these need very special logic to operate or crawl websites larger than a single range of link generation would. Mods/Extensions can be inserted into `src/crawlers`

Example:
    
    from __init__ import Provider
    USE = False # required

    class Website(Provider):
      def __init__(self):
        Provider.__init__(self, uuid="website.com", renewal=60 * 60 * 24, use=USE)
        list_of_urls = ['http://webite.com/proxies.html'] # special code to grab urls or generate
        self.urls.add(list_of_urls)

    # also required setup func
    # function hooks into memory extra objects
    def setup(factory):
      factory.providers.add(Website())

### factory_mods
As mentioned before, this is the modification/extension of the logic interpretation of the JSON URL entries.
This is the logic between the syntaxed `{` and `}`.

Iteratives are considered 'active_funcs` while `passive_funcs` are considered substitutions like `time.strftime`

Example:

    USE = False
    def ten():  # Tested
      return [str(i) for i in range(10)]
    
    def ten_digit_to_written(string): # Not really tested
      return string.replace('10', 'ten')
    
    def setup(interpreter):
      interpreter.active_funcs.add(ten)
      interpreter.passive_funcs.add(ten_digit_to_written)

### sys_commands
This is the section that communicates between the system commandline interface with it's functions.

Simple Example:
    
    USE = True
    
    def test():
      print "did you hear that..?"
      return "Someone, Finally!" # Callback

    def setup(cmd):
      cmd.commands.extend([
        test
      ])
    
Extra Utilities usage:

    from __init__ import Command
    USE = False
    def test(args=False)
      return "Woah. Arguments." if args else "hai."

    def setup(cmd):
      cmd.commands.extend([
        Command(test, ('--other-args',) # aliases
                self_name=True # addes '--test' to aliases above
                param_map=((True, ('-args',))) # arguments added in order to passing, including flags
                # if data (True) is not a bool, it's next argument will be looked for,
                # if it is a bool, it will be flipped.
               ),
      ])

### tasks
This is a regular process that happens right after the scrape function is completed.

Example:

    USE = False
    
    def test(pxf):
      print "I ran. proof: "+str(pxf)
    
    def setup(pxf):
      pxf.tasks.append(test)
