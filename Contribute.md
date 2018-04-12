# The Code Contributor's Manifesto 
<sup>_(Queue the scary music, Dave)_</sup>

So, you have decided to take the plunge.  You're going to contribute to Pegasus Project.  You have never contributed before or the only thing you've done is maybe suggest a typo fix before.  You're new to github and new to this whole 'Working on a Project' bit.  That's okay.  So am I.  We'll do this thing together.  First, what we're going to do is follow a series of carefully crafted steps(read: listed and modified as we refine the process) to get you set up and working on a project.

_*Note:* This is code specific, so if you're not interested in that or if you already have an IDE set up you can skip this part. Non-code contribution documentation will come, your patience will be rewarded ;) ~Tal_

### So that's what IDE stands for
You've got python installed or are [getting it installed](https://www.ics.uci.edu/~pattis/common/handouts/pythoneclipsejava/python.html). You've been using notepad++ or vim or whatever your favorite text editor is...but it's time to step up your game.  You need to set up your [development environment](http://docs.python-guide.org/en/latest/dev/env/). I happen to use PyCharm and can recommend it.  If you're comfortable with something else, that's great to.  Pick one that fits you - try several out to see which one you like if you need to, but find one that you're willing to use long enough to start learning it.  Write a couple of simple scripts in it so you learn what kinds of features it has. The IDE (Integrated Development Environment) will be what you use every time you sit down to program.  As you will find out, writing code is about more than just knowing how to write an if/else or a loop.  Your IDE will end up helping you in ways you can't even imagine right now, from automatically deploying changes to a testbed server to pushing commits out to git, cloning repos, etc.  

---

### Get the fork outta here
Never worked with git before?  Congratulations, you're about to.  Go through a [git](https://try.github.io/levels/1/challenges/1) [tutorial](https://learngitbranching.js.org/) [or](https://git-scm.com/docs/gittutorial) [two](https://www.atlassian.com/git/tutorials/learn-git-with-bitbucket-cloud), maybe even [download a cheatsheet](https://www.atlassian.com/dam/jcr:8132028b-024f-4b6b-953e-e68fcce0c5fa/atlassian-git-cheatsheet.pdf).  The point here is not to get you creating your own project (though you can if you like!), it's to learn the git tools.  Once you understand what the tools are doing, any IDE that integrates (kinda in the name, eh?) git tools into it, you'll be able to understand what it's talking about between pushes, pulls, commits, branches and all that other fun stuff I don't even understand completely yet ;).  Don't feel bad about not knowing everything - you'll learn as you go.  Once you learn how to function on git, [fork](https://blog.scottlowe.org/2015/01/27/using-fork-branch-git-workflow/) the [repo](https://github.com/taladan/Pegasus.git).

---

### Computer, open communications channel
It's important to be able to communicate with your collaborators, to have a centralized place to ask questions, to bounce ideas off of other people, to bitch about your work day or even just to have a laugh with like minded people who understand what it means to constantly fail your unittests.  You have our sympathy...and also a forum on which to communicate.  Check out the IRC channel #pegasus-project on [freenode](https://webchat.freenode.net/).  If no one is chatting, hang out - some of us have day jobs, others of us may be AFK, but we're there, we'll see your questions and we'll be able to chat back and forth about stuff.  This is also going to be where I mainly communicate with those most heavily developing on the project.  Also join up the #evennia channel while you're there - it's the official help line for the Evennia code base and the folks over there are friendly _*and*_ helpful.

---

### So...Evennia?
>Evennia is an open-source library and toolkit for building multi-player online text games (MUD, MUX, MUSH, MUCK and other MU*). You easily design your entire game using normal Python modules. Apart from supporting traditional clients, Evennia comes with both a game web-client and a web-server out of the box.
>
><sup>-- _[Evennia.com](http://evennia.com)_</sup>

Instead of writing our own portal and web server and all that, we've have access to an actively developing codebase that can meet our needs.  The first things we're going to be developing is a system of open source tools that work on the Evennia platform to facilitate the abilities of game administrators to manipulate items and objects in a text based virtual world to provide the ability for users to log in and enjoy those worlds/environments.  We're not worried about the creation of a world itself right now - that will come later.  Right now we're just focusing on one thing:  Providing a platform of tools and utilities that follow a set of code standards that integrates well as a system or can be broken out into different segments and used piecemeal if folks want.  OOP is a thing and you will want to hone your class skills.  Don't be scared, read the [documentation](https://github.com/evennia/evennia/wiki), work through their tutorials and you'll begin to understand.  Ask questions.  Ask lots of questions.  Bone up on your Google-Fu, cause you're going to need it brothers and sisters.

---

### Hey, I got a unit you can test
You need to understand something.  You have _*GOT*_ to test your code.  It's not optional.  Each bit of code that goes into the project needs to have proper tests written for them.  It's hard to wrap your head around unit testing at first, but when you do, I swear to you that it will make you a better programmer.  Write your tests as you code - or even as you're planning your code, writing tests can help you nail down how to pass data back and forth, how to get expected results and how to avoid common pitfalls.  If you return a tuple instead of a list when you need to mutate the object, you're gonna have a Bad Time(TM).  Unit testing will help with this, and Evennia has done a lot of the heavy lifting for you.  They've documented that heavy lifting [here](https://github.com/evennia/evennia/wiki/Unit-Testing).

---

### Exactly how many units did you order?
I know, this is another step on testing.  But really, can I stress any harder how important it is we get our stuff testing properly so bugs are easier to track down?  You don't want to have to start re-working 1000+ lines of code just because you failed to write some unittests while you were planning.  So, [read up](http://docs.python-guide.org/en/latest/writing/tests/) on python unit testing.  It's worth it.

---

### What the hell.  You promised me code.
Did you know that most folks don't realize that writing software of any sort is actually not all writing code?  It's true.  A lot of it is reading documentation and other people's code first so you can understand exactly what's going on with something.  Diving in headfirst without looking is recommended for neither alligator pits or coding projects.  You need to know _how_ to write your code so that other people can read it.  You're not writing this code for yourself, you're writing it to be read and understood by others, so you need to know what guidelines to follow so your fellow collaborators can read what you're doing and help you.  Conventions, like namespaces, are one honking good idea.  So, [read PEP8](https://www.python.org/dev/peps/pep-0008/).  You'll be glad you did when people are willing to read you code and able to help you out.

---

### Okay, so you were serious about that reading comment
Does this look like a game son?  Actually...yeah, you got me there, it is a game. But, the reading is for real.  You need to know how to comment your code.  Here's the thing, your code may be beautiful, and it may be so well written as it looks to you as if it's completely self-commenting.  However, you need to understand that...you're wrong.  I'm not saying that to hurt your feelings, but here's the crux of the matter:  Evennia uses docstrings to format as help files.  Also docstrings and code comments are there to help you and others understand exactly what's going on with your code.  If you comment poorly or not at all, your contributions will not be merged into origin and eventually master.  Comments are the stuff of documentation and [PEP257](https://www.python.org/dev/peps/pep-0257/) is your bible.  

---

### My eyes are bleeding at this point
You're almost done, ya big baby.  So, you've made it this far.  You have an IDE set up.  You have a cup of coffee in your hand.  Your pycharm is set up with Ideavim emulation and your code fork is all cloned, indexed and ready to go.  It's time to write some code, yeah?  Wrong.  You need to (continuously) brush up on the [Pegasus Style Conventions](https://github.com/taladan/Pegasus/wiki/PSC----Pegasus-Style-Convention).  This short-ish document holds the ever-growing conventions/guidelines that we're going to be using that are project specific.  If PEP257 is your bible, the PSC is your Matthew, Mark, Luke, and John.  It's a southern thing, don't worry.  The snakes don't come out until much later in the ceremony.  Seriously though, read up on the document.  If you see something out of place or that doesn't make sense, ASK.  No one is going to get mad at you for asking.

---

### You know what, at this point just forget it, where's the door?
Actually, that's pretty much it.  You're now ready to [pick a system](https://github.com/taladan/Pegasus/tree/origin/world) and start contributing, or browse [the issues](https://github.com/taladan/Pegasus/issues) and see if there's something you're comfortable helping with.  If you're stumped for ideas, jump on the IRC channel and ask what stuff needs to be done.  Also, Taladan keeps a [running list](https://taladan.github.io/todo.html) of the stuff he's working on if you're interested.


---

#### Code contributions TLDR;
Prelims: Get a github account, star/follow the pegasus project

1. Get an ide
2. Fork the repo
3. Join the [irc](https://webchat.freenode.net/)
4. Work through the [Evennia documentation](https://github.com/evennia/evennia/wiki)
5. Read [unit testing Evennia](https://github.com/evennia/evennia/wiki/Unit-Testing)
6. Read [unit testing](http://docs.python-guide.org/en/latest/writing/tests/)
7. Read [PEP8](https://www.python.org/dev/peps/pep-0008/)
8. Read [PEP257](https://www.python.org/dev/peps/pep-0257/)
9. Read [Pegasus Style Conventions](https://github.com/taladan/Pegasus/wiki/PSC----Pegasus-Style-Convention)
10. Start looking for problems to solve, or pick a system that interests you and start contributing!
