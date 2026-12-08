# When numerical policy parity wasn't enough

## The engineering problem

I wanted to carry a learned blind Go2 policy from its training workflow into a
separate simulation runtime. Exporting the actor was one part of that work. A
second part was ensuring that the receiving system constructed observations,
maintained history and applied joint targets consistently. A policy can produce
the expected numbers for a supplied tensor while the complete control loop still
behaves poorly.

I investigated this with the blind high-obstacle policy in MuJoCo. The initial
numerical comparison failed across batch sizes, a later fixed-batch-1 comparison
passed, and the closed-loop walking test failed.

## What numerical parity established

The first parity protocol compared native PyTorch actor outputs with the exported
TorchScript bundle. Across its 210 cases, matched-batch native/export error was
zero. However, its cross-batch comparison reached an absolute discrepancy of
1.1444091796875e-5, localized to `FR_calf_joint`. That exceeded the predefined 1e-5
tolerance, so **V1 failed**.

The V2 test compared outputs on CPU with a fixed batch size of one. It passed.
This establishes numerical agreement for that input and backend profile;
variable-batch inference and closed-loop behavior still require separate tests.

## What remained outside the numerical test

The tensor presented to an actor is produced by a runtime. Its meaning depends
on joint ordering, body-frame conventions, command interpretation, previous-action
feedback and the timing and ordering of history updates. After inference, action
scaling, default joint positions and the position-control interface determine
what reaches the simulated robot. Physics and contact dynamics then influence
the next observation.

When transfer fails, each of these interfaces is a candidate for investigation.
The observed failure does not identify which one is responsible.

## The bounded MuJoCo test

In the R2 MuJoCo walking test, the scene compiled and the model setup checks
passed. The policy then ran in the feedback loop until the robot's root height
fell below the predefined minimum.

| R2 walking test | Value |
|---|---:|
| Simulated time at failure | 9.035 s |
| Completed control intervals | 451 |
| Policy-call attempts | 452 |
| Physics rows | 1,807 |
| Root height at failure | 0.179808457 m |
| Minimum root height | 0.18 m |

The robot fell below the height threshold, so **MuJoCo R2 failed** despite the
successful setup checks.

## Reading the failure without inventing a cause

Reviewing the recorded run, I found height oscillations, worsening posture and
substantial heading drift. The cause remains unresolved; the review did not
include new experiments or a controlled comparison of possible causes.

I treat model export, runtime input construction and the closed-loop test as
separate engineering problems. This makes it easier to identify what works and
where further diagnosis is needed.

## What I learned

**Matching model outputs does not guarantee stable movement in another
simulator.** My transfer work now needs to explain the feedback-loop failure,
not repeat a numerical test that already passed under its defined conditions.

[Full results and limitations](limitations.md#retained-negative-results).
The [architecture overview](architecture.md) explains the policy and runtime
interfaces. Hardware deployment remains unqualified. **approved_for_actuation: false**.
