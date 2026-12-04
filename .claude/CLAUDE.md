# Project notes for Claude

This repo is the public site jthrashercompanies.com (GitHub Pages). Each
top-level folder is a separate mini-site. Files under dot-folders such as
`.claude/` and `.agent-graph/` are not published.

## Public site safety (John, 2026-11-25)

This repo, every branch and every past commit are public. Nothing published
here may compromise John's local machines or accounts:

- No local machine details: absolute paths (`/Users/…`, `/Volumes/…`),
  computer or drive names, local script names, or links to files that exist
  only on John's computers. Publish the file into the repo or leave it out.
- No account numbers, balances, positions, orders, private emails, API keys,
  tokens or passwords, and nothing from the private alpha-screener repo.
- No `.DS_Store`, `.env`, key or password files (`.gitignore` blocks them).
- Run `bash tools/public-check.sh` before every push to `main`. CI runs it on
  every push (`.github/workflows/public-check.yml`) and fails on a hit.
- Pages generated on John's Mac (such as the Quest tracker) get the same check
  before they are pushed.

## Business card addresses (John, 2026-11-27)

John: "add a qr code to the business card that takes them to our website, and
remember to update this if/when we change to a different website". The same
evening he asked for a shorter printed address ending in `/localmotive`.

Two addresses are printed on the card. Printed cards cannot be changed, so both
must keep working:

- **The printed text** ends in `/localmotive`. It is typed by hand and arrives
  here as `/localmotive` (the service page, `localmotive/index.html`).
- **The QR code** ends in `/card/`. It arrives here as `/card/`. That page
  (`card/index.html`) only forwards the visitor to the current page.

Both are printed on the short domain `jthrasherco.com` (registered 2026-11-27),
which redirects every address to the same path on this site. The redirect is
set at the domain's DNS provider, not in this repository.

Rules:

- Never delete, rename or move `card/` or `localmotive/`. `local/` was the page's
  first address and forwards to `/localmotive/`; keep it too.
- `404.html` sends mistyped forms (capital letters, a hyphen, a doubled path) to
  `/localmotive/`. Keep that script if the 404 page is ever redesigned.
- **Whenever the business website moves** (a new page, a new domain), keep
  `/localmotive/` and `/card/` working: make them forward to the new place in the
  same change, then type the printed address and scan the QR code to test.
- Tell John if the short domain printed on the card is ever to be dropped or
  left to expire, or if this site is to move off jthrashercompanies.com before
  the short domain's redirect has been pointed at the new place: the printed
  cards would stop working.

## Which session is this? (John, 2026-11-27)

John works in three sessions and sometimes starts work in the wrong one. He
asked for a tripwire in each of them:

- **1 · HEDGE FUND (trading)**: investing and markets.
- **2 · LOCAL MOTIVE (Google biz) + website**: the Local Motive service (the
  Google Business Profile work), its business cards and this website. These
  belong together in one session.
- **3 · SALES**: his sales work.

Find out which session you are from the session's own title (ask for this
session's details if you have a tool for it; otherwise ask John once). When
John starts work that belongs in another session, the first line of the reply
says which session it belongs in and asks whether to switch or carry on here;
do the work only after he answers. A quick question that can be answered in a
line or two is simply answered, with the same one-line note.

## Standing reminder: Local Motive (John, 2026-11-25; moved here 2026-11-27)

John: "let's really build on this idea. don't let me forget about this idea.
remind me about it everytime i visit this project unless i specifically tell
you to stop." On 2026-11-27 he asked for the reminder to live with the Local
Motive work instead of the trading project.

In the session titled **2 · LOCAL MOTIVE (Google biz) + website**, open the
first reply of every conversation with John, and the first reply of each new
day he writes, with one or two lines on Local Motive: where it stands and what
is waiting on him. Other sessions do not give this reminder.

From 2026-11-28 (John: "put all those changes into effect"), the reminder opens with the outreach
count: "Checks delivered this week: N; total N of 15." Until 15 free checks are in owners' hands,
Claude proposes no new builds, reviews or research for Local Motive unless John asks; the plan is
`ideas/plan-2026-11-28-will-they-diy.md` in the alpha-screener repository.

The status is kept in the private notes file `ideas/local-audience.md` in the
alpha-screener repository, which that session has attached. Keep that file
current, and never copy its contents into this public repository. Stop only
when John specifically says so; then remove this section and note the date in
that file.

## Working practice: critical thinking (John, 2026-11-29)

John, about Addy Osmani's X article "Critical thinking when agents do the work"
(Nov 3, 2026): "take this in and commit it to memory and practice", and he
asked for it in every session. The point: John can hand Claude the work and
much of the checking, never the accountability, so Claude makes his checking
easy and honest. In every session on this repository:

- **Expect first, define "done" first.** Before non-trivial work, write down
  the expected result and what will count as done, before seeing the result.
  Say plainly when the result differs.
- **A green check proves one thing.** When a decision rests on a passing
  check, say in one clause what it did not prove. Example: a clean
  `tools/public-check.sh` means no known pattern matched, not that nothing
  private is in the change, so read the diff as well. A test written with
  the same mistake as the work still passes.
- **Evidence before summary.** Read the raw output, the rendered page or an
  agent's raw return before any summary. Before anything goes to a customer or
  onto the site, recheck the prices, quantities, dates, names and claims it
  rests on against their source.
- **Fresh eyes on what others will see.** A customer quote or proposal, a page
  or claim published on the site, and anything with legal or listing-rule
  weight gets a fresh-context review before it goes out, given the source
  files, not a summary.
- **Decisions made, one thing not checked.** Work that leads to a decision
  or goes to other people lists the decisions Claude made for John (defaults,
  scope, a requirement it reinterpreted) and names the most important thing
  not checked; when it matters, ask John for a real look.
- **Record the miss.** When John or a check catches a Claude mistake, the why
  goes the same day into a test (for example a public-check pattern) or into
  these notes; a hook only with John's yes.
- **Briefing agents (misses recorded 2026-12-03).** Give subagents rules that
  can all be followed at once: a brief that asked for home-state tax research
  but forbade the state's name in searches led agents to send the state's name
  anyway (nothing else about John). Decide up front which generic terms may go
  out. When a brief lists John's assets, also ask for options that do not
  depend on them: an asset list anchored a business-ideas run on one niche, so
  one unchecked fact (his employment terms) could sink most of the shortlist.
  Check every proposed test's pass and kill lines against the base rates it
  cites: a plan set cold-email targets 10 to 70 times the reply rate it quoted,
  so its kill line would have fired whatever the real demand.
- **Business-idea plans (misses recorded 2026-12-03, round 2).** Size a test on
  the sourced rate and show a generous assumption only as upside: a plan used an
  unsourced 1-in-3 positive-reply share where a sourced 14.1% existed, so its test
  needed about 5x demand to pass. A quote check that compares a value with a quote
  the same model wrote proves nothing; check quotes against stored raw source text
  (WebFetch paraphrases). Cold email facts: CAN-SPAM needs a postal address in
  every email, and a registered USPS PO box counts (16 CFR 316.2(p)); a virtual
  mailbox instead needs USPS Form 1583 signed in person or on live video; Google
  Workspace's use policy forbids unsolicited mass solicitation; the Gmail
  connector cannot send from an alias. Fencing connectors per scheduled task does
  not fence API keys saved on a cloud environment: the proxy adds them to every
  session there. A pass line must be something a real buyer is allowed to do: a
  round-6 plan required a 50% deposit from public bodies, some of which are barred
  from paying in advance (New Mexico's procurement code), so accept a purchase
  order too. On 2026-12-04 an agent's final output wrote the deposit-only line
  again although its brief gave the purchase-order option: check agent output
  against rules already fixed. The same day, a ramp model Claude sent John used
  an unsourced 0.5x second-email reply rate and an estimated 20,000-official
  list as its central case; the sourced 0.3x and a 16,000 sample count cut
  year 7 from about $1,240 to about $800 a month. Every input in a central case
  needs a source or a label saying it is assumed. Also check each central input
  against the plan's own conditions: the 16,000 count included school districts
  the plan's conditions would mostly not email; the well-matched list (about
  6,500) cut year 7 to about $830, and a fresh reviewer, not Claude, caught it.
  A model must enforce the plan's own limits: the ramp model let second emails
  repeat without limit, and when Claude added a limit it read the source's
  "stop at two" as two second emails, when the source counts every attempt
  (one second email). Reviewers caught both; year 7 fell to about $330-960.
- **Don't turn an inference into John's rule (miss recorded 2026-12-03).** For
  four rounds Claude treated cold email as against John's rules when he had only
  ruled out calls, and accepted about 65% autonomy against his "at or near 100%"
  without asking. Two more readings were later filed as his rules: "no calls
  ever" (his answer may have ruled out selling to his route, not calls) and "no
  single-location local businesses" (Claude's reading). When a constraint is
  inferred, or a requirement cannot be met, put it to John as a question instead
  of deciding it for him, and quote his words, not Claude's paraphrase. Asked on
  2026-12-03 whether selling "by myself" includes calls with buyers who ask to
  talk, John answered "One yes": calls are fine.
- **Research that only checks one way (miss recorded 2026-12-03).** Every
  fact-checker was told to refute; all 19 scores fell and none rose. Give each
  finalist an advocate pass too. Use a base-rate source's segment figures (Belkins'
  0.45% cold-email average hides government 1.21% and education 1.37%, shown only
  in a chart image). Judge every option on one yardstick with the same costs.

## How to approach work

- For multi-step tasks, use the `agent-graph` skill
  (`.claude/skills/agent-graph/`) **on your own judgment**. The user should
  not have to ask for it. The skill says when it applies and when to skip it.
- For small tasks, just do them and verify them.
- A light version for Claude Cowork is in `.claude/cowork/agent-graph-lite/`.
  The user uploads it as a skill in the Claude app; it is not used here.
