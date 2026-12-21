# Web Design Portfolio — AI Handoff

Use this document to continue the student's portfolio work in another AI tool. It summarizes the known requirements and decisions; it is not a transcript. Do not assume unlisted details or claim unfinished work is complete.

## Student's track and working agreement

- The student reports that the teacher approved the **Agent-Powered Page** track.
- The student opted into AI coding assistance and wants to explain what they want, with the AI implementing it.
- Work on **one focused change at a time**. Before each change, make sure the requested outcome is clear. Then implement, help test it, and explain how it works so the student can explain it too.
- The student is currently iterating on the opening hero. Finish visual review and adjustments to this requested change before starting unrelated portfolio work.
- Use plain HTML, CSS, and vanilla JavaScript for custom page effects. Follow existing project patterns and avoid unnecessary dependencies.

## Portfolio concept so far

- Core idea: project choices appear as clouds in a place-like/sky setting.
- The student wants project previews that can be explored on the portfolio page, describing the interaction as using an `iframe` so projects are hoverable and can essentially be used without opening each project separately.
- The student supplied three images in the case-sensitive `Images/` folder: `Modern Gray Fighter Jet Cutout.png` (plane), `Cartoon Sky Above the Clouds.png` (flight scene), and `Bright Cartoon Cloudscape.png` (cloudscape/portfolio scene). Do not rename or invent student imagery without asking.
- The intended opening motion is for the jet to fly upward from the flight scene into the cloudscape and then level out. The student rejected a high-contrast split between the backgrounds and confirmed a soft blend, with the flight image at the bottom and the cloudscape at the top.
- The student is also doing Honors. The teacher's assignment requires an additional hidden-trigger Easter egg with a substantial payoff and a clear way back to the portfolio. The plane/cloud concept is not automatically the Honors Easter egg; ask what hidden experience they want.
- Before implementing the iframe idea, use real project URLs supplied by the student and test whether each site permits embedding. Some sites block iframe embedding. Do not invent URLs or silently replace blocked previews; explain the limitation and agree on a fallback with the student.

## First change in progress

- The opening hero now includes the supplied jet, a “View projects” link, a cloudscape background, and a flight-scene layer intended to fade smoothly into the cloudscape. The CSS animation moves the jet upward and levels it.
- The body uses the supplied cloudscape for the portfolio area. `citations.html` records the AI request, implementation decision, and test status; image creator/source details are still unknown and must be added when supplied.
- Static checks passed, and the local preview returned HTTP 200 for the page and all three image assets. A visual browser review is still pending. Do that with the student and tune based on their feedback before moving on.

## Assignment requirements

Read `AGENTS.md` and `README.md` in the repository before making changes. The README is the released assignment. Key requirements:

- Public portfolio; use a first name, nickname, or classroom display name. Never put the student's full name on the site.
- Include an About Me in the student's own voice.
- Include all Web Design projects: Choose Your Own Adventure, Recipe, Business Card, both versions of Imitation, and CSS Zen Garden. For each, explain what was made, a design choice, and what was learned. Feature two in more detail.
- Add real live-page and source-repository URLs where available. Use the actual team repository for group CYOA. Label unpublished work honestly. Use the student's own Zen Garden preview first, then add the exact shared gallery URL when available.
- Keep project content and links accessible when JavaScript is off. Test keyboard use, visible focus, and phone and desktop widths.
- Design the scroll behavior to help visitors stay oriented; make credits near the work or one click away.
- Include several custom JavaScript-driven effects for this track, but build progressively and keep all content available without the effects.
- Explain the Honors Easter egg in the submission and be ready to demonstrate its trigger and response.
- Commit and push, publish with GitHub Pages if allowed, and test the published links signed out. Do not publish until the student is ready.

## AI-use record and citations

The student asked to record AI work in `citations.html`. Keep it accurate and update it as work happens:

- Identify the AI tool and give concise records of the actual focused prompt, what the student kept/changed/rejected, and the test result.
- Include appropriate AI credit and comments near code the student keeps or adapts with AI help.
- Do not fabricate prompts, decisions, test results, credits, or external sources. Ask the student what they decided and observed if not known.
- `TODO.md` says to keep full transcripts and personal information out of the public site. Use concise process evidence rather than publishing full conversation transcripts.

## Current repository state

At handoff creation, `git status --short` was clean. The repository is a starter template, not a finished portfolio:

- `index.html` still has FIXME placeholders, a generic display name, and starter project sections. Its single Imitation section must account for both required versions.
- `citations.html` has FIXME placeholders for sources and AI assistance. It includes a pre-existing credit that the starter/citations page was drafted with OpenAI Codex; do not confuse this with AI work the student has yet to do.
- `TODO.md` has the assignment checklist and revision-notes guidance.
- `style/hero.css`, `style/main.css`, and `scripts/main.js` are the intended locations for styling and behavior.
- `package.json` provides `npm start`, which serves the site at port 5500.
- No student-provided project URLs, sketch image, About Me text, or style references have been supplied yet. The plane/cloud layout is based on the student's written concept and image assets.

## Suggested next step

Wait for the student to request one specific change. If they ask to start the landing page, first confirm the intended layout/sketch and the assets or temporary placeholders they want. Keep the student's voice in personal writing, use only URLs and imagery they provide or approve, and help them test the result before moving to another change.
