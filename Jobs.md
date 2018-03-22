# Jobs System
([src](https://github.com/taladan/Pegasus/tree/origin/world/jobs))

The Jobs system is based from and influenced heavily by AnomalyJobs.  I have nothing
but praise for the AJ devs and contributors - they took an extremely cludgy coding syntax
and did something amazing with it.  Kudos to AnomalyJobs for all their work and thanks for
the inspiration to do this project. Visit the code archive [here](https://code.google.com/archive/p/anomalyjobs/).

Design ideology
===

Jobs is a task management system, plain and simple.  It is designed to give flexible access to various
elements of the system as well as a multitude of actions that can be performed on the system.

### Everything's a Thing!

Owing to the nature of OOP where everything is an object, Evennia gives us an array of useful object types.
One of the objects that we are provided with is a ['Channel'](https://github.com/evennia/evennia/wiki/Communications#channels) type.  
This allows the passing of messages among users, be they admin, accounts, or characters.  Technically with the evennia puppeting system,
you can @mail your 'Bowl of Fruit', depending on who's playing the bowl of fruit at the moment.  Channels are not messages themselves...if it helps
think of Envelopes.  Jobs is broken down into three objects.

#### Bucket
A bucket holds jobs focused on a central topic or category.  I could have called this Topics, but as an homage to AnomalyJobs, I'm retaining the 
wording of Bucket.  Buckets are a type of Channel. Buckets may hold many jobs.

In the output of the +buckets command, you will see that buckets have:
* Bucket - A single, unique name for the bucket. Anything over 12 characters will be truncated in the display.
  
* Description - This gives a description of the bucket.  This is a string of no more than 45 characters.

* Jobs - The total number of jobs on that specific bucket.

* PCT - This is the percentage complete of jobs that have passed into each bucket

* C - This is the board that jobs will be posted to when they are completed.\*

* A - This is the board that jobs will be posted to when they are approved.\*

* D - This is the board that jobs will be posted to when they are denied.\*

_(* - This is only applicable if you have a bbsys on your server.)_

##### Commands
* `+bucket(s)` - displays a list of buckets available to the user
* `+bucket/create` - creates a bucket
* `+bucket/check` - checks which buckets a user has access to
* `+bucket/access` - grants access to a bucket's actions (switches)
* `+bucket/delete` - deletes a bucket
* `+bucket/info` - returns info about a particular bucket
* `+bucket/monitor` - allows a user to start/stop monitoring a bucket for new jobs
* `+bucket/rename` - renames a bucket
* `+bucket/set` - sets an option on a bucket

#### Job
A Job holds messages about a specific topic.  This will allow you to reply to messages and perform different operations on these
messages.  Jobs may have many messages, but may only belong to one bucket at a time.

Job objects have the following attributes:
    * A header - This holds meta information (sender, date/time, jobid, hash and bucket info)
    * A body - This is the actual message body itself.
    * A footer - if any pertinent info is neccessary about the job, it will display here
    
##### Commands

#### Message
A Message is exactly that - an evennia [Msg](https://github.com/evennia/evennia/wiki/Communications#msg) object.
The only thing jobs does to messages is add a slight layer of handling to them to be able to format replies.

Messages use a unique hash as a msgid to associate replies with them.  

The following tags exist on messages (all under the category of jobs)
    * "Job:JID" where the JID is a unique hex hash.
    * "Reply:X" where X is either Root (a root level reply) or the parent message hash id 
    * "U" defines a 'new' or unread job. Once this job has been read by a recipient, it will remove the tag.

##### Commands
