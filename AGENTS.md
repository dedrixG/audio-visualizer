# Agent instructions

Approved by Ridge on Jan 1, 2027 to keep standing rules in one place and make coding briefs shorter.

## Security and privacy
- Run a secret scan with gitleaks before any push.
- Never commit secrets. Use environment variables or a secret store.
- Keep repos, Pages, and apps private by default.
- No secrets, admin bypasses, or private data in public repos or client code.

## Git and pull requests
- Never force-push.
- Never merge. Ridge merges.
- Keep fix rounds on the same PR branch. Don't open a second PR.
- Block on CI. Don't finish while checks are pending.
- After 2 NO-GO rounds without progress, do a root-cause pass and write the failing test first (loop cap D).
- Keep PR descriptions short: what changed, how it was tested, and the secret scan result.

## AI and design
- Use xAI/Grok models and services only. No OpenAI.
- Dedrix is the only brand theme. Use the dedrix-brand-kit repo.
- Customer-facing apps follow the system light/dark setting. Light tokens need Ridge's written approval before rollout.

## Feeds
- FollowDesk repos only: no red error banners in feeds. Skip this rule in all other repos.

## Repository commands
- Test: `python -m unittest discover -s tests -t . -v`
- Build: `pyinstaller packaging/windows/audio-visualizer.spec`
