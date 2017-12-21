## Providers
 This folder contains a bunch of crap it needs, and stuff you can play with.
 Files Generated:

  + proxies.sqlite3 - Stores proxies + proxies info in proxy_list and stores time scraped from providers in renewal 
  + last_backup - stores epoch of last backup if any

### Provider JSON files.
Under `etc/providers` you will find your providers file. This file contains URLs, a second count (renewal), and a flag for use. You may modify this file directly.


`renewal (int)` which is how often the proxy source should be scraped, **counted in seconds.**

`use (bool)` Which specifies if this proxy srouce should be used

`type (socks5|http|nonspecific)` This contains the protocol, if a source specifically gives a certain protocol, this should be specified. In unpredictable enviorments, `nonspecific` should be used instead of a protocol.

`driver (requests|cfscrape|phantomjs)` This contains which driver you'd like to use collect the proxies. PhantomJS & CFScrape is untested.

In the url list field under `types`, there is logic the can be applied to quickly generate predictable url strings.
The current implied syntax is currently as following.

#### Logic in JSON URLs
So you might notice our URLs look a little weird.

`https://link.com/socks5/{%d-%Y-%m}/{range(1,5)}`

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

