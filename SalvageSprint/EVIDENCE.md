# Week 1 evidence

Keep this short. Bullet points, a small table and one diagram or code trace are enough. This is your checkpoint record, not an extra report. Replace the prompts as you work.

Name: Krister Chahine
Exact Unity version: 6000.3.26f1
Checkpoint commit / repository: https://github.com/FiskenXD/AISS
Current stage and anything unfinished: ?

## Initial prediction

Three observations the rival needs, including one it might not have: 
- it needs to know where the yellow cubes are 
- then it needs to check whether it can reach the yellow cube
- maybe being able to scan the map if it can avoid picking up an item that its enemy is going for to save time

Seeing a pickup across a gap proves / does not prove reachability because:
- it needs to make sure it can reach it by a straight line, so detecting the yellow box isn't enough


One question about NPC behaviour:
- what if there are no yellow cubes

## One complete trace

Rule (DecisionPolicy.cs, IsEligible, used in Infer):

return candidate.Available
    && (candidate.Visible || candidate.Remembered)
    && !candidate.Blocked;

F4:
* [observation] PickupSensor.Capture: visible 1, memory 0, cargo false
* [facts] DecisionPolicy.Infer: usableTarget true, needsdelivery false
* [decision] DecisionPolicy.Choose: collect target 1, "nearest eligible known pickup"
* [movement] RivalBrain.Update > Navigator.Request: travel pending > moving
* [feedback] pickup collected > cargo true > next decision deliver > "cargo held: return to depot"
* the hidden yellow cube behind the wall was ignored
* collect > cargo picked up > deliver > delivered > collect/explore

## Scenario record

* Normal loop and restart
predicted: collects, then delivers
observed: F2: rival reached 5/5 at 97 s > "RIVAL WINS" > play again restarts the match

* Carrying cargo
predicted: it will deliver before anything
observed: F3: cargo true > "cargo held: return to depot" > after delivery (RIVAL 1/5)

* Hidden / remembered pickup
predicted: ignores hidden cube, takes visible one
observed: F4: visible 1, memory 0, collect target 1. hidden cube ignored

* Target taken
predicted: picks another target
observed: F5: collect target 0 > taken > switched to target 1 > "retain current eligible target" > deliver

explore > collect > deliver > collect or explore (collect > new collect or explore if target taken)

* Unreachable target
predicted: freezes or starts moving randomly
observed: F6: route failed for pickup 0 (blocked 6 s) > switched to target 1 > deliver > only unreachable cube left > explore (circles survey points)

* No usable pickup
predicted: explores and it wont crash
observed: F7: visible 0 > Explore > "no eligible known pickup: visit the next survey point" > ran until timer 0 > it became a draw, and no crash

Supplied test result, with any added tests identified:
* tests: 22/22 editmode pass

Live walkthrough checked by / recording link if used:
not used

## One correction and one independent check

The original weakness and why it happened:
- the rival chased hidden pickups it had never seen, because the code only checked available and distance.

What I changed and why it addresses the cause:
- my file already had the reference

My counterexample or experiment: prediction, observed result, and one limitation:

prediction: after the cooldown the rival retries pickup 0
observed: blocked went back to 0, but it kept exploring (visible 0)
limitation: cooldown only allows a retry, it doesn't prove the route works

## Collaboration and help

People I discussed or playtested with:
- I did this independently

Code, sources or substantive tools/AI assistance I used, and how I verified them:
- claude (AI) for unity setup and simplifying instructions

If unfinished: what works, exact reproduction steps, and the help I need:
- Everything's done