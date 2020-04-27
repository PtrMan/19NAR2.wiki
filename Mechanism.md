# Origin
Documentation of the technological origins of the used mechanisms.
# Procedural
## Storage
Sentences are stored in "procedural nodes". Nodes were first implemented in ALANN.

## Decision making
TODO
## Forward-Planner
Forward planning is done similar to OpenNARS by considering current event(s) and trying to combine them with impl seq
> a. :|:
> <(a &/ ^x) =/> z>.
where z must be a goal which is "hit".

## Backward-Planner
The backward planner is heavily inspired by AERA and is using NAL as described by Dr. Pei Wang
* goals are stored explicit in a table "goal table" and can get "hit"
* take goal from table and try to derive new goal(s) with impl seq
