# VelvetPulseEntertainment Creator Services
Ready-to-post vertical reel packages: 7 for $99, 14 for $179, plus done-for-you
website builds (Launch $750 / Business $1,995 / Premium Business System $4,995),
with a free written 5-point profile audit as the no-obligation first step.
Public site: https://deepcurrentaiofficial-coder.github.io/creator-services-studio/

## Shareable deep links (preselect the intake)
- Free audit: https://deepcurrentaiofficial-coder.github.io/creator-services-studio/?pack=audit#start
- Starter $99: https://deepcurrentaiofficial-coder.github.io/creator-services-studio/?pack=starter#start
- Momentum $179: https://deepcurrentaiofficial-coder.github.io/creator-services-studio/?pack=momentum#start
- Launch Site $750: https://deepcurrentaiofficial-coder.github.io/creator-services-studio/?pack=website-launch#start
- Business Site $1,995: https://deepcurrentaiofficial-coder.github.io/creator-services-studio/?pack=website-business#start
- Premium Business System $4,995: https://deepcurrentaiofficial-coder.github.io/creator-services-studio/?pack=website-system#start
- Website tiers section: https://deepcurrentaiofficial-coder.github.io/creator-services-studio/#websites

## Rules that do not move
- 50% deposit only after the written scope is agreed by email or text; private
  private payment link sent privately at that point. No public checkout link.
- No personal messaging number on the page; no private-proof brand mention.
- Reels delivered silent; client adds a trending song in-app. 2–3 days after
  completed intake + deposit. No views/followers/sales guarantees.
- Websites (added Dec 21, 2026, Don-approved): Launch $750 one page / 5–7
  business days / 1 revision; Business $1,995 up to 5 pages / 10–14 business
  days / 2 revisions; Premium Business System $4,995 up to 10 pages / 3–4
  weeks / 3 revisions. 50% deposit only after written scope, balance on
  delivery. Domain/hosting/paid tools in client's name at cost; stores,
  memberships and custom software quoted separately; maintenance only if
  agreed in writing, never auto-billed; no rankings/leads/sales guarantees.
  Proof links are our own properties (this page, Deep Current for Business,
  Velvet Pulse), labelled as such — never presented as client work/results.

## Sample proof (no fake social proof)
- Interactive animated sample reel mock (Salon / Realtor / Creator), clearly
  labelled a sample — not a client reel, no testimonials/counts/earnings.
- Before/after sample hooks and a fictional sample 5-point audit preview.
- Trust timeline showing every stop point: free audit -> written scope ->
  "I agree" -> 50% deposit -> delivery -> balance.
- Deep link: https://deepcurrentaiofficial-coder.github.io/creator-services-studio/#sample

## og.jpg swap (pending binary upload)
Ready file: `og.jpg` beside this README locally (1200x630 JPEG, prices
$99/$179 verified visually). It is NOT in the repo yet: the GitHub snapshot
push only carries UTF-8 text, so `og:image`/`twitter:image` still point at
`og.svg`, which Facebook/X may not render. Exact swap once someone can push
binary: (1) add `og.jpg` to the repo root (GitHub web UI: Add file > Upload
files, or a normal git push); (2) in index.html change og:image,
og:image:secure_url, image_src and twitter:image from `.../og.svg` to
`.../og.jpg`, og:image:type to `image/jpeg`, and the in-page banner
`<img src="og.svg">` to `og.jpg`; (3) verify
https://deepcurrentaiofficial-coder.github.io/creator-services-studio/og.jpg
returns 200 image/jpeg, then rescrape in Facebook Sharing Debugger / X card
validator. Until then og.svg stays as the fallback.

## Intake friction pass (Dec 18)
- Free-audit mode hides pack-only fields (services/colours/deadline/avoid);
  texting-consent box only appears when Phone/Text DM is chosen.
- Copy-brief button inside the form (not just the preview) for Instagram/
  Facebook in-app browsers where mailto dead-ends; copy no longer demands an
  email/phone in the brief (the sender address is the reply path).
- Enter key validates + opens the email brief; choosing text no longer
  instantly errors/focus-steals; mobile Free-audit bar switches in-page
  instead of full reload. Skip link + main landmark added.
- Free-intent CTAs (hero, audit section, sample preview, final, skip link)
  now preselect `?pack=audit#start` in-page instead of landing on the $99
  Starter intake or a mailto that dead-ends in in-app browsers; audit
  section primary is the intake (copy fallback inside), direct email and
  copy-email are secondary with local feedback. Audit brief omits hidden
  pack-only lines so the free request reads short.

## Actual example reels (Dec 20)
Five playable 9-second vertical example reels on the page (#examples):
tattoo, auto detailing, salon/barber, real estate, contractor. Made for
the page from licensed Pexels stock footage (IDs 6594056, 5095675,
6872478, 6159207, 7697539, 7697130, 7578542, 7578540, 6474277,
6473925) with original music baked in for preview pacing. Clearly
labelled examples, not client work/results. Stored as .b64 text assets
(snapshot push is UTF-8 only), lazy-decoded to blob on tap; posters
load async. Source MP4/JPG beside the .b64 files locally.
