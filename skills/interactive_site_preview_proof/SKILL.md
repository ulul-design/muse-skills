# Prove Interactive Site Previews

## State the structure before building

- Say in plain words what will exist after the change before building it, naming any new separate page with its own link and visible title, any wording that stays hidden in existing page code or metadata, and anything visitors will newly see.

- Treat a brief approval of an outcome, such as appearing in a search result, as approval of that outcome only, and get a clear yes to the structure itself when the route adds pages, links or visible wording the user may not have pictured.

- Label each preview with the address or path it represents and whether it is a separate page or the existing page, so a screenshot alone never has to carry that distinction.

- Name the exact container new content will sit inside, such as inside an existing folder, card or section, and what will not be added, such as no new section or block beside it. Content added to a page is not the same as content added inside the container the user named.

- Treat an instruction to deploy directly as waiving the preview only. Restate the container placement in one line before deploying, and verify after deploying that the content sits inside that container and nowhere else.

- Stop before updating the live site and restate the structure when a correction suggests the user pictured a different one, and remove anything already published by the mistaken route once they say so.

## Transcribe the reference literally

- Write down what the reference actually shows before building, including which side stacks on top, what sits in front of or behind what, how many items are visible, and the overlap, spacing, corner shape and aspect ratio.

- Record effects as present or absent, such as blur, glass, borders and shadows, and carry every settled correction forward so a removed effect does not return in a later iteration.

- Treat a background shape as background until the reference shows otherwise, and check that it never covers the cards, photos or text in front of it.

- Ask one short question when the layer order or interaction cannot be read from the reference, instead of assuming a symmetric or centre-led layout.

## Inspect the rendered preview at both sizes

- Show a preview and wait for the user's verdict before updating the live site, unless they explicitly say to deploy or update directly, and keep the preview clearly separate from the live version until then.

- Look at the actual rendered result at a phone size and a desktop size, not only the code or a successful build, and compare each screenshot against the reference and the settled spec list.

- Count the visible items at each size and check text scale against nearby titles, gaps between controls and content, and whether photos sit inside their container rather than outside it.

- Scan the whole frame for stray, duplicated or leftover controls and strips, and remove them before presenting the preview.

- Judge generic or templated-looking results yourself even when a design skill was used, and name what still differs from the reference instead of presenting the preview as matching it.

## Prove the typeface itself

- Read the typeface from the editor or design settings when they are available, covering family, weight, style and variable axes, instead of judging it from a screenshot alone. Treat one step thinner as one step from the current weight, not as a jump to regular.

- Load one full font per family when the exact typeface is part of the spec, and do not split loading between a subset or placeholder font and the main font unless that split is proven identical in the target browsers. A fallback that appears first, or a subset that drops the family to a generic sans, is a failed proof even when the settled page later looks right.

- Hold the entrance animation until the final font is ready, or animate only the final font from the first paint. Check the loading state itself, not only the page after loading finishes.

- Check every family the page uses, in a regular browser and in the in-app preview surface the user will open the link from. Lock weight and optical size axes explicitly, or use a static font file at the settled weight, when a variable font renders at a different thickness in one surface, and name any surface that still differs instead of claiming the type looks the same everywhere.

## Prove the interaction itself

- Click, drag or scroll through the interaction the user will use, and inspect the start, middle and end states rather than only the resting layout.

- Confirm the same element or photo that was inside a card or folder is the one that opens, expands or morphs out, and that closing it returns that same content to its place.

- Check the movement for jumps, swaps, glitches and stutter at phone size, and lighten heavy effects such as large-area blur when the animation feels heavy or broken up.

- Verify scrolling inside an opened container and its close control, so the opened state can be browsed and dismissed without trapping the page.

- Treat camera, microphone, motion sensor and location features as unproven until the real permission path has run on a phone sized surface in the surface the user will open. Show a visible entry control that requests permission from that tap, a plain error or fallback state when permission or the device feature is unavailable, and state in the delivery which device path was actually exercised and which part still needs a phone test by the user. A desktop preview, a mock feed or a successful build does not prove the camera or sensor opens.

- Check sensor driven movement for stiffness and lag in the proof, smoothing and anchoring the moving element to its named point instead of stepping it with raw sensor values, and name that movement as unproven when no real sensor input was available to test.

## Test like the end user on every page

- Run the main flow from start to finish as a visitor or customer would, choosing the template or option first when the form depends on it, filling the form, creating the item, then opening that created item from its own link or list entry. Confirm it opens the item itself and not the home page, and check any locked, approved or expired state the flow promises.

- Open every page and section at phone and desktop sizes, not only the page just edited. Sweep each one for the settled rules, such as labels above titles removed, numbering consistent, and no leftover or duplicated block, because a rule applied to one page often still breaks on another.

- Compare spacing across neighbouring sections before sending, covering hero title to subtitle to button and section title to subtitle to subheading gaps. Fix the outlier section to the settled scale, then look again, since a spacing change in one place can make the next section read as the inconsistent one.

- Check accent colour in light and dark mode together. Text sitting on the accent stays readable in both modes, and the accent does not leak onto unrelated text, borders or backgrounds outside the elements it was meant for.

- Press back from a subpage and from the home page in the surface the user will open. Confirm the subpage returns where the settled behaviour says, such as home, and that back on the home page leaves the site, instead of assuming history works in a single page or hash routed site.

- Prove live data sync with a real item that should appear. Check that item is visible on the live page in the right category before claiming sync works, name any cache delay, and when it is missing check the source tag, the API response and the cache before telling the user to scroll or refresh.

- Rerun the same flow and the every page sweep after each fix, and repeat until the path works and matches the settled spec. Never hand over the first result.

## Present and update the live site

- State which sizes and which interaction path you checked, and list any known difference from the reference and any surface or step that could not be tested, such as a phone in-app browser, before asking for a verdict.

- Update the existing live site and link on the user's go-ahead rather than creating a new deployment, and keep the file structure they settled on.

- Explain any approval cards the update will trigger once, before starting, and do not re-ask a go-ahead the user already gave for that update.

- Open the live address after updating and confirm the new version is what visitors see, instead of reporting the update from the build result alone.


## Alternatives for better results

- Prototype one interactive component on its own when its layer order or morph is the hard part, prove it at both sizes, then place it into the page.

- Capture a short frame sequence of the interaction when a still screenshot cannot show whether the movement jumps, swaps items or stutters.
