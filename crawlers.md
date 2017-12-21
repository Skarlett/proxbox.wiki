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