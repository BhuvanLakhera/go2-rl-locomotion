# Training progression and recording context

I developed the training workflow around four goals: flat-ground locomotion,
rough-terrain adaptation, mixed locomotion tasks and harder obstacle traversal.
The videos in this repository show the later high-obstacle policy.

The actor uses proprioception, motion history and velocity commands, while the
PPO critic has additional training information. In the obstacle-learning study, the research
question concerns the allocation of training experience and its effect on
acquisition and retention. The separate report documents the task bank, evaluation
rules and original numerical results.

## What the recordings show

The stair, rocky-trail, friction-tile and separate-block videos show the blind
high-obstacle policy trained with a fixed task mixture. See the [gallery](media-gallery.md)
for the different terrain settings.

I use the physical recordings to examine foot placement, body movement and
surface interaction. The tests are supervised, with tethers and handlers
visible. Exact checkpoints, commands, assistance and split-screen timing are
not established.

The staircase video uses a scene configured at 28 cm. The quantitative
climbing benchmark scores the 16–18 cm layouts; no scored benchmark is
available here for the 28 cm scene.

## Historical lineage and editing

The recovered July 8 fresh-training recipe is not an exact reproduction of the
historical July 16 generalist checkpoint. The obstacle-learning comparison uses its own documented starting policy.

Archived clips and GIF excerpts retain their original timeline speed. The portfolio also offers a 44-second excerpt from the full staircase recording and a separate edited campus tour with labeled 2× sections. [Recording gallery](media-gallery.md). Frame sampling,
resizing and GIF delay rounding are documented; there is no invented motion or
interpolation. A loop restarts at its beginning. Already split-screen originals
remain labeled as such, and selected clips do not summarize every attempt.

[Original benchmark](results.md) · [Detailed limitations](limitations.md) ·
[Media attribution](rights.md) · [Experimental provenance](experimental-provenance.md).
