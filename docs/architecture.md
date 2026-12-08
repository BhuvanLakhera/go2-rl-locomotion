# Policy architecture and control interfaces

The Unitree Go2 learns to move using body and joint feedback rather than a
terrain-height map. The actor combines its current observation with an encoded
history of recent motion, then predicts residual joint-position commands.
During training, an asymmetric critic receives additional simulator information
to estimate return.

![Blind actor and training-only privileged critic](../media/figures/conceptual-architecture.svg)

## Actor: current observation and temporal context

The actor interface below is shared by the two continuations in the
high-obstacle study. The pretrained reference supplied their initial weights.

| Current observation component | Values |
|---|---:|
| Body angular velocity | 3 |
| Projected gravity | 3 |
| Velocity command | 3 |
| Joint-position residuals | 12 |
| Joint velocities | 12 |
| Previous actions | 12 |
| **Total** | **45** |

The saved history contains 4,500 values (100 frames × 45 values), corresponding
to a nominal two seconds of samples at 50 Hz. A learned temporal encoder reduces
this representation to 64 features. These are concatenated with the current
45-value observation, giving the actor MLP 109 inputs.

```mermaid
flowchart TD
    A["Current observation: 45"] --> C["Concatenate: 109"]
    H["Saved history: 4,500 values"] --> E["Temporal encoder: 64 features"]
    E --> C
    C --> L1["Linear: 109 → 512 · ELU"]
    L1 --> L2["Linear: 512 → 256 · ELU"]
    L2 --> L3["Linear: 256 → 128 · ELU"]
    L3 --> O["Output: 12 residual actions"]
    O --> T["Joint-position targets"]
    T --> P["Robot dynamics and feedback"]
    P --> A
    P --> H
```

The history representation uses the original term-major packing and direct
reshape convention. The 100 × 45 count describes the saved representation;
it does not establish that the encoder's internal axis is a chronological
sequence of complete frames. A runtime must reproduce the original packing
rather than assume any arrangement with the same tensor shape is equivalent.

## From policy output to motion

The actor produces one residual action per joint. The controller converts these
outputs into joint-position targets relative to the configured default pose:

```text
q_target[i] = q_default[i] + 0.25 * action[i]
```

The joint ordering, default pose and control conventions must match those used
during training. The nominal simulation settings in the published study are:

| Parameter | Value |
|---|---:|
| Physics step | 0.005 s |
| Control decimation | 4 |
| Control period | 0.020 s (50 Hz) |
| Position-control proportional gain | 25 |
| Position-control derivative gain | 0.5 |
| Torque/saturation setting | 23.5 N·m |
| Joint velocity limit | 30 rad/s |
| Actor and critic observation normalization | Disabled |

These are simulation configuration values, not a physical robot deployment
recipe.

## Asymmetric PPO training

The critic has access to privileged simulation information in three additional
groups of 3, 27 and 187 values. These inputs help estimate return during PPO
training; the actor does not require them to select actions. The high-obstacle
comparison keeps the actor and critic tensor schemas unchanged between the two
training arms.

I developed the Isaac Lab workflow across flat-ground locomotion, rough terrain,
generalist tasks and high-obstacle continuation. For the obstacle-learning
comparison, both arms started from the same complete pretrained weights with
fresh Adam optimizers, the same reward and a bank of 23 training tasks.

| Training setting | Both continuation arms |
|---|---:|
| Parallel environments | 4,096 |
| Steps per environment per update | 32 |
| PPO updates | 1,000 |
| Environment transitions | 131,072,000 |
| Initial learning rate | 0.0001 |
| PPO epochs / minibatches | 5 / 4 |
| PPO clipping | 0.2 |
| Discount / GAE lambda | 0.99 / 0.95 |

The intervention changes the allocation of practice across tasks, not the
actor architecture or its inference-time inputs. I score complete climbs using
the automated traversal detector and measure ordinary locomotion alongside
obstacle acquisition.

[Experimental results](results.md) · [Technical report, Section 2](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl/blob/v1.1.0/TECHNICAL_REPORT.md#2-system-and-methods) · [Policy identities](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl/blob/v1.1.0/docs/POLICY_IDENTITY_MAPPING.md)

## Export and controller integration

A runtime must reproduce more than the network's input shape. I check the
interfaces that connect policy inference to the feedback loop:

| Boundary | What must agree |
|---|---|
| Observation construction | Feature order, joint identities, units, reference frames and commands |
| Temporal context | History packing, update timing and previous-action feedback |
| Inference | Export format, backend, batching and numerical tolerance |
| Joint targets | Residual scale, default pose, joint mapping and control timing |
| Closed-loop behavior | Dynamics, contacts and feedback under a defined test |

My earlier work with Unitree SDK2 and CycloneDDS used a distinct
48-observation controller stack. It should not be treated as the physical
implementation of the later history-conditioned policy.

Fixed-batch-1 CPU output parity passed in a later experiment, but nominal
MuJoCo walking did not pass its body-height test.
[Read the transfer investigation](numerical-parity-and-sim-transfer.md).

## Explore the system

[Simulation and policy development](https://bhuvanlakhera.github.io/projects/quadruped/simulation.html) ·
[Deployment engineering](https://bhuvanlakhera.github.io/projects/quadruped/deployment.html) ·
[Evaluation and transfer limitations](limitations.md)

The configuration summarized here comes from the released technical report
(v1.1.0, Section 2). It describes the public system interface, not the full
private encoder implementation, trained weights or executable controller.
