# AI Animal Continuity Checker

Shot planning and continuity preflight for AI animal shorts.

This tool checks structured planning data. It does not inspect video frames or guarantee visual continuity, views, retention, or revenue.

## Who it is for
Creators making AI animal story Reels, Shorts, or TikTok videos who need to catch character, costume, prop, location, and scale drift before rendering or publishing.

## Quick demo
Open `index.html` in a browser. The demo starts with one PASS shot, one costume REVIEW, and one missing-prop BLOCKER.

## How to use
1. Enter the character identity, costume, required prop, location, and scale locks.
2. Add each shot.
3. Press **Check Continuity**.
4. Fix BLOCKER items, review intentional changes, or add an approved override reason.
5. Download the Markdown report or export the project JSON.

## Checks
- Duplicate or missing shot IDs.
- Missing identity, costume, prop, location, or scale.
- Changes from locked values without an override reason.
- Output: BLOCKER, REVIEW, PASS. No misleading overall score.

## Privacy
Runs locally in the browser. No backend, account, analytics, or automatic upload.

## License
MIT for code. Example character names and story data are original demo material.

## Related production QA resources
For storyboard, continuity and motion QC worksheets, scorecard, tracker, sample, and full workflow, see the paid [AI Animal Shorts QA Kit](https://ammnesia.gumroad.com/l/ai-animal-shorts-stop-character-drift).
