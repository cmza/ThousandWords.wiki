#The ThousandWords Wiki
---

##Introduction
---

I'm using this Wiki to organize my basic ideas for a generative art package.  
It needs to  be:

*Attractive*
_This is a goal understood by most professional art packages - *aesthetics appeal to artists.*_

*Multimodal*
_Multiple Generators, Filters, Output Viewers, and dedicated Node Systems, all controllable via scripting_

*Scriptable using a command/query sytem*
_This is the syntax for the scripting system. I could use Roslyn (in fact it might be there underneath) but I feel a simpler syntax will enable accessibility for artists (a la Processing)._
If the scripting gives access to the entire API, there is no need for access to a compiled API.  I don't want someone to have to learn C# in order to write plugins for an art system.

*Generative*
_Using neural nets, genetic algorithms, genetic programming (in the script system), the system should create items within parameters set by the artist.  I say *items* and not *graphics* because any of the generative modules could create any of other other modules (generators, filters, viewers, mouse tools, pen tools, modules - e.g. a new generative module)

I'm going to add in a basic version 0.01a class diagram when I'm happy with it.