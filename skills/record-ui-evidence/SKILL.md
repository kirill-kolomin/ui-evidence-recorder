---
name: record-ui-evidence
description: Record a watchable evidence video of a web app with Playwright - a studio page that never navigates, a title card over the app's boot, a drawn cursor, highlight rings before every click, a narration bar along the bottom and severity-coloured notes. Use this whenever someone asks you to show that a change works in the real UI, to record a demo, repro, regression or QA walkthrough, to produce a screencast for a PR or ticket, or to prove a fix rather than assert it - and also when a plain Playwright screencast you already made turned out to be unwatchable (blank boot, invisible clicks, no narration).
license: MIT
metadata:
  author: Kirill Kolomin
  version: "1.2.0"
---

# Record UI evidence

A raw Playwright screencast is nearly worthless as evidence. It opens on a blank
white page while the app boots, clicks land with no visible pointer, nothing says
what is being demonstrated, and a reviewer cannot tell whether the app did the
work or the script wrote the values in. This skill turns the same run into
something a person can watch once and believe.

## The one structural idea

**The recorded page is not the app.** It is a local studio page that paints
instantly and loads the app inside an `iframe`. Playwright starts the video the
moment the page is created, so recording the app directly means recording its
boot; and every navigation the app makes would otherwise restart the capture.
The studio page never navigates, so one video covers the whole journey, and all
overlays are drawn in it — above every stacking context the app can create,
including the browser top layer.

Both files are bundled: `scripts/wrapper.html` (the studio page) and
`scripts/harness.mjs` (the driver). Use them as they are; they encode fixes for
failures that are not obvious until a take is already ruined.

## How to use it

1. **Find out how to reach the app.** Its base URL, whether it needs a sign-in,
   and one selector that proves it has finished rendering. Ask, or read the
   project's dev-server config — do not guess a port.
2. **Probe before you record.** Write throwaway `probe-*.mjs` scripts with
   `record: false` that navigate and screenshot until you know the real
   selectors. Probing is cheap; a ruined take costs the whole run.
3. **Write one scenario file per claim.** One video per scenario, self-contained,
   with its own title card, so any single video can be watched alone.
4. **Run it**, then check the produced `.webm` before handing it over. When the
   take is published through Show It Works, the scenario file can be attached as
   `scenarioScript`.
5. **Make sure the run is over.** The take ends when `finish()` has returned and
   the process has exited — not when the video file appears.

Minimal scenario:

```js
import { createHarness } from '<path>/skills/record-ui-evidence/scripts/harness.mjs';

const h = await createHarness({
  scenario: 'saves-a-draft',
  appUrl: 'http://localhost:3000',
  readySelector: 'main',
  brand: 'My App',
});

try {
  await h.card('Saving a draft', 'The bug was that the draft was lost on reload', 'Ticket 123');
  await h.loadApp('/documents');
  await h.caption('Open the document that used to lose its draft.');
  await h.click(h.app.getByRole('link', { name: 'Quarterly report' }), 'open the document');
  await h.typeInto(h.app.locator('#body'), 'A draft nobody should lose', 'type a draft');
  await h.look(h.app.getByText('Saved'), 'the save indicator');
  await h.note('PASS - draft survived the reload');
  await h.caption('The draft is still there after a full reload.', 4000);
} finally {
  console.log(await h.finish());
}
```

Full option and helper reference: `references/api.md`.

## Choose where comments appear

Respect the user's choice. For a standalone video, use the default
`captionMode: 'embedded'` so the file makes sense in any player. If the destination cannot
receive a separate track, prefer embedded comments. For Show It Works with
subtitle support, choose by what the viewer needs from each comment.

- Embed technical descriptions viewers will want to check in the frame.
  This includes configuration rules, limits, commands, IDs and request parameters.
- Use `captionMode: 'subtitles'` for a walkthrough. Subtitle the actions,
  what changes on screen and the result so viewers can hide or hear the steps.
- Use `captionMode: 'mixed'` for both. For example, embed “Maximum file size
  is 20 MB” and subtitle “The uploader rejects this larger file.”

The recorder detects common URLs and API paths in mixed mode. Explicitly mark
other technical descriptions with `{ mode: 'embedded' }`.
For anything ambiguous, pass `{ mode: 'embedded' }` or `{ mode: 'subtitles' }`
as the second argument to `h.caption`. Use `h.note('GET /api/projects')` for a
technical label beside a simultaneous spoken explanation, then clear it with
`h.note('')`. Omit secrets from every output, including URL query strings.

After `finish()`, use `h.captionMode` and any notes you added to describe
the actual result. In your final reply, **say which approach you chose and
why** in the user's language. For example, “I embedded the comments so the
download works offline.” Or “I kept the API path on screen for copying and
used switchable subtitles for the walkthrough.” Do not claim voiceover was
created solely because subtitles were exported.

## Rules that make the video worth watching

- **Narrate every phase.** Write one short public sentence per `h.caption()`
  in the language the author requested, defaulting to the project's language.
  After `await h.finish()`, send only nonempty `h.subtitles` (also saved in
  `<videoPath>.subtitles.json`) to `create_video_upload` as `subtitles`.
  Omit embedded labels from that list.
  Use an uncut take or adjust every cue for cuts, speed changes and intros.
  Each hold allows time for natural speech. Keep titles and notes concise.
- **Never let a viewer watch a blank screen.** Hold the title card over the boot,
  and cut the waiting: the harness does this for you in `loadUrl`.
- **Highlight before you click, and highlight what matters.** `click()` rings its
  target first. Use `look()` for elements that matter to the story even though
  nothing is clicked on them — a viewer's eye needs to be sent to the right place.
- **Do everything through the product's own controls.** Type into fields with
  `typeInto` rather than filling values, and read results off the screen rather
  than asserting them from the DOM. A reviewer who cannot see the app do the work
  has no reason to believe it did.
- **Colour notes by meaning, never uniformly.** `note()` takes `'info'`, `'pass'`
  or `'fail'`, and infers it from a leading PASS/FAIL. Red is reserved for a real
  failure — a red corner box reads as "something went wrong" whatever it says, so
  a measurement or a passing check announced in red misleads the viewer.
- **One scenario per process, one video per scenario.**
- **Shut the recording down as soon as the take is finished.** A run holds a
  Chromium with its renderer and GPU children, a persistent profile directory and
  the local studio server, and none of it goes away on its own. `finish()` closes
  all three, so call it from a `finally` — a scenario that throws halfway through
  otherwise leaves the whole browser resident for the rest of the session — and
  let the process exit rather than keeping it open for the next scenario. This
  applies to the throwaway `probe-*.mjs` scripts too: they launch the same
  browser with `record: false`, and an abandoned probe is as expensive as an
  abandoned take. If a run had to be interrupted, check for a surviving
  `chromium`/`node` process from it and stop it before starting the next one.

## The same script is the demo and the fast e2e test

A scenario is written once, for the camera. `createHarness({ mode: 'test' })`
runs it unchanged as a quick test: every real action — loads, clicks, typing,
mouse moves, the waits for the ready selector — still happens, while every hold
and every drawn overlay (card, caption, note, ring, cursor) is skipped. Keep the
pacing in `caption` holds and the helpers' `hold` options, which test mode
drops, rather than in `page.waitForTimeout` calls of your own, which it cannot.

`h.checkpoint('name')` marks a moment worth comparing between runs. With
`@showitworks/core` it keeps a structural snapshot of the app and a screenshot
of the page (the overlays hidden for that frame) and uploads them with the run;
without core it keeps the name only. In test mode every caption and every load
is checkpointed automatically (`autoCheckpoints`). Details in
`references/api.md`.

## Optional: upload the run to a Show It Works storage

When the project has `@showitworks/core` installed, every take also keeps a run
log — the app's console, uncaught errors and request statuses, scrubbed of
secrets — in `recordings/<scenario>/run/events.jsonl`. With `SHOWITWORKS_API_KEY`
and `SHOWITWORKS_STORAGE` set (or `showitworks: { apiKey, storage }`),
`finish({ outcome: 'passed' })` uploads the video, the log and the checkpoints
as one run, so the flow's history can be asked later what changed. `finish()`
prints `run uploaded: <url>` or why it did not upload; an upload never fails the
take unless you pass `required: true`. Without core nothing changes. Details in
`references/api.md`.

## When something looks wrong in the output

Read `references/pitfalls.md` before changing the harness. It lists the failures
that produced each design decision — the signed-out iframe, the click that times
out under the title card, the disabled submit button, the stale status line — and
each is much easier to recognise than to rediscover.

## Reference files

- `references/api.md` — every `createHarness` option and every returned helper
- `references/pitfalls.md` — the failures behind the design, and how to spot them
- `scripts/harness.mjs` — the driver; import it, do not copy it per project
- `scripts/wrapper.html` — the studio page; override via `wrapperPath` only if
  you genuinely need different overlays
