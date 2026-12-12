# Business profile verification tag

Status: done
Branch: codex/business-profile-verification
Pull request: https://github.com/immeasurablematt/well-and-good-websites/pull/85
Updated: 2026-12-12 11:37 EST by Codex on Mac

## Goal
Place the requested business profile verification tag in the public homepage head without changing any other output.

## Next step
No site work remains. Matthew can complete verification with the requesting service.

## Done so far
- Matched the repository and canonical homepage.
- Added the requested tag to the production builder on the homepage only.
- Production build, route validation, and all 24 JavaScript tests passed. The generated output differs only by the exact tag in the homepage head.
- Verified the Vercel preview, merged PR 85 (9735e048), and confirmed the exact tag appears once in the live homepage head. No verification was submitted to another service.

## Waiting on Matthew
- Nothing right now.

## Notes for the next tool
- The existing local main checkout and unrelated changes were left untouched. Do not add the tag to historical source or unrelated pages.
