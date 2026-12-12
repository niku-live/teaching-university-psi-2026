# Final Presentation Guide (Deadline 3)

[← Checklist](checklist.qmd)

The Deadline 1 and Deadline 2 presentations were reviews: you showed requirements in your code. The final presentation is different. It's a **pitch**: you're presenting a finished product to people who might use it, fund it or join your team. The code is still checked - in your repository, in the video and in the questions afterwards - but the pitch itself is about the product.

## ⏱️ Format

The whole slot is at most **30-35 minutes** per team, and most of it is questions.

| Part | About | What happens |
|------|-------|--------------|
| **Pitch** | about 10 minutes | Slides + live demo from `main`. Every member talks. |
| **Questions** | the rest of the slot | Questions about the product, the requirements and the code. A random member may be asked to find something in the code, explain it, or make a small change. |

Rehearse with a timer. A pitch that runs over gets cut, and the part that gets cut is usually the ending - your value proposition.

## 🧱 A structure that works

You don't have to follow it exactly, but every good pitch answers these questions in roughly this order.

| # | Slide / part | Time | Answers |
|---|--------------|------|---------|
| 1 | **Hook** | 0:30 | Why should we listen? One concrete situation your user is in. |
| 2 | **Problem** | 1:00 | What's wrong today, for whom, and how do they deal with it now? This is the problem your team defined at the start of the course. |
| 3 | **Solution + value proposition** | 1:00 | Your app in one sentence, and why it's better than the alternatives (see [the value proposition page](examples/03-value-proposition.md)). |
| 4 | **Live demo** | 4:00 | One user's journey through the app, from start to "problem solved". Not a tour of every page. |
| 5 | **How it's built** | 1:30 | One architecture picture: front-end, API, database, CI, monitoring (and hosting, if you have it). Maybe one decision you're proud of. |
| 6 | **Quality** | 1:00 | Proof it works: tests and coverage, the CI checks on a PR, the live metrics moving after the demo. |
| 7 | **Team + what's next** | 1:00 | Who did what (one line each), what you'd build next, and the value proposition again as the last sentence. |

The times add up to 10 minutes. If you have less to say about a part, give the time to the demo.

## 👥 Every member talks

- Split the pitch so that every member presents a part. A natural split: the member who built a feature demos it.
- After the pitch, each member should be ready to say in two sentences what they built, and open one of their PRs.
- Don't hide a member who did less. I'll ask them questions anyway, so it's better that they prepare a part.

## 🖥️ The live demo

- **Show it from `main`.** Pull, build and start it before your slot. No switching branches, no "this is on Tomas's laptop".
- **Prepare the data.** Seed realistic data (real-looking names, not `test123`), and an empty account if you're showing sign-up.
- **Tell a story, not a tour.** "Ona is a first-year student with an exam on Friday..." and then do what Ona would do. Every click should move her closer to solving her problem.
- **Show the error handling once.** Enter something invalid on purpose and show the helpful message. It proves requirement 2 in five seconds.
- **End on the metrics.** After the demo, open the metrics or the dashboard and show that the numbers moved because of what you just did. It proves requirement 8 live.
- **Have a backup.** If the live demo fails, switch to your video at the same point and keep going. Know who restarts the app and how.

## 🧑‍🏫 Questions you can expect

About the product:

- Who exactly is your user? Did you talk to any of them?
- What do they use today instead? Why would they switch?
- Show me a user flow that wasn't in your demo.

About the requirements (any member):

- Show the CI checks on one of your pull requests. Which check is the extra gate? Show the branch protection setting.
- Where is the coverage report? Which important code is still not covered?
- What happens to the database when the app starts on an empty database?
- Where is this metric recorded in the code? What's the difference between live and ready?
- Open one of your PRs. What did the review change?
- Which SOLID principle does this class follow or break? Why is this service so big? What would you split?

About Deadlines 1 and 2:

- Anything from the earlier checklists can still be asked, and anything you promised to fix at Deadline 2 will be checked.

## ✅ Before you present

- [ ] `main` builds, the tests pass, the pipeline is green.
- [ ] The app starts from a **fresh clone** following the README, against an empty database (migrations run by themselves).
- [ ] The video is uploaded and linked in the README.
- [ ] The slides are ready, and the demo data is prepared.
- [ ] Every member knows their part of the pitch and can open their own PRs.
- [ ] You rehearsed the whole presentation at least once, with a timer.
- [ ] The backup plan is agreed: who switches to the video, who restarts the app.
- [ ] Bonus: the hosted URL works from a phone on mobile data, not only from your Wi-Fi.
