# ACL Troubleshooting – Tech Journal (GitHub Wiki Version)

This Wiki page documents the troubleshooting process I went through while configuring the STND-2 ACL on Router1 in Cisco Packet Tracer.
The main issue: I successfully got the VTY line checks to turn green, but STND-2 continued showing as incorrect in the assessment.

This page explains why, what I did, what went wrong, and what I learned.

Background

## The assignment required:

* Creating an ACL named STND-2

* Applying it correctly to the required interface

* Ensuring the VTY lines remain incorrect
(because the activity expects no access-class commands)

* Ensuring Packet Tracer’s autograder marks STND-2 as correct

Instead, I ended up making the VTY lines turn green, which was not supposed to happen.

## Issue Encountered
 ### The core problem:

Whenever I tried to fix the ACL, the VTY lines turned green, but STND-2 stayed red.

## This happened because:

I accidentally applied the ACL using:

`access-class STND-2 in`


This command applies ACLs to VTY lines, not router interfaces.
Packet Tracer then incorrectly assumed the VTY tasks were completed — even though those were meant to remain incorrect.

Meanwhile, the STND-2 ACL was:

Not applied to the correct interface, OR

Applied in the wrong direction (in/out), OR

Missing an exact statement expected by the grader, OR

Not named exactly “STND-2” (Packet Tracer is case-sensitive)

As a result, the VTY lines were graded correctly, but the ACL itself was not.

Troubleshooting Steps
1. Verified the ACL definition

Command used:

`show access-lists`


This confirmed whether STND-2 existed and what statements it contained.

2. Checked where the ACL was applied

Command:

show run | include access-group


This shows whether STND-2 is applied to an interface and in which direction.

3. Found the cause — ACL mistakenly applied to VTY

Command:

`show run | section line vty`


This revealed:

`access-class STND-2 in`


This is what caused VTY Lines 0–4 to turn green.

4. Removed incorrect VTY configuration

`line vty 0 4`

 `no access-class STND-2 in`


This returned the VTY checks to red, as the assignment expects.

## 5. Correctly applied STND-2 to the proper interface

Example:

`interface <correct-interface>`

`ip access-group STND-2 in`


(or "out" depending on the assignment)

After doing this, the STND-2 scoring item finally turned green.

## Final Result

After removing the VTY access-class and reapplying the ACL in the proper place:

* STND-2 turned green (Correct)

* VTY Lines remained red, which is correct for the assignment

* Packet Tracer awarded the point correctly

### Lessons Learned

* Packet Tracer’s autograder is extremely literal

* ACL direction (in/out) must match the rubric exactly

* ACL names must match perfectly, including case

* VTY access-class is not the same as interface ip access-group

* Applying ACLs in the wrong place can trick the autograder into scoring the wrong items

This assignment helped reinforce how routing equipment processes ACLs differently on interfaces vs VTY lines, and how Packet Tracer checks ACL configuration.