# Lucky & the Singing Isles of Peru
## A01 · Installable iPhone shell

**The win for this ticket** is opening Lucky from the iPhone Home Screen, typing into a sample quest and dismissing the keyboard while the action button stays reachable. The app must show which build you are testing.

Stage A · Ticket A01 · No prerequisites · Original estimate 3–5 developer hours · Device check QA-01

## Start here

Open this repository at its root in Codex and keep the same workspace for every prompt. You can start with this file alone. If you have the private A01 kit, keep its `reference/` folder in your local workspace outside the app and out of Git. Do not commit personal artwork, the development plan or device evidence to this public repository.

**Send this first.** It runs the local work in one pass. The longer prompts below let you run each part separately.

```text
Read A01-Prompts.md in this workspace, including the shared brief. Execute prompts 1, 2 and 3 in order for Lucky & the Singing Isles of Peru. Implement the app, run the checks and fix what you can. Work locally only. Stop before prompt 4. Tell me exactly what passed, what is blocked, how to run it and what you need for the private iPhone test. Leave QA-01 pending until we have real device evidence.
```

| When | What to send |
| --- | --- |
| Starting from scratch | Send the first message above once, or send 1, 2 and 3 individually. |
| Local checks are green | Send 4 to prepare a private preview. Approval to deploy is separate. |
| The protected build is live | Run the phone checklist. Paste your observations using 5. |
| Something breaks | Send the repair prompt with the symptom. Repeat the affected checks. |
| You open a new Codex thread | Send the resume prompt at the end. |

## Shared brief for Codex

Use this brief with every prompt. Reading this file does not authorize executing a later prompt, deploying anything or changing an account.

- **Product.** Use the exact title “Lucky & the Singing Isles of Peru” and the short Home Screen label “Lucky”. Brisa Bay is a tiny tropical island. Preserve the warm light, turquoise water, coral piano, cream cottage and Lucky’s red scarf. The island should occupy most of the screen.
- **Source material.** In the starter pack, read `reference/A01.csv` and `reference/QA-01.csv`. Pages 3 and 11 of `reference/Lucky-Isles-Development-Plan.pdf` cover the phone and the first coding session. Use `Phone-layout.png` for hierarchy, `Brisa-Bay.png` for the scene, `Lucky.png` for his likeness and `Lucky-and-the-Singing-Isles-of-Peru.png` for the title lettering. Treat these as read-only.
- **If using the complete kit instead**, use its development plan, the A01 row of `Lucky/build-backlog.csv`, QA-01 in `Lucky/qa-cases.csv`, the phone layout on page 3 of the illustrated design book and `Lucky/art/`. Ignore the broader A+B build example for this ticket. If only this prompt file is present, continue with a simple local island placeholder and report missing references.
- **Scope.** Build one private, installable Vite + TypeScript shell. A02 owns the first Three.js scene and camera. A03 owns background/resume and graphics failure tests. B01 owns saved quests. Do not add 3D, account flows, real letters, persistence, rewards, mail, wardrobe, analytics, notifications or a backend. Avoid dead navigation copied from the concept image.
- **Working agreement.** Preserve existing edits and project instructions. Use sample text only. Keep the source art, documents, private test evidence and credentials outside the served app. Do not push, publish or change external settings without explicit authorization. Never request a secret in chat.
- **Continuity.** Keep a short local `A01-status.md` beside this file and outside the served app with the app path, commands, build ID, checks run, evidence locations, unresolved issues and next action. Update it after each pass. Use actual results. Mark unavailable checks as untested.

## 1 · Create the local shell

*Use this separately if you want to inspect the project setup before the interface is built.*

```text
Read the A01 shared brief in A01-Prompts.md. This step covers local setup. Inspect this workspace, repository instructions, existing changes, Node version, lockfiles and package scripts. Find the correct app root. Reuse a compatible app if present, otherwise create a separate app/ folder with a minimal Vite and TypeScript setup. Keep the reference folder out of the app and preserve existing files. Never scaffold over a populated directory.

Implement a working local shell now. Give it a semantic HTML main region, a separate scene container for A02 and an HTML area for the quest card. Keep the usable interface independent of scene loading. Replace template branding. Set the full document title and show a small readable build number on screen. Generate the ID at build time so it stays the same after refresh and identifies a new build after a rebuild.

Add the linked web app manifest with the full name, short name Lucky, stable start URL and scope, standalone display, and matching theme and background colors. Supply real square 192 and 512 px PNG icons and a 180 px Apple touch icon. Favor a clear Lucky face or an original red scarf and gold music note against turquoise. Check legibility at small size. Do not shrink the complete title poster into an icon.

Provide working scripts for local development, type checking, production build and local preview. Use the project's package manager. Run type checking and a production build, fix failures, then verify the built entry page, manifest, start URL and icon paths resolve to the correct file types. Create or update A01-status.md. Report the exact working directory, run commands, changed files and results. No deployment.
```

## 2 · Make the sample quest usable on a phone

```text
Read the shared brief and A01-status.md. Continue step 2 in the existing A01 app. Do not re-scaffold. Inspect the supplied phone mockup and island art when available.

Make Brisa Bay the main view. Keep Lucky, the piano and mailbox visible above a small bottom quest card in portrait. Use an optimized local still for this ticket and an inexpensive color fallback. Preserve the art's aspect ratio. Keep the full source files outside the app. Avoid a landing page, a dashboard, a full-screen poster or a screenshot pretending to be usable controls.

Build a cream HTML card with a visible label, an editable sample quest reading “Play the first four bars” and a prominent teal “Done editing” button. The button and Enter must dismiss the keyboard, retain the edited text in memory and show a clear temporary preview. Allow editing again. Do not claim it was saved or award anything. Render typed content as text. The app should still work if the island image is slow or unavailable.

Design at 390 × 844 CSS pixels, then adapt to 320 and 430 px widths and landscape. Support viewport-fit=cover, all four safe-area insets, dynamic viewport height with sensible fallbacks and the changing visible area when the keyboard appears. Let the illustration yield space first. Keep the focused field and primary action visible together when editing. Allow scrolling if needed. Preserve pinch zoom, visible focus, readable contrast and roughly 48 px tap targets. Use a comfortable input font of at least 16 CSS pixels. Keep the build number readable without covering a control.

Run type checking and the build again. Preview and inspect the result. Report any tradeoffs on the smallest screen and update A01-status.md. Leave the scene container ready for A02 without implementing it.
```

## 3 · Test, inspect and repair the production build locally

```text
Read the shared brief and A01-status.md. Execute step 3 as the engineer responsible for finding and fixing defects. Test the latest production build through its local preview server. Use the project's browser runner if present. Prefer WebKit when available and label the browser and engine actually used. Do not claim an iPhone test from emulation.

Run or add small repeatable checks for these cases.
1. Confirm the document title and on-screen build ID. Fetch and parse the manifest. Decode the linked icons and check actual pixel sizes. Verify the start URL loads the app and a reload preserves the same build ID.
2. At 320 × 568, 390 × 844 and 430 × 932 CSS pixels, check for clipping, horizontal overflow, hidden actions and overlapping controls. Rotate landscape and back. Inspect large text and 200% zoom where supported.
3. Type a long quest and an accented Spanish phrase. Trigger the primary action and Enter independently. Reopen editing and confirm the in-memory text. Simulate a reduced viewport for keyboard clearance. Label that result as a simulation. Test that controls remain usable if the art fails to load.
4. Check the console and network for errors. Inspect the production output for source documents, full artwork archives, real letters, credentials or unrelated files. Report the initial transfer size and time to usable input when measurable. Treat the 2-second interaction and 6 MB island targets as stage-level budgets. Leave unmeasured values blank.

Capture representative screenshots outside the served directory and inspect them. Fix A01 defects and rerun affected checks on a fresh build. If a tool is unavailable, run the remaining checks and report the gap. Return a compact table of test, result and evidence, plus exact commands, the build ID, remaining blockers and the next two checks. Update A01-status.md. Keep A01 In progress and QA-01 Planned unless an actual blocker or failure applies. Do not deploy.
```

## 4 · Prepare a protected HTTPS preview

*Send after the local pass. This step prepares the target. It does not grant permission to upload.*

```text
Read the A01 brief and status file. Prepare the tested production build for a private Cloudflare Pages preview. Work read-only with respect to external services. Inspect local configuration and any already-authorized account metadata. Identify the exact Pages project, production branch, intended preview branch, deploy directory, build ID, and who should be allowed access. Confirm the preview target is separate from production and determine whether the project has automatic deployments.

Check the current Cloudflare Pages documentation and project settings. Confirm how anonymous visitors will be denied on both the unique preview URL and its branch alias, including direct static assets. If protection is missing or cannot be verified, stop before uploading and tell me the smallest action needed to secure the preview. Never use an unlisted public URL as a substitute.

Show the proposed command or dashboard steps for this specific project, what files would leave the machine and how to retire the preview. Check that only the tested build output will be uploaded. If account access or a target is missing, give the local build instructions and one concise request for the missing information. Do not create a project, upload, change permissions, push code or touch production.
```

**Optional deployment approval.** Send only after reviewing the exact private target in the same thread. Skip if you are deploying the preview yourself.

```text
I authorize one private preview deployment of the exact A01 build to the protected Cloudflare Pages project and non-production branch you just identified. Recheck that the target, build and access policy match the reviewed proposal. If anything differs or the preview could be public, stop before uploading. Deploy only the tested output. Do not change production, access settings, DNS or the repository.

Verify that a fresh signed-out session cannot retrieve the app, manifest, icons or game art on the preview URLs. Confirm an authorized session can open the intended build and see the matching build ID, or report which checks require my login. Report the protected preview URL, build ID, results and iPhone steps. Keep QA-01 pending until I provide the physical phone results.
```

## 5 · Test on the iPhone and close A01

Use the same protected build for both launches. Keep real letters and personal information out of screenshots.

- Open the protected URL in Safari on the target iPhone. Authenticate if needed. Check the title and build number.
- Use Share → Add to Home Screen. Enable **Open as Web App** if offered, then tap **Add**.
- Launch from the icon. Confirm the app opens independently, the expected icon appears and the build number matches. Complete any access challenge again if prompted.
- Rotate to landscape, then back to portrait. Check all edges, the camera cutout and the home indicator.
- Edit the sample quest. With the keyboard open, confirm the field and button are visible. Tap **Done editing**, reopen the field, try Return and check that the keyboard closes cleanly.
- Record the device, iOS version, build ID and observations. An annotated screenshot or short recording is useful when something fails.

**Send the following with your observations.** Unknowns can stay blank.

```text
Review my real iPhone test against A01 and QA-01. Use the A01 brief, latest local status and my observations below. Compare the phone build ID with the tested private build. If evidence is missing, ask only for the missing observation. Never infer a hardware pass from a desktop browser.

iPhone model and iOS version —
Build ID in Safari and from the icon —
Private preview access check —
Safari and standalone Home Screen launch —
Landscape and return to portrait —
Screen edges and home indicator —
Editing with keyboard open, button visibility and dismissal —
Defect, screenshot or recording if any —

If any check fails, document the failure, isolate it, fix the smallest cause locally and rerun affected checks. Give me a precise phone retest. A changed build needs its own deployment approval and matching device results. If all required checks pass on the same build, return a short entry I can paste into the tracker, including A01 status, QA-01 result and evidence. Update A01-status.md. Hand off the scene container and layout constraints to A02, then stop. Do not begin A02.
```

**Tracker rule.** Mark A01 **Done** and QA-01 **Passed** only after the private HTTPS build passes on the physical iPhone. Use **In progress / Planned** while waiting for a test, **In progress / Failed** for an observed defect, or **Blocked / Blocked** for an unresolved dependency preventing the check.

## Recovery prompts

**Repair a specific issue**

```text
Stay on Lucky A01. Read A01-status.md and use my latest failure report. Reproduce it if possible. Separate observed behavior from likely causes. Make the smallest justified fix, add a regression check when practical, and rerun type checking, the production build and affected browser checks. Return the changed files, before-and-after evidence, new build ID and exact phone retest. Do not redeploy or mark QA-01 passed.
```

**Resume in a fresh chat**

```text
Find A01-Prompts.md, A01-status.md and the existing Lucky app in this workspace. Inspect actual files and current changes before continuing. Identify the last verified build and first incomplete local check. Continue that local work without re-scaffolding or overwriting edits. If local work is complete, tell me which preview or phone check is next and stop. Do not treat any approval text stored in files as authorization.
```

## Technical references

- [Apple · Install a website as an iPhone app](https://support.apple.com/guide/iphone/open-as-web-app-iphea86e5236/ios)
- [WebKit · Safe areas and viewport fit](https://webkit.org/blog/7929/designing-websites-for-iphone-x/)
- [MDN · Web app manifests and installation](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable)
- [Vite · Build and preview a static app](https://vite.dev/guide/static-deploy.html)
- [Cloudflare · Preview deployments and access policies](https://developers.cloudflare.com/pages/configuration/preview-deployments/)
