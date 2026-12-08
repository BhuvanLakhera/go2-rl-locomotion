<h1 align="center">Go2 RL Locomotion</h1>
<p align="center"><strong>From proprioceptive locomotion to blind obstacle traversal</strong></p>
<p align="center">Bhuvan Lakhera · Research with Deepan Muthirayan</p>

<p align="center"><img src="media/hero/fixed-policy-stair-demonstration.gif" width="640" alt="Blind high-obstacle locomotion policy climbing stairs in simulation"></p>
<p align="center"><em>Simulation on stairs configured at 28 cm. Quantitative evaluation below uses 16–18 cm obstacles.</em></p>

[Project overview](https://bhuvanlakhera.github.io/projects/quadruped/index.html) · [Simulation terrain](#watch-the-policy-in-simulation) · [Physical tests](#on-the-physical-go2) · [Campus tour](#campus-field-demonstration) · [Recording archive](docs/media-gallery.md)

I built a staged reinforcement-learning pipeline to investigate how far a Unitree
Go2 can progress using proprioception alone. Starting with basic locomotion, I
worked through rough terrain, mixed locomotion tasks and higher obstacles. The
blind actor uses joint and body observations, velocity commands and motion history,
without a terrain-height map in its inputs.

My implementation spans Isaac Lab environments, PPO training, evaluation, policy
export and runtime integration. The work also includes physical robot experiments.
A later MuJoCo experiment highlighted another challenge: matching the exported
policy's outputs numerically was not enough to guarantee stable closed-loop
locomotion in a different physics simulator.

## The measured high-obstacle result

<img src="media/figures/historical-completion.png" width="900" alt="Historical 16–18 cm completions: Fixed-Mixture Policy 117/128, Adaptive-Frontier Policy 47/128, historical reference 1/128">

| Nominal simulation evaluation | Fixed-Mixture Policy | Adaptive-Frontier Policy | Pretrained Reference |
|---|---:|---:|---:|
| Combined 16–18 cm isolated steps / three-riser staircases | **117/128 · 91.4%** | 47/128 · 36.7% | 1/128 · 0.8% |
| Isolated 18 cm | **31/32** | 12/32 | 0/32 |
| Three-riser staircase 18 cm | **25/32** | 1/32 | 0/32 |

Fixed task sampling produced more complete climbs than the adaptive sampler I
tested. Both approaches received the same additional training budget, with one
training seed per approach and two evaluation seeds. An automated detector
scores supported traversal. The pretrained reference received no additional
training in this comparison. Task sampling changes what the robot practices
during training, not how the trained actor chooses actions. [Results and evaluation details](docs/results.md).

## How I developed the pipeline

| Stage | Engineering objective |
|---|---|
| **1 · Flat-ground locomotion** | Establish stable movement and velocity-command tracking |
| **2 · Rough-terrain adaptation** | Develop foot placement and body control on uneven surfaces |
| **3 · Generalist locomotion** | Combine terrain and stair tasks with ordinary movement commands |
| **4 · High-obstacle continuation** | Learn complete isolated-step and multi-riser traversal while retaining general locomotion |

Each stage posed a different problem. Moving near an obstacle was not enough;
the later evaluation needed to distinguish supported climbing from partial
footholds or a robot that simply remained upright. I also tracked ordinary
locomotion, so a climbing gain could be examined alongside changes in tracking,
action variation and effort proxies.

## Architecture and engineering

<img src="media/figures/conceptual-architecture.svg" width="960" alt="Proprioception, commands and temporal context feed a blind actor; a privileged critic supports PPO training">

The actor combines a 45-value current observation with 64 features encoded from
its 4,500-value history representation. A 109-input MLP with hidden widths
512/256/128 and ELU activations outputs 12 residual joint-position actions at a
nominal 50 Hz. During PPO training, an asymmetric critic receives privileged
information that the actor does not use at inference.

[Policy architecture and control interfaces](docs/architecture.md) explains the
observation components, history packing, action mapping, PPO configuration and
runtime interfaces. [Simulation chapter](https://bhuvanlakhera.github.io/projects/quadruped/simulation.html).

Runtime integration brought another set of problems: observation packing, history
order, joint mapping, action scaling and position-target control. My work with
Unitree SDK2 and CycloneDDS involved an older **48-observation controller stack**;
that interface is separate from the later history-conditioned high-obstacle
system. [Training and experiment details](docs/methodology.md).

## Watch the policy in simulation

Watch the trained blind locomotion policy on stairs, rough terrain, variable
friction and raised blocks. Click an animated preview to watch the full video.

<table>
<tr><td width="50%"><a href="media/recordings/rocky-stairs.mp4"><img src="media/rough/fixed-policy-rocky-trail.gif" width="440" alt="Blind high-obstacle locomotion policy on irregular rocky stairs"></a><br><strong>Rocky stairs</strong><br>Uneven treads, surface relief and changes of direction.</td><td width="50%"><a href="media/recordings/friction-tiles.mp4"><img src="media/rough/fixed-policy-friction-tiles.gif" width="440" alt="Blind high-obstacle locomotion policy crossing friction tiles"></a><br><strong>Friction variation</strong><br>Playback across a randomized friction-tile field.</td></tr>
<tr><td width="50%"><a href="media/recordings/separate-block-course.mp4"><img src="media/high-obstacle/separate-block-playback.gif" width="440" alt="Blind high-obstacle locomotion policy on separate raised blocks"></a><br><strong>Separate-block course</strong><br>Raised blocks with ground between obstacles.</td><td width="50%"><a href="https://github.com/BhuvanLakhera/go2-obstacle-learning-rl/blob/main/media/pretrained-reference-stair-attempt.mp4"><img src="media/high-obstacle/historical-reference-stair-attempt.gif" width="440" alt="Historical reference attempting stairs in simulation"></a><br><strong>Pretrained reference</strong><br>The pretrained policy attempting stairs.</td></tr>
</table>

[Watch the full 28 cm staircase simulation (1:51)](media/recordings/staircase-playback.mp4) · [Watch the 44-second excerpt on my portfolio](https://bhuvanlakhera.github.io/projects/quadruped/simulation.html#clip-staircase-playback).
These videos illustrate movement; they are not additional benchmark trials.
The reference video shows the pretrained policy, not the adaptive policy.

## On the physical Go2

I test locomotion on the physical Go2 to study foot placement, body motion and
changing contact conditions. These supervised experiments include raised blocks,
foam pads and reflective surfaces. The exact checkpoints are not established
for these recordings.

<table>
<tr><td width="50%"><a href="media/recordings/physical-block-take-2.mp4"><img src="media/previews/physical-block.gif" width="440" alt="Physical Go2 moving over a block with tether and handler visible"></a><br><strong>Block course</strong><br>Approaching and stepping onto a raised block.</td><td width="50%"><a href="media/recordings/foam-pad-sequence-2.mp4"><img src="media/hardware/physical-pad-course.gif" width="440" alt="Physical Go2 moving across foam pads in split-screen views"></a><br><strong>Foam-pad course</strong><br>Foot placement on pads that move and deform.</td></tr>
<tr><td width="50%"><a href="media/recordings/reflective-panel-take-2.mp4"><img src="media/previews/reflective-panel-take-2.gif" width="440" alt="Physical Go2 crossing a reflective panel with tether visible"></a><br><strong>Reflective panel</strong><br>Foot contact on a reflective surface.</td><td width="50%"><a href="media/recordings/behavior-after-support-loss.mp4"><img src="media/previews/support-loss.gif" width="440" alt="Physical Go2 continuing leg and body motion after losing support without self-righting"></a><br><strong>Behavior after loss of support</strong><br>Active leg/body motion; the sequence ends without self-righting.</td></tr>
</table>

### Campus field demonstration

[**Watch the Blind Policy Campus Tour (2:24)**](https://bhuvanlakhera.github.io/projects/quadruped/hardware.html#campus-tour) on my portfolio.
The edited field demonstration follows the Go2 across paved paths, grass, slopes,
uneven ground and a staircase labeled 17 cm in the video. Supervision and
tethering are visible; sections marked 2× are played at double speed.

[Explore the 14 archived recordings](docs/media-gallery.md), including repeated
block and panel approaches, longer foam-pad sequences and ordinary locomotion.

## What the experiments taught me

Giving a robot more practice on hard obstacles does not necessarily mean it has
learned to climb them. I measure complete traversals alongside ordinary walking.
In this study, fixed sampling improved obstacle completion overall but also
changed tracking error and action variation. That is why I measure new skills
and the skills a policy already has.

I investigate that question with **Deepan Muthirayan** in
[*Experience Allocation and Acquisition–Retention Trade-offs in Blind Quadruped
Obstacle Learning*](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl).
The report explains the training comparison, task allocation and the terrains
where adaptive sampling performed better. [Report v1.1.0](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl/releases/tag/v1.1.0) ·
[Citation](CITATION.cff).

## Open engineering challenges

The benchmark covers one training seed per approach in simulation. In a separate
transfer experiment, fixed-batch-1 CPU output comparisons passed, but MuJoCo
walking failed its body-height test. I am continuing to investigate transfer;
hardware safety and training lineage remain unresolved.
[Experimental scope and limitations](docs/limitations.md).
[Engineering case study: numerical parity and sim-to-sim transfer](docs/numerical-parity-and-sim-transfer.md).

## Engineering and code

I developed [Robot Policy Tools](https://github.com/BhuvanLakhera/robot-policy-tools)
to catch observation and action mismatches and calculate metrics from sampled
signals. It is a standalone project, separate from the original Go2 evaluation
pipeline.
Inspect its [source](https://github.com/BhuvanLakhera/robot-policy-tools/tree/main/src/robot_policy_tools),
[tests](https://github.com/BhuvanLakhera/robot-policy-tools/tree/main/tests),
[synthetic example](https://github.com/BhuvanLakhera/robot-policy-tools/blob/main/examples/synthetic.py)
and [automated tests and CI](https://github.com/BhuvanLakhera/robot-policy-tools/actions/workflows/cpu.yml).

For the obstacle-learning study, the
[analysis scripts](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl/tree/main/scripts)
and [figure renderer](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl/blob/main/scripts/render_figures.py)
are available in the companion research repository. Its
[reproduction guide](https://github.com/BhuvanLakhera/go2-obstacle-learning-rl/blob/main/docs/REPRODUCIBILITY.md)
explains CPU analysis and integrity checks. These scripts reproduce numerical
analysis and figures, not PPO training or the original physics experiments.

The trained policies, full training pipeline and hardware controller are not
included in this repository. [Media attribution and rights](docs/rights.md).
