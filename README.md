# StickThresholdBerth

[配布ZIPをダウンロード](./StickThresholdBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

**Tune digital stick action thresholds and circular analog movement together in Godot.**

A controller's diagonal input can yield a nonzero Input.get_vector even when all four InputMap actions are unpressed. Exactly at a directional deadzone, an action can be pressed with zero adjusted strength. Raising an action threshold also changes the default average circular deadzone. This offline tool plans the smallest weighted set of approved threshold/profile changes while meeting directional-press and radial-magnitude requirements. It exports a new runnable Godot 4.8 proof project rather than editing an existing game.

## Run
Python 3.10+ (standard library for the planner).

    python3 stick_threshold_berth.py examples/field-fine.json my-plan.json

READY means a feasible finite assignment exists. HOLD means none satisfies the given domains, locks, radial and action targets and explicit-profile budget. JSON shows before/after action pressed state, raw and adjusted action strength, effective circular deadzone, vector and magnitude, and pass/fail for each sample. Existing output is never overwritten.

Generate an actual Godot project (Godot 4.8 executable on PATH):

    python3 godot_export.py examples/field-fine.json my-plan.json my-proof

my-proof must not yet exist. The exporter recomputes the plan, writes a new project, runs the actual F5 entry point in headless mode, verifies all sample results and tests UI selection, and only writes the final six files after success. Open project.godot in Godot and press F5. The profile/phase/sample selectors let you compare actual injected synthetic input, not a simulated implementation of Godot. Orange vector is raw; teal is get_vector; shaded circle is its effective deadzone. Use the report and input settings as a guide for your own game; this does not alter it. Disconnect real controllers for deterministic proof use.

Prebuilt projects in examples/projects for all four READY examples. Actual measured state data is native-proof.json. The overview PDF is a data diagram, not an actual GPU screenshot.

## Input schema
Use six bundled examples as templates. Schema stick-threshold-berth-v1; name; actions; profiles; max_explicit.
- Exactly four actions in order left/right/up/down, representing one synthetic joypad (device 0) left-stick X−, X+, Y−, Y+. Each has id, old, choices (1–5 distinct allowed values including old), integer weight 1–20, locked Boolean. Old and choices are integer 1..15 in units 1/16; never 0 or 1 as physical thresholds. Locks retain old.
- 1–8 profiles each id, old, choices (1–5 incl old), weight, locked, samples. Here old/choices permit null = omit the circular deadzone argument, i.e. use −1/default average of the four current action deadzones, or integer 1..15 in units 1/16 = explicit argument. An explicit profile setting is for this call context, **does not change InputMap action deadzones**. max_explicit caps count of profiles using explicit values, including old explicit settings.
- Each profile has 1–64 samples with unique id, xy=[x,y] integer axes −16..16 (1/16). band=[lo,hi] inclusive movement magnitude in 1/64 units, 0..64. buttons exactly four strings left/right/up/down: keep (preserve baseline pressed Boolean), on, off, any. keep preserves the press condition only, not adjusted strength. The latter is reported so changes remain visible.
- Raw action magnitudes are directional projections. Press is raw>=action threshold (positive domain). Adjusted strength interpolates from zero above that threshold. Circular vector uses raw directional strengths, defaults to average of four deadzones, zero inside/on circle, saturates length at one, linearly remaps radius otherwise. Direction is unchanged for nonzero output. Report effective64 is the circular radius in 1/64 units; raw16 the action magnitude in 1/16.
- Objective (lexicographic): minimum total weights of changed action fields and profile arguments; number of changed fields; count of explicit profiles; sum of movement of the four action deadzones in integer ticks; action vector then profile vector input order (default sorts before explicit). Independent profiles combine via dynamic programming over explicit count for each global action vector. Exact magnitude feasibility uses squared integer comparisons, avoiding square-root tolerance in the planner. Native float verification uses 2e-6 tolerance; exact band boundaries represent the mathematical model, not a promise of bitwise Godot floats.

## Synthetic cases
- field-fine: drift (3,3) → zero; right at (4,0) desired OFF; right deadzone 4→5/16, default circle 16→17/64. Fine-control uses explicit 4/16 instead, retaining 5/16 nudge magnitude 1/12 and the 6,8 sample magnitude 1/2. Two failed sample constraints→0; two fields edited, weight 3. Fine nudge's adjusted right strength changes from 1/12 to zero but pressed stays ON and vector stays unchanged; this is intentional and disclosed.
- budget-hold: zero explicit profiles prevents satisfying both contexts with locked other directions.
- cheap-override: inexpensive explicit profile change (weight 1) suppresses diagonal drift.
- shared-adjust: zero explicit allowed, change shared left threshold (weight 3).
- boundary: pressed at exact raw threshold but zero adjusted strength/zero radial magnitude; diagonal raw can trigger movement while all actions unpressed; no change.
- full-hold: full axial stick cannot be made zero with all permitted deadzones below 1.

## Replay
    bash tests/verify_release.sh /tmp/stick-threshold-proof-new

Godot 4.8 and ReportLab required for full replay. See VERIFICATION.md.

## Limits and distinction
Steady-state single synthetic controller and one mapping per direction; no physical device sampling, calibration firmware, OS drivers, simultaneous keyboard/other controllers, remapping, hysteresis, just_pressed, release timing, trigger, movement acceleration, camera/gameplay feel, actual GPU screenshot or real device verification. Users must measure real controllers and choose their own sample bands. No arbitrary project modification or safety-critical control. This differs from KeyChordBerth (logical key/modifier conflict routes) and RangeBerth (PathFollow distance cues); this jointly tunes InputMap analog press thresholds and per-context circular argument. No novelty/patent claim. MIT.

Primary references: Godot [Input](https://docs.godotengine.org/en/latest/classes/class_input.html), [InputMap](https://docs.godotengine.org/en/latest/classes/class_inputmap.html), [controllers](https://docs.godotengine.org/en/latest/tutorials/inputs/controllers_gamepads_joysticks.html), [public input implementation](https://github.com/godotengine/godot/blob/master/core/input/input.cpp). Behavior directly checked in installed Godot 4.8. No network or paid API.
