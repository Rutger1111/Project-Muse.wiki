# ### we hebben sprints van 2 weken# 
# GitHub Conventions:


# Code Conventions:
script names are always camelcase
script names are always what you want the script to do

make classes with the single responsibility principle in mind meaning that each class only has it's own responsibilities and if you need to add others you make a new class for that
keep your code as DRY as possible meaning don't repeat yourself

variables always private unless really can't be private

variables always pascalcase

always an underscore for private unless it is serialisable

bools always have a name for if it can do something
example private bool _canDoSomething;
2nd example private bool _isAbleToDoSomething;
[serialisefield] private bool canStillDoSomething;

functions are always camelcase

put as little code as possible in the start and update functions especially in the update ask yourself the question does this HAVE to be here or can it have it's own function


# Trello Conventions:
when you want to add a userstory pit it in the userstory wishlist in the product backlog then afterwards we all decide if we are gonna keep it or not

if we are gonna make a userstory we put it in the userstory list in the product backlog so we can estimate the points needed for it

if we are gonna make a userstory we move it from the product backlog to the userstory list in the MUSE board

when you find a bug in the game please put it in the bug list in the product backlog

