# How the locomotion system is organized

![Blind actor and training-only privileged critic](../media/figures/conceptual-architecture.svg)

## Learning to act without a terrain map

The actor receives proprioceptive observations and velocity commands. Recent
motion history lets the actor respond to changes in the body and joints without
a terrain-height map.
During PPO training, a separate critic uses privileged information to learn value
estimates. Those inputs are not added to the actor's deployed sensors.

## Building the training and evaluation workflow

I developed the Isaac Lab workflow across flat-ground locomotion, rough terrain,
generalist tasks and high-obstacle continuation. In the obstacle-learning study, I changed how training tasks were sampled and
measured climbing and ordinary locomotion together. See the
[methods and numerical comparison](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl).

I score a climb only when the traversal detector confirms supported completion.
A front-foot placement alone is insufficient. I also track velocity error,
resets and motion-related metrics to understand changes in walking.

## Export and controller interfaces

To use an exported policy in a new runtime, its observations, history, joint
order, action scales and default joint positions must match the training setup.
Numerical parity checks model outputs for identical inputs. Stable movement also
depends on how the runtime builds those inputs and interacts with the physics.

I worked on joint mapping and position-target interfaces with Unitree SDK2 and
CycloneDDS. The earlier 48-observation deployment stack and the later temporal
high-obstacle policy interface are distinct systems. Their results should not be
interchanged. See [runtime and safety limitations](limitations.md).
