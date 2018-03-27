Style conventions
=================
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
##### Coding Style Guide
* Code should follow the PEP 8 style guide:
    (https://www.python.org/dev/peps/pep-0008/)

* Structure conventions:
    1. Each logical object type in the game should have its own class
    2. Objects should clearly define the parameters of their input and output
    3. Command classes should conform to a standardized return structure for internal methods, typically in a format:
        - `ret = {"attribute1": value, "attribute2":value, ..., "caller": self.caller, "stat": exit_status "msg": msg,}`
            - attributes are optional values to pass to certain methods
            - caller will usually be self.caller, but if other players are to be notified, this can be modified to a tuple for immutability or a list for mutability
            - stat is the prefix (error, success, info, test) to attach to a return message
            - msg is the message body itself and can be of either string type or a constructed type like a table.

##### Command Style Guide

##### Help format Guide
* Help should follow the PEP257 style guide:
   (https://www.python.org/dev/peps/pep-0257/)

##### Colorization Guide
* Users should be able to simply modify the skins of the built in system to conform to their own specifications

##### Interface Guide
* Standardized interface rules for customizing/displaying front-facing information to the users
