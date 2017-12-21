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