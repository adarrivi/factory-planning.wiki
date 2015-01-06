The goal of this project is to create a program to find a good approximation to the best schedule for the workers in a factory, given certain rules and preferences.


## Problem description
Given a factory with multiple workers and production lines, try organize the shifts and holidays as good as possible.
Each working line require different skills, so the workers are specialized in some of them, being unable to work in others.
There are only two working shifts per day: Early and Late (I know, 12h are a bit draconian...)

To consider a schedule correct, some correctness rules must be followed:
* All workers must have 4 holidays
* Workers can be assigned only to the production lines they know

Also there are some other satisfaction rules that will add, or remove, points to the total score
* Do not work more than 3 consecutive Late shifts
* All production line shifts must be covered
* Three or more holidays in a row are much appreciated
* Etc...

And finally: preferences everywhere! Some workers prefer to do some Early shifts, get some holidays here and there... For each of these preferences met, we will also add extra points to the final score.

## Basic Architecture

