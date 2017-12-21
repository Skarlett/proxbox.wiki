This is a regular process that happens right after the scrape function is completed.

Example:

    USE = False
    
    def test(pxf):
      print "I ran. proof: "+str(pxf)
    
    def setup(pxf):
      pxf.tasks.append(test)