# AI Filmmaking Protocol

**Purpose:** Turn a shot brief into a reviewed AI-generated take that can be handed to an editor.

**When to run:** A shot needs to be generated or an existing take needs a focused revision.

**Inputs:** The story beat, required framing and duration, adjacent shots when relevant, available references, and any dialogue or sound requirements.

**Output:** A shot package with the brief, reference assignments, prompt, model and settings, take links or IDs, and a review decision.

**Skills called:** none

**Version:** 0.1 draft

## 1. Define the shot

Describe what the audience should see or hear and when. State the camera position, frame, aspect ratio, duration, and what should be visible on the last frame. Identify what must match the adjacent shot, such as screen direction, wardrobe, prop position, or sound perspective.

If the shot depends on a reveal, state what is in front of what from the lens. For example, a pedestrian crosses between the lens and a watering can, completely hides it for a beat, and clears it so the same can reappears in the same place. Name two fixed landmarks that make camera drift easy to spot.

If the camera is part of the premise, state whose view the audience sees and how the camera is supported. For a propped-phone shot, the audience sees directly through the stationary phone lens. The performer changes size by moving toward or away from it. Keep devices and hands out of frame when the brief calls for a clean view.

**Checkpoint.** The brief names the opening state, action, and final state. Each essential requirement can be checked on screen or by listening.

## 2. Choose references and the first test

Give each reference a job. An opening frame sets framing and geometry. An identity reference sets appearance. A location reference sets landmarks and layout. A voice or performance reference sets delivery or timing. Specify which reference controls each detail if they overlap.

Start with the cheapest test that can reveal the main failure. Check an empty plate or opening still for a difficult sightline. Use a short moving test for occlusion, contact, or acting. Use a short spoken take for exact wording and sync.

Check that the selected model and mode support the intended references, aspect ratio, length, and audio. Record any setting that differs from the brief. Put the exact line in quotes and specify what the speaker does before speaking and what happens after.

**Checkpoint.** The prompt states the camera, opening state, action in order, and final hold. Every attached reference has an explicit job.

## 3. Generate and log the take

Generate a take and keep its link or ID. Record the prompt as submitted, reference filenames and roles, model and mode, actual duration and aspect ratio, and cost when visible. Keep takes associated with their own prompts and settings so a later revision can be compared fairly.

## 4. Review picture and sound

Watch the shot at normal speed, then muted. Check the opening, the critical beat, and the final hold. Scrub through overlaps and contact points as needed.

- **Camera and space.** Compare fixed landmarks across the take. Check for an unintended push, reframing, hand near the lens, or camera visible inside a first-person recording.
- **Action and continuity.** Verify who passes in front of what. If the brief requires complete occlusion, check edges such as a handle or spout. Verify that the same object returns to the same place and that the action can cut into the adjacent shot.
- **Dialogue and sound.** Listen for exact words, the opening pause, delivery, and room tone. Watch with sound to check mouth timing. Mark any check you could not perform as unverified.

Record an observation with a timecode and a decision of **Accept**, **Revise**, or **Review pending**. Accept once the required checks pass. If a required check is unverified, leave the decision pending.

## 5. Revise or hand off

For a revision, preserve the elements that passed and change one input when practical. If geometry or depth order fails, establish it in an opening frame and clarify the path across the lens. If a device or hand appears, start with the recording already underway and specify where the performer's hands begin. If the line starts early, change the action or pause before it and keep the wording fixed. If the same failure recurs, try simpler coverage or a model with the control needed for that shot.

For an accepted take, hand off its link or ID, the shot brief, prompt and references, and any continuity details the next shot must inherit.

## Version history

- v0.1 draft — 2026-12-29 — Initial shot workflow with explicit checks for occlusion, camera perspective, and dialogue review.
