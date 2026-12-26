# Proof-first video renders

## Lock the requested spec

- Write a short internal checklist from the request and any reference before building, covering aspect ratio, duration, frame rate, text amount per block, text size and placement, movement direction, transition type, keyword effects and audio sync.

- Treat every explicit user requirement as overriding defaults in a style skill, including frame rate, how many lines each block carries and whether long text scrolls or pans instead of shrinking.

- Ask one brief question only when a missing choice would change the proof, and otherwise proceed without making the user restate choices already given.

## Verify supplied footage and objects before scripting

- Extract and inspect frames or a contact sheet from every supplied clip before writing voiceover, on-screen text or a caption about it, and base every visual claim only on what is actually visible in those frames.

- Treat a brief, filename or product claim as unverified until a frame shows it, and drop or reword any visual point the footage does not show instead of presenting a nearby surface or object as that point.

- Fit supplied footage into a card or frame by proportional crop, such as cover cropping, and never stretch or squash it to fill a different aspect ratio.

- Check a 3D or composited object in the first proof frames for believable orientation, screen direction, proportions and cursor or contact alignment, and fix a visibly wrong object in the proof instead of describing the motion as smooth in the delivery message.

- When the user says a named visual element is absent, remove that claim from voiceover, text and caption in the revision, and do not plan a close-up or other showcase of the element they just said is not there.

## Reuse the original engine for a named earlier style

- Search the workspace and saved memory for the earlier project, engine or reference file first whenever the user asks for a video like one from before or names a style they have already approved.

- Reuse and adapt that original engine rather than recreating the style from a description, a style name or a fresh template, and change only the text, audio and timing the new request changes.

- Say plainly when the original project cannot be found and ask for the old video before iterating on proofs, instead of sending successive rebuilt guesses at the same named style.

- Confirm the exact on-screen text or lyrics and the audio source before the full render, and when the lyrics cannot be found or the audio is instrumental, state the substitute text you plan to show and get a verdict on it before a long render.

- Transcribe the layer stack when the user points at a layer in an earlier video or a screenshot, covering which layer sits on top, its position and size, what moves, what stays still and which content swaps inside it. Paste or reuse that exact layer in that exact place, and do not substitute a lookalike such as a curved panel sticker or a tilted morphing card for the layer they named.

- Keep title and subtitle layers still while the named layer moves when the reference shows them still, and check secondary interface text such as tabs, explorer and folder labels against the main text size in the proof. Show the file or item being explained with its tab or entry active.

## Compare against the reference itself

- Watch the reference before building when the request points at a reference video, and pull frames or a contact sheet at its main beats. Transcribe who or what stays on screen, the layout, how text, objects and camera move, and how any generated animation lands on the spoken explanation.

- Say plainly before building when the reference cannot be watched or its frames cannot be pulled, and ask for the clip or screenshots. Do not present a proof as matching a reference that was never actually seen.

- Place proof frames beside reference frames at equivalent beats and compare them directly. Check the subject has not been replaced by scenery, the movement direction and timing match, and each animation cue lands on the words it illustrates.

- Name any part that still differs from the reference instead of handing over the first proof as finished.

## Render a representative proof first

- Build the shortest proof that covers the hardest transition, the longest text and one keyword effect, usually 5 to 8 seconds or two transitions.

- Render the proof at the final frame rate and aspect ratio, and lower only the resolution when needed so timing and motion stay representative.

- Inspect frames at each entrance, midpoint and landing, and check the moving proof for frozen holds, abrupt cuts, missing horizontal movement and transitions that stop instead of morphing or flowing into the next scene.

- Check every checklist item against the proof, including readable text size, text staying visible where required, the requested number of lines per block, varied constructs or effects where requested, unstretched supplied footage and every visual claim matching a frame that shows it.

- Check voiceover and on-screen text together in the proof, word by word where the text follows speech, including right to left scripts. Keep the voice at a natural tempo and let the video duration follow it instead of time stretching the voice to a target length, and treat pitch and tempo as separate locked settings once the user approves either one.

- For a 3D scene, inspect near camera frames for true geometry rather than pictured boxes. Check that building edges, slabs and glass show depth and parallax, that glass reveals an interior instead of a lit flat surface, that one floor matches human height, that people and vehicles read as figures rather than dots, and that street lights sit on poles at the road edge instead of floating as dots over the road. Check the scene reads as alive where the reference does, with lit windows, movement and signage, and keep any HUD cursor or scanner at the reference scale.

- Fix any failed checklist item in the proof and render the proof again before starting the full render.

- Show the proof and ask for one choice only when it exposes a subjective style decision the request did not settle, and proceed straight to the full render when the proof passes a clear spec.

## Commit to the full render with status

- Estimate the full render time from the proof render time and frame count before starting it.

- Tell the user the estimate before any render expected to take more than 10 minutes, then update them at a meaningful milestone or as soon as the estimate slips.

- Keep the full render on the settings proven by the sample, and return to a proof whenever a mid render change alters text layout, movement or transitions.

- Verify the finished file duration, dimensions, frame rate and audio before delivery, and provide a lighter copy when the main file is heavy. Recheck speech against the visual change it names at each scene, tab or text transition in the finished file, not only in the proof, and re-time the visual to the actual spoken word when a cue lands early or late.


## Alternatives for better results

- Pair this proof gate with the closest existing style skill found through `your skill search` instead of recreating its visual recipe.

- Split a long render into scenes when one scene keeps failing, prove the replacement scene on its own, and then join it to the verified scenes.
