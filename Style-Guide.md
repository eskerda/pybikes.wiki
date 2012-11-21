This project is not too strict on style, being an infringer myself, but as far as possible, try to follow [PEP 8](http://www.python.org/dev/peps/pep-0008/), with focus on:

* Use 4 spaces for indentation.
* Do not mix tabs and spaces. Use only spaces.
* Maximum line length of 79 chars.
* Alignment:
```
# Aligned with opening delimiter
foo = long_function_name(var_one, var_two,
		         var_three, var_four)

# More indentation included to distinguish this from the rest.
def long_function_name(
	var_one, var_two, var_three,
	var_four):
    print(var_one)
```
* Separate top level functions and class definitions with 2 blank lines
* Import order:
  * Standard
  * Related 3rd party
  * library specific