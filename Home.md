# we hebben sprints van 2 weken
# GitHub Conventions:
when making a feature branch you call it feature/(then the name of the branch)

when you want to merch something to develop you first make a pull request then when it's reviewed it can be merged to develop

# Code Conventions:
script names are always PascalCase

script names are always what you want the script to do

make classes with the single responsibility principle in mind meaning that each class only has it's own responsibilities and if you need to add others you make a new class for that

keep your code as DRY as possible meaning don't repeat yourself

variables always private unless really can't be private

variables always camalCase

always an underscore for private unless it is serialisable

bools always have a name for if it can do something
example private bool _canDoSomething;
2nd example private bool _isAbleToDoSomething;
[serialisefield] private bool canStillDoSomething;

functions are always PascalCase

put as little code as possible in the start and update functions especially in the update ask yourself the question does this HAVE to be here or can it have it's own function

use var if you want to make a new variable inside a function

# Trello Conventions:
when you want to add a userstory pit it in the userstory wishlist in the product backlog then afterwards we all decide if we are gonna keep it or not

if we are gonna make a userstory we put it in the userstory list in the product backlog so we can estimate the points needed for it

if we are gonna make a userstory we move it from the product backlog to the userstory list in the MUSE board

when you find a bug in the game please put it in the bug list in the product backlog

wanneer iemand een userstory wilt beginnen maakt diegene eerst de todo's en daarna kan die gene beginnen met de todo's

als een userstory af is gaan de to do's naar ready for review en doe je een ready for review label aan de userstory

als een userstory gereviewd is en is gemerged gaan de todo's naar sprint becklog niet de userstory die blijft in de lijst

bij elke sprint review gaan we over alle userstories en kijken we welke naar done gesleept kunnen worden