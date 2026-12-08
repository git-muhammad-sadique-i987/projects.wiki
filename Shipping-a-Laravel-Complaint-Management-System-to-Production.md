
*A deployment case study, from a nervous first release to a calm, repeatable process.*

This is the story of how a small team took a Laravel based Complaint Management System (CMS), built for a government client in the maritime sector, from a working application into a stable production service. It covers the stack, the tooling, the problems that caught us off guard, and the deployment habits we built to ship new versions safely even before we had a formal CI/CD pipeline in place.

I worked on the deployment and release side of this project. The application itself was written by our developer, and a good part of what follows is about the handshake between those two roles, which turned out to matter far more than I expected.

---

## What the application does

The CMS lets staff register, assign, track, and resolve complaints for a large estate of residential units. It has three distinct audiences, and that shaped almost every technical decision:

1. An **admin panel** for the complaint office, with roles and granular permissions.
2. A **public portal** where residents raise and follow up on complaints.
3. A **mobile API** so field devices can register and submit complaints on the move.

---

## The stack

The application is a classic server rendered Laravel build. No SPA, no client side framework doing the heavy lifting, which kept the moving parts few and the hosting requirements modest.

| Layer | Choice |
|---|---|
| Framework | Laravel 12 |
| Language | PHP 8.2 |
| Database | MariaDB |
| Views | Blade templates |
| Styling | Tailwind CSS |
| Interactivity | Alpine.js |
| Asset build | Vite |
| Auth | Three separate guards (session, session, and token) for the three audiences |
| Notifications | Firebase Cloud Messaging through a custom channel |
| Hosting | A cPanel managed VPS |

A few of these deserve a note. Authorization is hand built rather than a package, with its own roles, permissions, and middleware. The exports and reports are also custom, generated on the client side rather than through a server side library. That kept server memory low, which matters on a single modest box.

Here is the shape of it at runtime.

<img width="900" height="340" alt="architecture" src="https://github.com/user-attachments/assets/13240b38-eca2-474b-bd84-bb263cf1146f" />

![Runtime architecture: three audiences reaching a Laravel application on a cPanel VPS, backed by MariaDB and Firebase Cloud Messaging](case-study-diagrams/architecture.svg)

---

## The toolchain

Nothing exotic here, and that was on purpose. The tools were chosen so that a two person team could move quickly without a platform team behind them.

- **Git and a private repository** for source control, with a dedicated release branch.
- **Composer and npm/Vite** for building the application and its assets locally.
- **cPanel and phpMyAdmin** for hosting, database work, and file management.
- **SSH** for the deployment commands on the server.
- **A remote desktop tool** for pair work on the server when needed.

One constraint from the hosting shaped the whole release process. The deploy user on the server had no access to Composer, npm, or root. It could not build anything. That meant the built vendor directory and the compiled front end assets had to travel with the code. We solved this by committing those built artifacts onto the release branch only, so a plain clone of a release tag produced a fully runnable application with nothing left to compile on the server.

---

## Deploying safely without a CI/CD pipeline

We did not start with automation. What we did have was a set of deliberate habits that gave us most of the safety a pipeline provides, at the cost of doing a few steps by hand.

**Immutable, tagged releases.** Every release was a version tag on the release branch. A tag is a fixed point. We always knew exactly what was live and exactly what we could return to.

**A blue green folder swap.** Rather than editing the live folder in place, we cloned the new release into a fresh staging folder next to it, prepared it fully, and then swapped the two folder names in a single quick move. The previous version stayed parked right beside the new one, so a rollback was another quick rename rather than a rebuild.

**Backups before every change.** A code and database backup went out before anything was touched, and we confirmed the database export was real before proceeding.

**Written hand-offs.** For each release the developer produced a short hand-off note. It named the version tag, stated plainly whether the database changed and how, and listed the first pages to test. This one document removed most of the guesswork and most of the risk.

The core sequence looked like this.

<img width="560" height="700" alt="deploy-flow" src="https://github.com/user-attachments/assets/6f4fb9a8-3a45-46c6-b106-d90513223b95" />


![The deployment sequence: tag, clone into staging, copy the live-only files, run the release SQL only when the schema changed, perform the atomic swap, rebuild caches in the live folder, then verify and keep the old folder for rollback](case-study-diagrams/deploy-flow.svg)

It reads simply, and on a good day it was. The interesting part is everything we learned by getting some of these steps wrong first.

---

## Problems we ran into

### The cache that pointed at a folder that no longer existed

Laravel can cache its configuration, routes, and compiled views for speed. Those caches bake in the absolute path of the folder they were built in. Early on we built the caches inside the staging folder and then renamed it, which meant every cached path suddenly pointed at a folder name that no longer existed. The site returned a 500 on every page.

The tell was unusual. The error log stayed empty, because even the log path in the cache pointed at the dead folder, so the application could not write down what was wrong. The fix was a simple ordering rule that we never broke again: rebuild the caches after the swap, inside the final live folder, never before.

### A door left open by the files that were not in Git

The application root was reachable directly by the server address, which is not how a visitor should ever arrive. Worse, because the code was deployed as a Git clone, the hidden Git folder sat inside the reachable area. Left alone, that folder can be used to reconstruct the entire source.

The protection for this lived in a web server config file that, by its nature, was not part of the repository, so every fresh clone dropped it. Our fix had two parts. First, we committed a hardened version of that config into the release branch so a clone always brought it along. Second, we added a path based rule that properly blocked access to the hidden Git folder, since the older filename based rule did not actually cover it. After that, a quick set of security checks became a fixed step at the end of every deploy.

### A missing PHP extension that only failed in production

One release added bulk import from spreadsheet and CSV files. It worked perfectly on the developer machine and returned a server error the moment it touched the live server. The cause was not in the code at all. The server was missing a standard PHP extension that Laravel uses to inspect uploaded files, so the upload failed during validation before the import logic ever ran. That is why every file type failed the same way.

Installing the extension fixed it immediately, with no redeploy. We also hardened the code to validate uploads by file extension, which does not depend on that server component, so the same class of problem could not return.

### Schema changes that did not travel the way code does

This project taught me a distinction I now treat as a rule. Code is cumulative. If you deploy version four, you automatically get everything from versions two and three inside it. The database is not cumulative in the same way. Each release that changed the schema shipped that change as a manual SQL script, and those scripts had to be applied in order, one per release.

We hit this exactly when we deployed a release that skipped two intermediate versions. The target release assumed the intermediate database changes were already in place. They were not, because we had never deployed those middle versions. The answer was to run the SQL from every skipped release in sequence, not just the latest. Once we understood it, it was easy. Before we understood it, it was a trap waiting to happen.

### Real data that behaved nothing like test data

At one point the client imported the full estate of over thirteen thousand residential units. Almost immediately the complaint registration screen slowed to a crawl. The screen was loading every single unit into a dropdown on the page, and the database was scanning the whole table each time because the columns it filtered on were not indexed. With a handful of test records this was invisible. With thirteen thousand real ones it was painful.

The fix came in two layers. Adding the right database indexes made the queries fast. Replacing the giant dropdown with a type to search field, backed by a small endpoint that returns only a few matching results, removed the need to load everything at all. That second change is the one that actually scales.

### A permissions bug hiding in helpful logic

A later release addressed a subtle authorization fault. The permission check had a well meaning fallback that granted a sub permission whenever its parent module was granted. The intent was convenience. The effect was that an administrator could not switch a sub permission off while leaving the parent on. Simplifying the check to an exact match fixed it cleanly and made the whole permission model easier to reason about.

---

## What surfaced at each release

Every release taught us something, and most of the lessons arrived after go live rather than before it. Laid out together, the pattern is clear.

| Release | Focus | What surfaced |
|---|---|---|
| First production release | Status data model change | The schema change needed careful handling to avoid touching real records |
| Patch | Import fix attempt | The first diagnosis chased the wrong cause |
| Feature release | Bulk import and search | A missing server extension and a slow, unindexed screen, both found live |
| Combined feature release | Sub categories and workflow | Deployment steps in the hand-off did not match the live setup |
| Patch | Role permissions | A permission fallback that prevented fine grained control |

The honest summary is that our client was often the first to find these issues, because production was effectively doubling as our test environment. That realization is what pushed us toward a proper pipeline, which I come back to at the end.

---

## Lessons learned

**Verify the environment, not only the code.** Several of our hardest problems were not bugs in the application at all. They were differences between the developer machine and the live server. A missing extension, a dropped config file, an absent index. The code was innocent every time.

**Treat the database as its own release track.** Code changes carry their history with them. Database changes do not. Writing down exactly which SQL runs, in which order, and keeping those scripts safe to run more than once, removed a whole category of mistakes.

**Real scale data finds what test data hides.** Nothing on the developer machine hinted at the dropdown problem. Thirteen thousand real records found it in seconds. Where you can, test against production like volumes.

**A rollback you have never rehearsed is a hope, not a plan.** We could always revert the code. We had never practised doing it calmly. The plan is only real once you have walked through it before you need it.

**A good hand-off is worth an hour of meetings.** The single most valuable artifact in the whole process was a short, honest release note from the developer. Version, database change yes or no, pages to test. That small discipline prevented more incidents than any tool.

**Security regressions hide in the files that are not in your repository.** The config that protected the application was invisible to Git, so it quietly disappeared on every deploy until we brought it into the repository and added a verification step.

---

## The way forward

The habits above carried us a long way, but the recurring theme is unmistakable. Too many issues were caught in production, by the client, rather than before release. The next step is to close that gap with a lightweight pipeline, and the encouraging part is that most of the foundation already exists. We already tag releases, we already have a fast and safe swap, and we already back up before every change.

What remains is to add two things. A staging environment that mirrors production, where the client can sign off on a release using real scale data before it goes live. And an automated test stage that runs on every change, seeded first with a test for each bug we have already met, so none of them can quietly return.

<img width="880" height="240" alt="pipeline" src="https://github.com/user-attachments/assets/81dcfbe5-7e38-47b7-a652-c3cac52c5a19" />

![The proposed pipeline: a developer commit passes automated tests, then staging with client sign-off, then production, with the ability to roll back in seconds](case-study-diagrams/pipeline.svg)

Nothing about this requires a re-platform or a new stack. It is one new environment and one new habit. The goal is simple to state. Production should be the place a release lands, not the place we discover its problems.

---

## Closing thought

The most useful thing this project gave me was not a tool or a script. It was a way of thinking about releases as a repeatable, reversible process rather than a series of careful one off events. The tooling can always be added later. The mindset is what turns a nervous deploy day into an ordinary one.
