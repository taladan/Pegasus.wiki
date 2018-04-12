###### _(PSC)_

From PEP257:
##### _"A universal convention supplies all of maintainability, clarity, consistency, and a foundation for good programming habits too. What it doesn't do is insist that you follow it against your will. That's Python!"_
[//]: # (TODO: Fix this so it displays with a 50% text and possibly centered)
<div>
  <span style="font-size:25%">
    Tim Peters on comp.lang.python, 2001-06-16
  </span>
</div>

In the years that I've worked online and with computers, one thing
that has been very evident is the use and necessity of guidelines to
standardize functionality across systems, platforms, etc.  Even forums
for communications use standardized (or near-standardized) post formatting
guidelines for readability and useability (the two are different beasts).

With that said, I believe it is vital to make and stick as close to a set
of guidelines as is possible.  Following that train of thought, I've decided
to make Useability and Style issue #1.  I doubt this issue will ever be
closed - that feels sort of right because we should always be striving
to simplify and unify the interface and the experience of the game.

### Necessary meta-functionality:
#### Coding Style Guide
_Code should follow the PEP 8 style guide: (https://www.python.org/dev/peps/pep-0008/)_
- Line wrap is 99
- Function names are to be all lowercase and words separated by an underscore (`def function_name()`)
- Variables are all lowercase and words are separated by an underscore (`self.my_variable = "baz"`)
- Class names start with an uppercase letter and use camelCase. (`class MyCmdClass(object):`)
- When using strings, always use double quotes (`myvar = "Some string"`)
- All iterables must have a trailing comma (`mylist = ["A", "B", "C", "D",]
- Readability linebreaks come before binary operators in a declaration:
    ```
    myvar = some_function(var1 + var2
                         + var3 + var4
                         + var5 + var6
                         )
    ```
- Use of whitespace for logical separation is encouraged as needed

##### File Structure conventions:
- Each system should have its own directory under `gamedir/world/`
- The base directory of each system will have at least a blank `__init__.py` file
- All system base class files live in the root directory of the system it belongs to
- Every system base class will have its own module (i.e. `job.py', 'bucket.py')
- Every system will have a main CmdSystem file (Functionality can be broken up as logic dictates, but the commands live in the base directory)
- Each logical object type in the game should have its own class (a Melee weapon is a base class, a Bucket for jobs is a base class, etc.)
- Objects should clearly define the parameters of their input and output in the class docstrings
- Command classes should conform to a standardized return structure for internal methods where applicable, typically in a format:
 ```
 ret = {"attribute1": value, "attribute2":value, ..., "caller": self.caller, "stat": exit_status "msg": msg,}
 ```
In the example above:    
* attributes are optional values to pass to certain methods
* caller will usually be self.caller, but if other players are to be notified, this can be modified to a tuple for immutability or a list for mutability
* stat is the prefix (error, success, info, test) to attach to a return message
* msg is the message body itself and can be of either string type or a constructed type like a table.

#### Command Style Guide

#### Help format Guide
_Help should follow the PEP257 style guide: (https://www.python.org/dev/peps/pep-0257/)_

#### Colorization Guide
* Users should be able to simply modify the skins of the built in system to conform to their own specifications

#### Interface Guide
* Standardized interface rules for customizing/displaying front-facing information to the users
