This is the modification/extension of the logic interpretation of the JSON URL entries.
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