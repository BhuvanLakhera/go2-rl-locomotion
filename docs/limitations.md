# Evaluation, transfer and safety limitations

## Simulation, hardware and benchmark scope

The fixed-sampling policy completed 117/128 nominal simulated trials, scored by
the traversal detector. Each approach used one training seed and two evaluation
seeds. More independent training runs are needed to estimate reliability. The
pretrained reference received no additional training in this comparison.

The 28 cm staircase is a configured simulation demonstration, not a measured
success rate. The physical recordings are supervised demonstrations. Exact
checkpoints, commands, assistance and synchronization between split-screen
views are unavailable. The 15.5 cm label for the block course is not a calibrated
height measurement.

<a id="retained-negative-results"></a>

## Export and simulator-transfer results

**Export parity V1 failed.** Across 210 cases, matched-batch native/export error
was zero, but the cross-batch discrepancy reached 1.1444091796875e-5 at
FR_calf_joint, above the predefined 1e-5 tolerance.

**Export parity V2 passed for fixed batch size 1 on CPU.** It establishes output
agreement for that profile, rather than variable-batch inference, simulator
observation correctness or hardware safety.

**MuJoCo R2 walking failed.** Scene compilation and setup checks passed. The policy
ran for 9.035 simulated seconds, with 451 completed control intervals, 452 policy
calls attempted and 1,807 physics rows. Root height reached 0.179808457 m, below
the 0.18 m threshold. The robot showed height oscillations, deteriorating posture
and heading drift. The cause remains unresolved. This diagnosis uses the recorded
run; an earlier MuJoCo recording corresponds to a different experiment.

## Reproduction, disclosure and safety

The recovered July 8 training recipe does not reproduce the July 16 generalist
checkpoint. This repository provides the engineering explanation, results and
videos. Trained weights, training source, private logs, robot assets and the
executable controller are not included.

Hardware safety and independent emergency stopping have not been qualified.
No robot-command transport or executable controller is included.
**approved_for_actuation: false.**

The results are from the existing experiments; the repository preparation did
not introduce new training, inference, simulation or hardware tests.
