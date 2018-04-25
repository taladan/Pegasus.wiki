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
guidelines for readability and usability (the two are different beasts).

With that said, I believe it is vital to make and stick as close to a set
of guidelines as is possible.  Following that train of thought, I've decided
to make Usability and Style issue #1.  I doubt this issue will ever be
closed - that feels sort of right because we should always be striving
to simplify and unify the interface and the experience of the game.

### Necessary meta-functionality:
#### Coding Style Guide
_Code should follow the PEP 8 style guide: (https://www.python.org/dev/peps/pep-0008/)_
- Line wrap is either 79 or 99 (Taladan uses 99 due to a wide monitor)
- Function names are to be all lowercase and words separated by an underscore (`def function_name()`)
- Variables are all lowercase and words are separated by an underscore (`self.my_variable = "baz"`)
- Class names start with an uppercase letter and use camelCase. (`class MyCmdClassHelper(object):`)
- Command classes begin with `Cmd` (`class CmdJobs(Channel)`)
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
- Tests are to be written either during planning or along side code writing (All contributions must have valid and working tests)

##### File Structure conventions:
- Each system should have its own directory under `gamedir/world/`
- The base directory of each system will have at a blank `__init__.py` file so it can be walked by the python import process
- All system base class files live in the root directory of the system it belongs to
- Every system base class will have its own module (i.e. `job.py', 'bucket.py')
- Every system will have a main CmdSystem file (`class CmdJobs(Channel)`) - Functionality can be broken up as logic dictates, but the commands live in the base directory)
- Each logical object type in the game should have its own class (a Melee weapon is a base class, a Bucket for jobs is a base class, etc.)
- Objects should clearly define the parameters of their input and output in the class docstrings

#### Command Style Guide
The basic syntax of a text command in the Pegasus project will follow the following syntax:

>`[+]command[/switch] [lhNoun][/lhVerb][=][rhNoun][/rhVerb]`
>
><sup>_*Note:*_ anything surrounded by brackets (`[]`) is optional.

Some commands may or may not need the entirety of the syntax, and that's okay, but when you need multiple optionals, that's the syntax to follow.  Listed below are a few real-game examples:

* `+job[s]`
* `+job/mine`
* `+bucket/info Taladan`
* `+bucket/create Code=This is the bucket where all code jobs live.`
* `+job/create Code/This is a new job=The text of the job goes here`
* `+job/edit 42/messageId=Oldtext/Newtext`

As you can see, this allows for great flexibility within the code while allowing an actual system for handling switches and multiple arguments.  Get your if/else's ready boys & girls, the ride's going to get fun.

#### Help format Guide
_Help should follow the PEP257 style guide: (https://www.python.org/dev/peps/pep-0257/)_

#### Colorization Guide
* Users should be able to simply modify the skins of the built in system to conform to their own specifications
* Much later down the road, we may look at developing a client for connecting to Evennia so that it can do more than just text and unicode, however that will have its own discussion on style/standards.

#### Interface Guide
* Standardized interface rules for customizing/displaying front-facing information to the users

---

## Organization

* If you fork Pegasus to work on a particular system, you need to put a comment in the [Issue]() that relates to its planning.  If no issue exists, one needs to be created so that progress can be tracked.  

* Create a README.md file in the root of that system's directory.

Use the README.md file as the place where you put your mocks, prototypes, any documentation information that is necessary to understanding where you're at, what you're doing, and what the structure is going to be. This will allow others to throw in a hand if they see something, and it will keep our code cleaner - if we have to think about what we're going to put down first, we'll end up thinking it through a little more clearly.

That is not to suggest that you don't put your own style to your organization and planning, but we're also going to need to use the readme files to migrate to the Wiki (this should be in the backs of your minds as we plan, document, and code) as the last step in the process of releasing a 'working' product. The system's not done until the wiki's updated, so use the README as your project scratch pad if you need to. Lord knows I do.
