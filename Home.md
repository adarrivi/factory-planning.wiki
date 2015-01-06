The goal of this project is to create a program to find a good approximation to the best planning for the workers in a factory, given certain rules and preferences.


## Problem description
Given a factory with multiple workers and production lines, try organize the shifts and holidays as good as possible.
Each working line require different skills, so the workers are specialized in some of them, being unable to work in others.
There are only two working shifts per day: Early and Late (I know, 12h are a bit draconian...)

To consider a planning correct, some correctness rules must be followed:
* All workers must have 4 holidays
* Workers can be assigned only to the production lines they know

Also there are some other satisfaction rules that will add, or remove, points to the total score
* Do not work more than 3 consecutive Late shifts
* All production line shifts must be covered
* Three or more holidays in a row are much appreciated
* Etc...

And finally: preferences everywhere! Some workers prefer to do some Early shifts, get some holidays here and there... For each of these preferences met, we will also add extra points to the final score.

## Basic Architecture
### Package Structure
The project basic package structure is:
* auditor: This package contains the entities that apply correctness/satisfaction rules (auditors) to a given planning, stating if it is correct and its score. It is divided in correctness (mandatory rules) and satisfaction (add/remove points to the global score).
* planning: All the objects that define the model (planning, shifts, workers, days...) are here.
* problem: Contains the objects that define the properties of a planning problem (number of days, preferred days, worker skills, etc...)
* view: Has the visual representation of the planning, so we can see some colors and movement going on...

### Relationships
The way the different parts interact between them is pretty simple:


