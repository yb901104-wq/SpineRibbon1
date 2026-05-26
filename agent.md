# SpineRibbon Agent Notes

## Project Summary

This project is a single-file browser tool for previewing and baking ribbon-like secondary motion into Spine JSON animation data.

Main file:

- `spine_ribbon.html`

Supporting notes:

- `代码审核报告.md`

The app imports a Spine JSON file, lets the user select continuous child bone chains as ribbon groups, simulates secondary motion, previews original vs simulated bones on canvas, and exports the modified JSON.

## Current Solver Direction

The ribbon solver is moving toward an animator-facing control model rather than exposing raw physics implementation details.

The current core idea:

- Each ribbon bone stores an `angleOffset` and angular velocity.
- The rest pose / original animated pose is the return center, treated as `0` degrees local offset.
- Parent movement and generated target offset act as drive force.
- The spring pulls the bone back toward the original pose, not toward a moving LookAt target.
- Child bones can receive delayed and scaled parent drive to create chain wave motion.

This is intended to support behavior like:

```text
-30 degrees -> +20 degrees -> -10 degrees -> 0 degrees
```

where the oscillation decays around the original pose.

## Basic Animator Parameters

The basic panel is currently organized around six animator-facing controls:

1. `摆幅`
   - Controls the main drive force from parent motion into the ribbon.
   - Larger values create a larger first swing.

2. `峰值时间`
   - Controls the phase of the first opposite swing peak relative to the parent motion.
   - Positive values delay the peak; negative values make it earlier.

3. `传递倍率`
   - Controls how swing amplitude transfers down the chain.
   - Below `100%` reduces amplitude per child bone.
   - Above `100%` amplifies toward the tail.

4. `摆动周期`
   - Controls pendulum cycle length in frames.
   - Larger values swing more slowly.

5. `帧偏移`
   - Controls child bone follow delay in frames.
   - This mirrors the animator concept of frame offset in Spine workflows.

6. `衰减`
   - Controls how quickly oscillation amplitude dies out over repeated swings.

Wind, gravity, mix, solve FPS, and export keyframe spacing remain as advanced or technical controls.

## Important Implementation Notes

- Keep the spring return center anchored to local offset `0`.
- Do not make the spring chase the dynamic `diff` target directly; `diff` should act as drive input.
- Avoid double-amplifying a parameter by using it both to increase `diff` and again to increase drive gain.
- `传递倍率` should affect per-depth drive strength and parent-drive propagation.
- `帧偏移` should be frame-based, not millisecond-based, because the target users think in animation frames.
- `衰减` should control angular velocity damping.

## Known Risks / Follow-Up Work

- The `峰值时间` negative direction currently uses a simple trend prediction. This may need better lookahead sampling later.
- Advanced controls are not fully reorganized yet.
- Gravity and wind still operate through target endpoint offsets, not true torque.
- The solver should be tested against real Spine files because synthetic tests only validate broad behavior.
- Browser verification may be blocked in the Codex in-app browser for local files or localhost; Node-based syntax and synthetic solver checks have been used instead.

## Recent Git Milestones

- `0b88d50` - improved export safety and parameter ranges.
- `f11d539` - added anchored ribbon spring controls.

