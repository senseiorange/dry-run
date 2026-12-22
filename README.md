# Dry Run

One place for your DSA practice. It connects your coding accounts, brings problems back just before you forget them, and makes you think before it helps.

![Today](docs/today.png)

AI can write the code. It can't sit your interview, and it can't notice for you that a problem is really a sliding window. Dry Run is built around that: think first, take the smallest hint that gets you moving, say honestly how it went, and come back later to prove you still know it.

## What it does

| | |
|---|---|
| **Home** | One screen: the next thing to do, what comes after it, one line from the coach, and a few numbers. Everything else is behind **Show details** and **More**. |
| **Accounts** | LeetCode, Codeforces, CodeChef, GeeksforGeeks and AtCoder in one year view, with totals and ratings. Usernames only. Problems from any other site can be added by hand. |
| **Self-repair** | Every site has two to four ways in. If one breaks, the next takes over. [How it works](#self-repair). |
| **Coach** | Reads your whole record, contests included, and says what will help most: which contest question is next for you, which missed problems are now solvable, whether you lean on solutions, where your rating is stuck, and where to learn it. Works from first day to master. |
| **Problem page** | On every problem page: a timer, a space to plan, a limits-to-complexity helper, and four hints that go from a question to a skeleton. SQL problems get SQL questions. Hints are locked on contest pages. |
| **Revision** | Every logged problem comes back on a schedule. You recall the idea without coding, then grade yourself. |
| **Your path** | A roadmap that fits you: a level for every pattern, what to do now, and the next problem at the right difficulty, with the reason. [How it works](#your-path). Guides for 24 DSA and 7 SQL patterns, with skeletons in C++, Java and Python. |
| **Any language** | Solves are tracked by language and by topic: DSA, SQL, Shell, Pandas, JavaScript or something else. |
| **AI helper** | Optional and off by default. Reads your plan and asks one question about it. [Why it can't give you the answer](#the-ai-helper). |
| **Moods** | Not feeling today's plan? Pick something comfortable, a puzzle, a boss fight or two minutes. |
| **Drill and Trace** | Name the pattern without coding, and run code by hand in a table. |
| **Progress** | How much you solve alone, your most common bug, languages, stamps, and problems won back. Never compared with other people. |
| **Group** | Optional. Up to 15 friends, a shared weekly goal and a fair weekly board, with no server. [How it works](#a-group-without-a-server). |
| **Another computer** | Optional Google sign-in keeps a copy in your own Drive and combines the work of both computers. Everything works without it. [Set it up](docs/GOOGLE-DRIVE.md). |
| **Backup** | Optional weekly file in Downloads, a monthly nudge to keep a copy elsewhere, and restore on the first screen after a reinstall. |
| **Themes** | 18 of them, from pure white to pure black, plus your own mix. |
| **Resources** | 12 places for DSA and 6 for SQL, matched to your level and aim, and the exact page to read for each pattern. |
| **Contests** | Your results by site, problems to go back to, and upcoming contests in your time zone, with a reminder half an hour before. |

## Self-repair

Sites change without warning. This is what happens then, in order:

1. **Another route.** An API fails, so the extension tries smaller queries, a mirror, a solved list or the public page. It remembers what worked and retries the usual route once a day.
2. **Doubt.** A solved count that suddenly collapses is treated as a misreading and ignored, unless it repeats three times.
3. **Nothing is lost.** If every route fails, your last numbers stay, retries slow down, and Setup says so. The coach, revision, drill and notes don't need the sites at all.
4. **Your own eyes.** Open your profile on that site and the numbers refresh from the page. If a verdict can't be read, the coach notices the word "Accepted" and asks you to confirm.
5. **One fix for everyone.** Addresses, patterns and field names live in [`rules.json`](rules.json). Edit it on the main branch, raise `version`, and every installed copy picks it up within about half a day. It is data only, limited to the sites the extension already uses, and checked before use.

**Step 5 is off until you set `REPO` in `src/config.ts`** to your repository, for example `'umang/dry-run'`.

It can't invent what a site stops showing. If all routes to a number are gone, that number waits for a new release.

## Your path

Every pattern has a level, like a chess rating, worked out from:

- contest ratings and solved counts on your connected sites, including how much each topic was practised;
- how logged problems went: alone, with a hint or from the solution, how long, and how many wrong submissions;
- revision and pattern drills.

The path then works in rounds. It brings every pattern to a basic level first, and raises the bar after that, up to the aim you chose. It picks problems you should solve about two times out of three. You can overrule it for any pattern.

There is no AI in this. The same history always gives the same path, it is free, it works offline, and every choice has a reason you can read. Your code is never looked at.

There is no last page. When every pattern clears the bar, the bar goes up. Past a strong level, six advanced topics open too: range queries, string algorithms, number theory, counting, advanced DP and advanced graphs.

It chooses from 3,183 LeetCode problems, 192 of them with our own hints, plus the rated Codeforces problem set, which refreshes every four days. LeetCode difficulty is taken from [zerotrac/leetcode_problem_rating](https://github.com/zerotrac/leetcode_problem_rating) (MIT), measured in real contests, and estimated for problems that were never in one.

`npm run simulate` compares it with a fixed roadmap on 400 invented students, over 80 problems each. The contest pros use a stand-in for the Codeforces list, and none of these are real people:

| Problems at a useful difficulty | Fixed | Your path |
|---|---|---|
| Beginner, no accounts | 24% | 74% |
| Middling, with accounts | 47% | 72% |
| Strong, with accounts | 35% | 72% |
| Contest pro, with accounts | 11% | 73% |

These students are made up, with rules we chose. It shows that the logic does its job, not that real people learn faster.

## A group without a server

Coding profiles are public, so every member's browser can read them and work out the same board. The list of people travels as a code that friends paste to each other.

- A problem is worth 1 to 11 points, by how hard it was for the person who solved it. Levels stay fixed for the week.
- Only the best five solves in a day count, each active day adds three, and Monday starts from zero.
- Nobody is shown as last. Places can be switched off, leaving only the shared goal.

Limits: a new member means sharing the code once more. LeetCode shows only the last 20 solves, GeeksforGeeks only a total, and no profile shows whether someone had help. Boards can differ a little until everyone's browser has checked. Don't use it for prizes or marks.

## The AI helper

It never writes to you. It reads your plan and returns three things: the id of a question from [`src/ai/questions.ts`](src/ai/questions.ts), a few words copied from your own plan, and a small input to try. Each is checked before it is shown, so there is no sentence in which an answer could leak.

An earlier version let the model write its own question behind a filter. The filter stopped every reply that named a technique, and then missed 15 of 16 that described the idea in other words. That is why the design changed.

| Worry | What we do |
|---|---|
| Cost | Runs free on your computer (Chrome's own AI, Ollama, LM Studio), or with your own key and a daily limit. One request gives up to three questions, and repeats are free. |
| Mistakes | It can't state anything, so it can't state anything false. It can still ask about the wrong thing, or miss a gap. **Test this AI** shows how good your model is on six plans with known gaps. |
| Privacy | Off by default. You see what will be sent before the first send, except our own notes, which would spoil the problem. Emails, links, phone numbers and keys are removed. Keys are stored apart from your data and only go to the address they were saved for. |
| Leaking | The answer has no way out. It also needs a real plan first, and stays shut on contest pages. |
| Leaning on it | A problem where you used it counts as solved with a hint. |

## Install

Chrome, Edge, Brave (version 111 or later):

1. Download and unzip the extension, or build it (below).
2. Open `chrome://extensions` and turn on **Developer mode**.
3. Choose **Load unpacked** and pick the folder that contains `manifest.json`.
4. Reload any problem tabs that were already open.

## Build

```sh
npm install
npm run check        # types, unit tests, build into dist/
npm run test:e2e     # the built extension in Chromium against stand-in sites and a stand-in AI
npm run check:skeletons  # compiles the C++, Java and Python skeletons
npm run demo         # demo/index.html, the dashboard with made-up data
npm run build:firefox  # dist-firefox/, builds but has not been tested yet
```

`test:e2e` needs Chromium: `npx playwright-core install chromium`, or set `CHROME=/path/to/chrome`.

## Privacy

There is no server, no account and no analytics. Everything is stored in your browser. See [PRIVACY.md](PRIVACY.md).

## Where the data comes from

| Platform | Source | Official? |
|---|---|---|
| Codeforces | Public API, then its mirror | Yes |
| LeetCode | The site's own GraphQL endpoint | No |
| CodeChef | Public profile page, and the site's contest list | No |
| GeeksforGeeks | The endpoints behind the public profile page | No |
| AtCoder | Public rating history, plus [AtCoder Problems](https://github.com/kenkoooo/AtCoderProblems) for solves | Community |

The unofficial ones can change without notice. Each lives in one file under `src/platforms`, so a repair is small. Check each site's terms before you publish a fork that makes more requests than this one.

### Known limits

- LeetCode shows only the last 20 solves in public. The rest fill in by themselves the next time you open LeetCode signed in, including problems solved on another computer. CodeChef's older pages are read during a sync.
- GeeksforGeeks and imported LeetCode history say what you solved, not when.
- Verdicts are noticed live on LeetCode, CodeChef and GeeksforGeeks. On Codeforces and AtCoder they arrive with the next sync. **I solved it** in the coach works everywhere.
- LeetCode counts days in UTC, so a solve just after midnight can land on the previous day.

## Contributing

New platforms, better hints and translations are all welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md).

MIT licence. Fonts: Anek Latin, Kalam and JetBrains Mono, all under the SIL Open Font License.
