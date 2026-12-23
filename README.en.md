# Capital Raise Tracker (Demo)

[中文](README.md) | English

A deal management system for corporate advisory teams running private capital raisings. It tracks each deal from origination through launch, investor marketing and completion, together with the follow-up status of every investor.

## Try it

**[Open the demo](https://hqlang24.github.io/capital-raise-tracker/?lang=en)**. No sign-up or login is needed. You can switch between English and Chinese at the bottom right.

It is a single HTML file with the data built in. Your changes are saved in your own browser only, and "Restore data" at the bottom right undoes them. File upload, download and AI generation need a server, so they are not available in this version. You can also download it from its [file page](https://github.com/hqlang24/capital-raise-tracker/blob/main/index.html) and open it without an internet connection.

There is also a [version with a server and database](https://capital-raise-tracker-app.vercel.app/login?lang=en). Select "Enter the demo" to start. Its data is shared by every visitor and restored once a day.

Three things to try:

1. In Roadshow Calendar, add a meeting and choose Riverside Industrial Fund as the investor to see the clash alert.
2. In All Deals, open BlueSpike Bio to see the 12-stage process, investor list and documents.
3. In Investor Matching, see how deals and investors are paired.

All data is fictional. Please do not enter real information.

> This repository presents the product and does not include source code (index.html is a compiled file). All companies, investors, people and amounts in the screenshots are fictional. If you would like to see the code, email me at [hqlang242023@gmail.com](mailto:hqlang242023@gmail.com) and I will arrange access.

![Dashboard](screenshots/en/dashboard.png)

**Demo** (about 70 seconds, plays automatically): from the dashboard, a deal page and its investor list to the scheduling clash alert and the sector weekly. All data shown is fictional.

![Demo](videos/demo-en.gif)

For a sharper picture, [download the MP4](https://github.com/hqlang24/capital-raise-tracker/raw/main/videos/demo-en.mp4).

## My role

I built this product on my own. I identified the problems at work, mapped the business process, and then handled product design, development, launch and ongoing maintenance.

Each problem I saw led to a specific part of the system:

| Problem | What I designed |
|---|---|
| The process was complex, and nobody could easily see where a deal stood | A 12-stage process in which every stage has an owner, a deadline and completion criteria. The deal page shows the current stage and the next step |
| Information was scattered across an online document, which made teamwork hard | Deals, investors, meetings, tasks and documents sit in one system and link to each other. Each person sees the deals they work on |
| Meetings clashed | Meetings go into one roadshow calendar. Adding a meeting checks for two kinds of clash: the investor already has a meeting within 7 days either side, or an attendee is in another meeting at the same time |
| Information was lost when someone left | Contacts, follow-up notes, meeting minutes and documents belong to the deal or the investor, not to an individual. Once the deal team is updated, the new member can see the earlier records. A reason is required whenever the team stops pursuing an investor |
| Senior staff needed to review key decisions | An approval centre. Launching a deal before its documents are complete, or dropping a deal, requires a written reason and an administrator's approval. Turning down an early launch must also be explained |

I also built a dashboard and a risk centre that bring together stale deals, missing documents and outstanding feedback. After the core process was complete, I went on to add investor matching and the sector weekly.

## The problem

While working on a deal team, I saw how complex the capital raising process was and how scattered its information had become. Deals, investors and follow-up notes all lived in a shared online document that people updated by hand, and it was hard to work on together:

- Documents and data were messy, so it was difficult to see where a deal stood or what came next.
- Meetings clashed. Two colleagues could each book the same investor, or a meeting could be set when someone who needed to attend was not free.
- When someone left, handing their files to the next person was awkward and information got lost.

I wanted to replace that document-based process with a tool that was more visual and better structured.

## Main features

### Deal process

The process has 12 stages, split into pre-launch and post-launch. Each stage has an owner, a deadline and completion criteria. Post-launch stages open only after launch is approved. Stage names follow the Australian private capital raising process.

| Step | Stage | Chinese |
|---|---|---|
| 1 | Deal Origination | 项目录入 |
| 2 | Investor Readiness | 资料收集 |
| 3 | Market Sounding | 机构验证 |
| 4 | IM & Data Room | 资料包及补充材料 |
| 5 | Launch Approval | 立项判断 / 审批 |
| 6 | Investor Marketing | 正式路演 |
| 7 | Management Presentations | 线下拜访 / 高管访谈 |
| 8 | Term Sheet | TS |
| 9 | Due Diligence | 第三方尽调 |
| 10 | IC Approval | 投决 |
| 11 | Subscription Agreement | SPA |
| 12 | Completion | 交割 |

![Deal detail](screenshots/en/detail.png)

### Investor list

Each deal has its own investor list, grouped into Active, Candidates and Passed. Investors that are overdue, due today or not yet scheduled are counted separately.

![Investor list](screenshots/en/pipeline.png)

### Deal list

Filter and sort by stage, sector, team member and priority. Deals that are on hold or closed out are kept apart from active ones.

![Deal list](screenshots/en/projects.png)

### Roadshow calendar

Meetings appear by day, week, month or list and can be filtered by investor and deal.

![Roadshow calendar](screenshots/en/roadshows.png)

**Scheduling clash alert:** as someone fills in a meeting, the system checks every deal, shows any clash in the form, and asks for confirmation before saving. It looks for two things:

- The same investor already has a meeting within 7 days either side.
- An attendee has another meeting at the same time.

If the clashing meeting belongs to a deal the person cannot open, they see only the time and who booked it, never the deal name. That avoids double booking without exposing other deals. I added this feature while preparing the demo version.

![Scheduling clash alert](screenshots/en/clash.png)

### Added later

Once the core process was in place, I built two more features on top of it.

**Investor matching** works in both directions: find investors for a deal, or deals for an investor. It compares investment focus, funding round and past follow-up records, then shows the reasons for each suggestion and what to verify first. Investors that have already declined a deal are not suggested for it again.

**Sector weekly** is a weekly digest of financing activity, produced with web search and a large language model. It covers financings, active investors and suggested follow-ups.

![Sector weekly](screenshots/en/weekly.png)

The system also includes an investor database, document tracking, a task centre and a risk centre.

## Design decisions

- **Stages come from business records.** Roadshow and investor activity moves a deal's current stage forward. Term Sheet and later stages count only when someone has recorded them, so the system does not jump ahead.
- **Permissions are checked again on the server.** Team members see only the deals they work on. Key actions are validated in the API as well as hidden in the interface.
- **Files bypass the application server.** The browser uploads directly to object storage with a presigned URL, and the server checks the file size before creating a record.
- **AI is optional.** Deals, investors and roadshows all work without a model key.
- **One codebase, two languages.** Switching to English also converts Chinese amount units into RMB millions and billions.

## Tech stack

Next.js (App Router), TypeScript, Tailwind CSS, Prisma, MySQL, Tencent Cloud COS and the DeepSeek API. The live demo runs on Vercel with a Neon Postgres database.
