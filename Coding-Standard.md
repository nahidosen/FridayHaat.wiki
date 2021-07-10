## Naming Conventions
* Function
> Use a lowercase word or words. Separate words by underscores to improve readability
```
function 
my_function
```
* Variable
> Use a lowercase single letter, word, or words. Separate words with underscores to improve readability
```
x 
var 
my_variable
```
* Class
> Start each word with a capital letter. Do not separate words with underscores. This style is called PascalCase
```
Model
MyClass
```
* Method
> Use a lowercase word or words. Separate words with underscores to improve readability
```
class_method 
method
```
* Constant
> Use an uppercase single letter, word, or words. Separate words with underscores to improve readability
```
CONSTANT 
MY_CONSTANT 
MY_LONG_CONSTANT
```
* Module
> Use a short, lowercase word or words. Separate words with underscores to improve readability
```
module.py 
my_module.py
```
* Package
> Use a short, lowercase word or words. Do not separate words with underscores
```
package
mypackage
```
### Choosing Names
* The best way to name objects in Python is to use descriptive names to make it clear what the object represents
```
name = 'John Smith'
first_name, last_name = name.split()
print(last_name, first_name, sep=', ')
>>> 'Smith, John'
```
* Use the most concise but descriptive names possible for methods
```
def multiply_by_two(x):
    return x * 2
```
## Code Layout
### Blank Lines
* Surround top-level functions and classes with two blank lines
> Top-level functions and classes should be fairly self-contained and handle separate functionality. It makes sense to put extra vertical space around them, so that it’s clear they are separate
```
class MyFirstClass:
    pass


class MySecondClass:
    pass


def top_level_function():
    return None
```
* Surround method definitions inside classes with a single blank line
> Inside a class, functions are all related to one another. It’s good practice to leave only a single line between them
```
class MyClass:
    def first_method(self):
        return None

    def second_method(self):
        return None
```
* Use blank lines sparingly inside functions to show clear steps
> Sometimes, a complicated function has to complete several steps before the **return statement**. To help the reader understand the logic inside the function, it can be helpful to leave a blank line between each step.
```
def calculate_variance(number_list):
    sum_list = 0
    for number in number_list:
        sum_list = sum_list + number
    mean = sum_list / len(number_list)

    sum_squares = 0
    for number in number_list:
        sum_squares = sum_squares + number**2
    mean_squares = sum_squares / len(number_list)

    return mean_squares - mean**2
```
## Maximum Line Length
* Lines should be limited to 79 characters. This is because it allows to have multiple files open next to one another, while also avoiding line wrapping
```
def function(arg_one, arg_two,
             arg_three, arg_four):
    return arg_one
```
## Line Breaking
* If line breaking needs to occur around binary operators, like + and *, it should occur before the operator. This rule stems from mathematics. Mathematicians agree that breaking before binary operators improves readability
```
total = (first_variable
         + second_variable
         - third_variable)
```
## Indentation
* Indentation, or leading whitespace, is extremely important in Python. The indentation level of lines of code in Python determines how statements are grouped together
```
x = 3
if x > 5:
    print('x is larger than 5')
```
### Indentation Following Line Breaks
* Add a comment after the final condition. Due to syntax highlighting in most editors, this will separate the conditions from the nested code
```
x = 5
if (x > 3 and
    x < 10):
    # Both conditions satisfied
    print(x)
```
* Add extra indentation on the line continuation
```
x = 5
if (x > 3 and
        x < 10):
    print(x)
```
## Putting Closing Brace
* Line up the closing brace with the first non-whitespace character of the previous line
```
list_of_numbers = [
    1, 2, 3,
    4, 5, 6,
    7, 8, 9
    ]
```
* Line up the closing brace with the first character of the line that starts the construct
```
list_of_numbers = [
    1, 2, 3,
    4, 5, 6,
    7, 8, 9
]
```
## Comments
* Limit the line length of comments and docstrings to 72 characters
* Use complete sentences, starting with a capital letter
* Make sure to update comments while changing code
### Block Comments
* Indent block comments to the same level as the code they describe
* Start each line with a # followed by a single space
* Separate paragraphs by a line containing a single #
```
for i in range(0, 10):
    # Loop over i ten times and print out the value of i, followed by a
    # new line character
    print(i, '\n')
```
### Inline Comments
* Use inline comments sparingly
* Write inline comments on the same line as the statement they refer to
* Separate inline comments by two or more spaces from the statement
* Start inline comments with a # and a single space, like block comments
* Don’t use them to explain the obvious
```
empty_list = []  # Initialize empty list

x = 5
x = x * 5  # Multiply x by 5
```
## Documentation Strings
* Surround docstrings with three double quotes on either side, as in """This is a docstring"""
* Write them for all public modules, functions, classes, and methods
* Put the """ that ends a multiline docstring on a line by itself:
```
def quadratic(a, b, c, x):
    """Solve quadratic equation via the quadratic formula.

    A quadratic equation has the following form:
    ax**2 + bx + c = 0

    There always two solutions to a quadratic equation: x_1 & x_2.
    """
    x_1 = (- b+(b**2-4*a*c)**(1/2)) / (2*a)
    x_2 = (- b-(b**2-4*a*c)**(1/2)) / (2*a)

    return x_1, x_2
```
## Whitespace in Expressions and Statements
> Whitespace can be very helpful in expressions and statements when used properly. If there is not enough whitespace, then code can be difficult to read, as it’s all bunched together. If there’s too much whitespace, then it can be difficult to visually combine related terms in a statement
### Whitespace Around Binary Operators
* Assignment operators (=, +=, -=, and so forth)
* Comparisons (==, !=, >, <. >=, <=) and (is, is not, in, not in)
* Booleans (and, not, or)
```
if x>5 and x%2==0:
    print('x is larger than 5 and divisible by 2!')
```
> In slices, colons act as a binary operators. Therefore, the rules outlined in the previous section apply, and there should be the same amount of whitespace either side
```
list[3:4]

# Treat the colon as the operator with lowest priority
list[x+1 : x+2]

# In an extended slice, both colons must be
# surrounded by the same amount of whitespace
list[3:4:5]
list[x+1 : x+2 : x+3]

# The space is omitted if a slice parameter is omitted
list[x+1 : x+2 :]
```
### Avoid Adding Whitespace
* Immediately inside parentheses, brackets, or braces
```
# Recommended
my_list = [1, 2, 3]

# Not recommended
my_list = [ 1, 2, 3, ]
```
* Before a comma, semicolon, or colon
```
x = 5
y = 6

# Recommended
print(x, y)

# Not recommended
print(x , y)
```
* Before the open parenthesis that starts the argument list of a function call
```
def double(x):
    return x * 2

# Recommended
double(3)

# Not recommended
double (3)
```
* Before the open bracket that starts an index or slice
```
# Recommended
list[3]

# Not recommended
list [3]
```
* Between a trailing comma and a closing parenthesis
```
# Recommended
tuple = (1,)

# Not recommended
tuple = (1, )
```
* To align assignment operators
```
# Recommended
var1 = 5
var2 = 6
some_long_var = 7

# Not recommended
var1          = 5
var2          = 6
some_long_var = 7
```
## Programming Recommendations
* Never compare Boolean values to True or False using the equivalence operator
```
# Not recommended
my_bool = 6 > 5
if my_bool == True:
    return '6 is bigger than 5'

# Recommended
if my_bool:
    return '6 is bigger than 5'
```
* Use the fact that empty sequences are falsy in if statements
```
# Not recommended
my_list = []
if not len(my_list):
    print('List is empty!')

# Recommended
my_list = []
if not my_list:
    print('List is empty!')
```
* Use is not rather than not ... is in if statements
```
# Not recommended
if not x is None:
    return 'x exists!'

# Recommended
if x is not None:
    return 'x exists!'
```
* Never use if x: when meaning if x is not None:
```
# Not Recommended
if arg:
    # Do something with arg...

# Recommended
if arg is not None:
    # Do something with arg...
```
* Use .startswith() and .endswith() instead of slicing
```
# Not recommended
if word[:3] == 'cat':
    print('The word starts with "cat"')

# Recommended
if word.startswith('cat'):
    print('The word starts with "cat"')
```

