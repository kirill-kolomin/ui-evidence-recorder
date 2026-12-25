# ui-evidence-recorder

An [Agent Plugin](https://agent-plugins.org/) that teaches an AI coding agent to
record **watchable** evidence videos of a web app instead of raw, unreadable
Playwright screencasts.

A plain screencast opens on a blank page while the app boots, clicks land with no
visible pointer, and nothing says what is being demonstrated. This plugin supplies
both the technique and the code: a studio page that never navigates and hosts the
overlays, plus a driver with a drawn cursor, highlight rings, timed subtitles,
title cards and severity-coloured notes.

## Contents

```
ui-evidence-recorder/
├── plugin.json
└── skills/
    └── record-ui-evidence/
        ├── SKILL.md
        ├── scripts/
        │   ├── harness.mjs     # the driver, project-agnostic
        │   └── wrapper.html    # the studio page
        └── references/
            ├── api.md          # every option and helper
            └── pitfalls.md     # the failures behind each design decision
```

## Install

In Claude Code, from the marketplace this plugin is listed in:

```
/plugin marketplace add kirill-kolomin/show-it-works-ui
/plugin install ui-evidence-recorder@show-it-works
```

In any other agent, install the skill with the [skills.sh](https://skills.sh) CLI:

```
npx skills add kirill-kolomin/ui-evidence-recorder
```

## Use it directly

The harness works without the skill, from inside any project that has Playwright
installed:

```js
import { createHarness } from './ui-evidence-recorder/skills/record-ui-evidence/scripts/harness.mjs';

const h = await createHarness({ scenario: 'demo', appUrl: 'http://localhost:3000' });
await h.loadApp('/');
await h.caption('Here is the thing that used to be broken.');
await h.click(h.app.getByRole('button', { name: 'Save' }), 'save');
console.log(await h.finish());
```

Playwright is resolved from the consuming project, so nothing needs installing here.

If the project also has [`@showitworks/core`](https://www.npmjs.com/package/@showitworks/core) installed,
the take keeps a run log of the app's console and requests, and with
`SHOWITWORKS_API_KEY` and `SHOWITWORKS_STORAGE` set `finish()` uploads the video
and the log as a run to a Show It Works storage. Without it nothing changes. See
`references/api.md`.

`npm test` runs the harness tests against a fake Playwright — no browser needed.

## Licence

MIT — see `LICENSE`.


## Where comments appear

Standalone takes keep comments in the video by default. Embed technical
descriptions, configuration rules and exact values in the frame. For Show It Works
walkthroughs, use `captionMode: 'subtitles'` to describe actions and results on
screen. Choose mixed mode when a recording needs both.

```js
const h = await createHarness({ scenario: 'projects', appUrl, captionMode: 'mixed' });
try {
  await h.loadApp('/projects');
  await h.caption('GET /api/projects'); // embedded technical label
  await h.caption('Open the most recent project.'); // timed subtitle
  await h.caption('request_id', { mode: 'embedded', holdMs: 2500 });
} finally {
  await h.finish();
}
```

With mixed mode the recorder recognizes common URLs and API paths. Override
any individual line with `mode: 'embedded'` or `mode: 'subtitles'`. Use `h.note()`
for a technical label that stays visible while a subtitle is active.
After `await h.finish()`, `h.captionMode` describes the actual caption output.
When the take includes timed lines, `h.subtitles` and the adjacent
`<videoPath>.subtitles.json` contain the same public `{ start, end, text }`
entries, in seconds. Pass them as `subtitles` when registering the final
video with Show It Works. Retiming the video also requires retiming its cues.
