# Evidence

The problem in [problem.md](problem.md) makes three claims. This file shows the evidence for each one, and how strong it is.

## Summary

| Claim | Evidence | Strength |
|---|---|---|
| **Lots of people have this problem** | ~2.0M US weddings a year, 13 vendors each on average, 20–39% of couples hire a planner (published sources) | **Strong** |
| **Tasks really do get missed or doubled up** | Both survey respondents said yes, in their own words; my three real examples; industry advice names it as a common mistake | **Moderate** (small survey, n=2) |
| **It costs a lot of time** | Survey: weeks of back-and-forth per event. My 45-minutes-per-vendor estimate was *not* confirmed | **Moderate** for "weeks"; **unproven** for "45 minutes" |
| **TaskTie helps** | Classmate test showed the idea worked but the navigation was confusing; I redesigned it | **Early**: one test, not timed |

---

## 1. What research says
Every source below was opened and checked.

- About **2,011,044** US weddings in 2025. ([The Wedding Report](https://wedding.report/index.cfm/action/wedding_statistics/view/market/))
- Couples hire **13 vendors** on average (14 in 2022). ([WeddingPro](https://pros.weddingpro.com/blog/entrepreneurship/real-wedding-study-vendor-insights/), [The Knot](https://www.theknotww.com/press-releases/2023-tk-real-weddings))
- **39%** of millennial and **20%** of Gen Z couples hire a planner. ([WeddingPro](https://pros.weddingpro.com/blog/entrepreneurship/real-wedding-study-vendor-insights/))
- A planner spends **50–200 hours** per couple (one planner's estimate). ([Northwestern Mutual](https://northwesternmutual.com/life-and-money/wedding-planning-guide-10-questions-to-ask-a-wedding-planner))
- Planners "coordinate multiple meetings or events at the same time," and the work is "fast paced and demanding." Median pay is **$61,160** a year. ([BLS](https://www.bls.gov/ooh/business-and-financial/meeting-convention-and-event-planners.htm))
- "Assuming vendors will coordinate with each other" is a common mistake (opinion, no data). ([Sortra](https://sortra.com/common-wedding-vendor-coordination-mistakes/))
- **No published data found** on how often tasks are missed or double-claimed, how long vendor coordination takes, or what a missed task costs. That's why I ran my own survey.

## 2. What people who have it say
**Survey:** own survey, n=2, 3 questions ([quick-survey.md](quick-survey.md)).

**Who I sent it to:** 2 people who have planned events, but not weddings.
- **Limit:** they aren't my exact target user (solo wedding planners juggling 10–14 weddings).
- Their answers support the general problem of coordinating vendors for an event, but not my wedding-specific numbers.
- This is also why TaskTie is now "built for weddings, works for any event."

| Question | Response 1 | Response 2 |
|---|---|---|
| Has a task ever been missed or doubled up? | "Yes, it's easy when you have multiple priorities to forget or miss something, so writing things down and having systems is important. Accountability and learning from misses is critical." | "Yes. When things aren't assigned I've noticed that things either don't get done or too many people work on the same task at once." |
| How long do you spend emailing one vendor? | "Depends on if they answer the first time." Messages once a week unless critical, or sets up monthly calls. Keeps emails "kind, high level," with details on calls. "Always have a follow up email after a call." | "Probably over the span of 2 weeks for a big event." |
| Would a checklist that flags unclaimed tasks be useful? | "A clear project management software, multiple checkpoints and then someone to point out gaps or tradeoffs is critical for success." | "Yes." |

**What it tells me**
- **The problem is real.** Both said tasks get missed or doubled up. Response 2 described both of TaskTie's main flags in their own words: tasks that "don't get done," and "too many people work on the same task."
- **The flagging checklist is wanted.** One said "Yes." The other described what TaskTie does: software, checkpoints, and something that points out gaps.
- **My 45-minute figure was not confirmed.** Neither gave a number of minutes. Vendor communication happens over **weeks**, not one sitting.
- **Needs I hadn't planned for:** a steady contact rhythm, kind and high-level emails, checkpoints before the wedding, and learning from misses.

**What would tell me I'm wrong:** Planners say mix-ups happen "rarely" or "never," or they spend less than 15 minutes per vendor.
**Result: not wrong.** Both said mix-ups happen, and neither described coordination as quick.

**What I changed because of the survey**
- **Contact rhythm:** log emails and calls, see which vendors are due for a check-in, and get a reminder plus a ready-made follow-up email after every call.
- **Due dates before the wedding:** the app shows what needs to be done by when (8, 4, 2 and 1 weeks before).
- **Kinder emails:** the vendor email is now warm and high-level, with an offer to set up a call.
- **Lessons learned:** note what was missed after a wedding and add that task to every future wedding.
- **A wider audience:** built for weddings, works for any event with vendors.
- **Dropped an unsupported claim:** the website no longer says "~10 hours of emailing per wedding." It now uses the survey's "2 weeks of back-and-forth."

## 3. The app helps
**Test plan**
- **Who:** a classmate, November 17.
- **Task:** read the website, set up one wedding with 3 vendors, and fix one flagged task.
- **What I write down:** where they got stuck and how long it took.
- **What would tell me I'm wrong:** they can't find or fix the flagged task, or setup takes longer than emailing the 3 vendors.

**Results**
- **What they said:** the app felt "a little overwhelming." There were a lot of things to click into, and it was hard to tell where to go next.
- **Not recorded:** exact time, and whether they fixed the flag. I'll record both in the next test.
- **Result: inconclusive.** The feedback points to a navigation problem, not a sign that TaskTie doesn't help.

**What I changed after the test, and after my own review**
1. **Clear order:** numbered tabs (Home → 1. Vendors → 2. Tasks → 3. Timeline, plus Settings), each with one "Next →" button.
2. **Always clear which wedding you're in:** a wedding bar on every page with the couple, date and countdown, which also switches between weddings.
3. **A calmer Home page:** a countdown, the single next step, a "Road to the wedding" timeline of due dates, and only what needs fixing now.
4. **Tips only when wanted:** each page's instructions sit behind a small "?" button instead of always taking up space.
5. **Tasks in categories:** grouped and collapsible, with flagged tasks first, and you can add your own tasks and categories.
6. **A cleaner timeline:** grouped into parts of the day, with filters, and click-to-edit instead of a wall of input boxes.
7. **One font and tighter spacing** so it feels finished rather than spread out.

## 4. What's still unproven, and what I'd do next
- **Wedding-specific proof:** survey at least 3 working wedding planners, since my respondents planned other kinds of events.
- **Real time cost:** ask planners to track vendor coordination time for one wedding, to replace my 45-minute estimate with a measured number.
- **Does TaskTie save time?** Run a timed test with a second person: set up a wedding and fix a flag without help, compared against doing it by email.
- **Will vendors use the link?** Have one planner send a TaskTie checklist to a real vendor and see whether they respond.
