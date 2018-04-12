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

Bucket objects have the following attributes:

    approval_board - (int) BBoard to post approved jobs
    completion_board - (int) BBoard to post completed jobs
    createdby - (tuple of strings) Creator of job
    denial_board - (int) BBoard to post denied jobs
    due_timeout - (int) Number of days until job times out
    group - (string) the group/faction that has access to this job system
    locked - (bool) Buckets that are locked can only be posted to by the system
    num_completed_jobs - (int) Total jobs in bucket that have been completed
    num_approved_jobs -  (int) Total jobs in bucket that have been approved
    num_denied_jobs - (int) Total jobs in bucket that have been denied
    num_of_jobs - (method) Total current jobs on bucket
    resolution_time - (method) Average resolution time for bucket
    per_player_actions - (dict) Actions a player has access to on a bucket
    percent_approve - (float) Percentage of jobs approved that go through the bucket
    percent_complete - (float) Percentage of jobs completed that go through the bucket
    percent_deny - (float) Percentage of jobs denited that go through the bucket
    total_jobs - (method) Total number of jobs on the bucket
    valid_actions - (tuple) Actions available to the bucket
    valid_settings - (tuple) settings availabe to the bucket
    default_notification - Message sent to recievers when a job is posted to a bucket.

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

Jobs have the following sections:
* A header - This holds meta information (sender, date/time, jobid, hash and bucket info)
    - basic headers are implemented
* A body - This is the actual message body itself.
    - Currently we do no proccessing to the actual body of the message itself.  Just
    slap it in and go.
* A footer - if any pertinent info is neccessary about the job, it will display here
    - footers are not yet implemented
* Replies - Any replies sent to the job or messages within the job.
    - replies are not yet implemented

###### Job object:
The job object has the following attributes:
* `action_list` - valid actions performed on a job
* `tagged` - returns any objects tagged to access this job
* `actions_list` - actions that have been performed on this job
* `assigned_to` - people/person this job is assigned to
* `assigned_by` - who assigned this job
* `bucket` - which bucket the job is held in
* `due` - due date of job
* `locked` - boolean
* `status` - current status of job (created with NEW)
* `tagged` - people tagged in job
* `title` - title of job
* `priority` - priority of job

##### Commands
The following commands are going to be available for jobs.  I will be explaining my process here as I go.

#### `+job/<all|mine|new>`:
_List all/yours/new jobs_
###### `+job/all`:
 The jobs system should search all buckets a character has access to and return all
jobs in a list.  By default the sort type is from oldest to newest in descending order
Any jobs that are claimed by a character should show up in a (configurable) color.
Any jobs that a character has participated in a discussion of should show up in a
different (configurable) color. Jobs that are tagged for the character show up in a
third (configurable) color.
* not implemented yet

###### `+job/mine`:
The jobs system should search all buckets a character has access to and return only jobs
that character has claimed or been assigned to in one (configuragle) color.  Jobs the character
has participated in show up as a different (configurable) color.  Jobs that are not claimed by,
tagged with or participated in by a character are not displayed.
* not implemented yet

######  `+job/new`:
The jobs system should search all buckets a character has access to and return only jobs
that have been added to the system since the last time the character checked the jobs. (including
jobs that have been newly commented).
* not implemented yet

#### `+job/act <#>`:
_Display actions on a job_
This command should show a summary of all actions performed on a job, the date it was done,
the person who did it, and the first few characters of any text added by that action.
* not implemented yet

#### `+job/reply <#>[/#]=<reply>`:
_Replies to a job or a reply on a job_
If the second switch is omitted, it replies directly to the root message of the job.
If the second switch is included, it replies to a comment on the job instead.
* not implemented yet

#### `+job/all <#>`:
_Displays all comments in a job_

* not implemented yet
#### `+job/approve <#>=<comment>`:
_Approve a player request_
* not implemented yet

#### `+job/assign <#>=<<player>|none>`:
_Assign a job to player_
* not implemented yet

#### `+job/catchup`:
_Clears new jobs_
* not implemented yet

#### `+job/checkin <#>`:
_Checks in a job_
* not implemented yet

#### `+job/checkout <#>`:
_Checks out a job_
* not implemented yet

#### `+job/claim <#>`:
_Assign a job to yourself_
* not implemented yet

#### `+job/clean`:
_Remove non-players from job data_
* not implemented yet

#### `+job/clone <#>`:
_Clones a job_
* not implemented yet

#### `+job/complete <#>=<comment>`:
_Complete a job_
* not implemented yet

#### `+job/create <bucket>/<title>=<comments>`:
_Create a job manually_
Implemented and testing

#### `+job/credits`:
_Display credit information_
* not implemented yet

#### `+job/delete <#>`:
_Delete a job (Bucket admin)_
* not implemented yet

#### `+job/deny <#>=<comment>`:
_Deny a player request_
* not implemented yet

#### `+job/due <#>=<<date>|none>`:
_Set job due date_
* not implemented yet

#### `+job/edit <#>/<entry #>=<old>/<new>`:
_Edits a job_
* not implemented yet

#### `+job/esc <#>=<green|yellow|red>`:
_Escalate a job's priority_
* not implemented yet

#### `+job/help <#>`:
_Display help for a job's bucket_
* not implemented yet

#### `+job/last <#>=<X>`:
_List last <X> entries in <#>_
* not implemented yet

#### `+job/list <bucket>`:
_List all jobs in <bucket>_
* not implemented yet

#### `+job/lock <#>`:
_Locks a job and prevents changes_
* not implemented yet

#### `+job/log <#>`:
_Logs a job_
* not implemented yet

#### `+job/mail <#>=<message>`:
_Mails opener with <message>_
* not implemented yet

#### `+job/merge <source>=<destination>`:
_Merge <source> into <destination>_
* not implemented yet

#### `+job/overdue`:
_List overdue jobs_
* not implemented yet

#### `+job/publish <#>=<comment>`:
_Publishes a job or <comment>_
* not implemented yet

#### `+job/query <players>/<title>=<query>`:
_Sends a query to <players>_
* not implemented yet

#### `+job/rename <#>=<name>`:
_Rename a job_
* not implemented yet

#### `+job/reports [<report>]`:
_Get a report_
* not implemented yet

#### `+job/search <pattern>`:
_Search jobs for <pattern>_
* not implemented yet

#### `+job/select <expression>`:
_List jobs matching <expression>_
* not implemented yet

#### `+job/set <#>=<status>`:
_Set progress status on a job_
* not implemented yet

#### `+job/sortby` \[alpha|date|priorty\]\[/asc|dec\]:
_Sets the character's sort method_

This command is coded to return the caller's sortby settings if nothing is input, otherwise it sets
the sort method and direction (defaults to descending) The sortby on a character determines the method of
sorting the various displays of the jobs commands output.  The following sort methods will be supported:

- Alpha - This sorts alphabetically by bucket
- Date - This sorts by date
- Priorty - This sorts by job priority

if /asc or /des is included it will prioritize the sort either ascending or descending.  Descending
is the default.
* not implemented yet

#### `+job/source <#>=<player list>`:
_Changes opened-by to <player list>_
* not implemented yet

#### `+job/summary <#>`:
_Views a job's header & SUMMARY_
* not implemented yet

#### `+job/sumset <#>/<set>=<value>`:
_Changes a job SUMMARY setting_
* not implemented yet

#### `+job/tag <#>`:
_Tags a job for you_
* not implemented yet

#### `+job/tag <#>=<player>`:
_Tags a job for <player>_
* not implemented yet

#### `+job/trans <#>=<bucket>`:
_Transfer (or undelete) a job_
* not implemented yet

#### `+job/unlock <#>`:
_Unlocks a job_
* not implemented yet

#### `+job/untag <#>`:
_Untags a job_
* not implemented yet

#### `+job/untag <#>=<player list>`:
_Untags a job for <player list>_
* not implemented yet

#### `+job/who <player>`:
_Lists jobs assigned to player_
* not implemented yet

#### Message
A Message is exactly that - an evennia [Msg](https://github.com/evennia/evennia/wiki/Communications#msg) object.
The only thing jobs does to messages is add a slight layer of handling to them to be able to format replies.

Messages use a unique hash as a msgid to associate replies with them.  

The following tags exist on messages (all under the category of jobs)
* "Job:JID" where the JID is a unique hex hash.
* "Reply:X" where X is either Root (a root level reply) or the parent message hash id
* "U" defines a 'new' or unread job. Once this job has been read by a recipient, it will remove the tag.

##### Commands
