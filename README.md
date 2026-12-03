# TaskTie

**Every task, tied to a vendor.**

TaskTie is a vendor checklist for wedding planners. It shows who's doing what and when on the wedding day, and flags any task that no vendor claimed, that two vendors claimed, or that has a time conflict. It's built for weddings, but it works for any event with vendors.

MGMT 342 · Module 4 Build

---

## The story in one minute
1. **The problem** ([problem.md](problem.md)): solo wedding planners spend weeks going back and forth with about 13 vendors per wedding, and tasks still slip through. Who moves the guests to dinner? Who fills the water glasses? Why are photos booked during the license signing?
2. **The evidence** ([evidence.md](evidence.md), summarized in [one-pager.pdf](one-pager.pdf)): published data on how many weddings and vendors there are, plus my own survey and a classmate test. It's honest about what's proven and what isn't.
3. **The app** ([app/](app/index.html)): the fix. Vendors confirm their tasks from one checklist link, TaskTie flags the gaps, and the day-of timeline builds itself.
4. **The website** ([website/](website/index.html)): explains the problem and the app, built from [web-page.md](web-page.md).
5. **The video** ([media/ad/tasktie-ad-30s.mp4](media/ad/tasktie-ad-30s.mp4)): a 30-second ad showing the late-night planning chaos, then the same wedding day running smoothly.

All four use the same three real examples (guests to dinner, water glasses, photos vs. license) and the same colors, so they tell one story.

---

## How to run it
No install, no account and no internet needed. Unzip the folder first.

### The web app
1. Open the `app` folder and double-click **`index.html`**. It opens in your web browser (Chrome, Edge, Safari or Firefox).
2. Click **Load demo weddings** to see two example weddings with real problems already in them. Click it again (now **Remove demo weddings**) to clear them.
3. Click a wedding, then follow the tabs in order: **Home → 1. Vendors → 2. Tasks → 3. Timeline**. Click **?** on any page for tips.
4. **To see what a vendor sees:** on the Vendors tab, click **Open checklist** next to a vendor. Confirm a task there, then come back. The planner's view updates.

**On a phone:** open the live link below on your phone, or narrow your browser window. The layout adjusts to a phone screen.

Your data is saved in your own browser only, so nothing is sent anywhere.

### The website
Double-click **`website/index.html`**, or **`index.html`** in the main folder. Its buttons open the app, and the video plays on the page.

### The video
Double-click **`media/ad/tasktie-ad-30s.mp4`**. It's 30 seconds, square, with music.

### Live versions (optional)
- **Website:** https://hannahcaruso.github.io/TaskTie/website/
- **App:** https://hannahcaruso.github.io/TaskTie/app/
- **Video:** https://hannahcaruso.github.io/TaskTie/media/ad/tasktie-ad-30s.mp4

---

## What I decided, and why
Claude did the building. These choices were mine, and most came from testing and feedback.

- **The problem comes from my own field.** I gave the three real wedding-day mix-ups, the number of weddings and vendors a planner juggles, and how planners handle it today.
- **I wrote the vendor task list** ([vendor-task-checklist.md](vendor-task-checklist.md)): 12 vendor types, 90+ tasks, and a "Gaps to assign" section for jobs everyone assumes belong to someone else. The app is built on it.
- **I changed the plan when the survey disagreed with me.** My 45-minutes-per-vendor estimate wasn't confirmed, so I dropped it from the website and replaced it with what the survey showed: weeks of back-and-forth. The survey also led to four new features (contact rhythm, due dates, kinder emails, lessons learned).
- **I widened the audience.** My survey respondents planned other events and had the same problem, so TaskTie became "built for weddings, works for any event."
- **I simplified the app after a classmate found it overwhelming:** numbered tabs, one "Next →" button per page, tips hidden behind a "?", tasks in categories, and a wedding bar so you always know whose wedding you're working on.
- **I asked for a countdown and a "road to the wedding"** so a planner sees what needs to be done by when, instead of a page of numbers.
- **Look and feel:** I chose the lime green, berry pink and honeydew colors, larger readable text with a text-size control, elegant Playfair headlines on the website, and one clean font in the app and video.
- **Pricing:** free for the first 3 weddings, then $29/month.
- **The ad:** I chose to show the planning behind the scenes first, then the wedding day where it pays off, ending as a square video with music.

**How it was built:** with Claude Code. Agents researched and checked every source, built the app, website and video, and tested each change in a real browser on desktop and phone screen sizes.

---

## What's in this folder
| File or folder | What it is |
|---|---|
| [app/](app/index.html) | **The web app** (one file, runs in any browser) |
| [website/](website/index.html) | **The website** |
| [media/ad/](media/ad/) | **The video:** the final MP4, an interactive version of the ad, its audio, and scene stills. Music: "Fun at the Farm" from Mixkit. |
| [one-pager.pdf](one-pager.pdf) | **Business case on one page** (also [one-pager.html](one-pager.html)): problem, market, cost, evidence, solution, business model, risks |
| [problem.md](problem.md) | **Business case:** who has the problem and what it costs |
| [evidence.md](evidence.md) | **Business case:** research, survey, app test, and what's still unproven |
| [solution.md](solution.md) | How TaskTie solves the problem, features, pricing, risks |
| [web-page.md](web-page.md) | The website copy and design spec the website is built from |
| [ad-script.md](ad-script.md) | The script for the video |
| [vendor-task-checklist.md](vendor-task-checklist.md) | My vendor task list that the app is built on |
| [survey.md](survey.md), [quick-survey.md](quick-survey.md) | The survey questions (the full version and the 30-second one I sent) |
| [CLAUDE.md](CLAUDE.md) | The project rules I gave Claude, such as "every claim must trace back to evidence" |
