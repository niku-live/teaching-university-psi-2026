# 1. A short video (4 to 6 minutes) shows how the application works

[← Checklist](../checklist.qmd) · [Index](README.md)

## What it means

- A **4-6 minute** video of your application: its main features and user flows, shown the way a user would use them.
- It **can** also show key architectural and code design decisions. Optional, and keep it short - a minute at most.
- It's uploaded to **YouTube** (public or unlisted, not private) and **linked in your README**. Only YouTube links are accepted: no other hosting services and no video files.

Think of it as a **hackathon pitch**, not a manual. Its job is to **sell the idea**: a viewer who has never heard of your app should want to try it by the end. That takes a hook in the first seconds, a story instead of a feature list, and a few fun or memorable moments - humour, a surprise, a satisfying "before and after".

The video is also what people will see of your project after the course: a future employer looking at your GitHub, a friend you send the link to. Make it the version you'd want them to see.

## ✅ Good: a pitch that fits in 5 minutes

| Time | Part | Example |
|------|------|---------|
| 0:00-0:20 | The hook: the problem, shown | A short acted scene: 23:00, an exam tomorrow, a group chat with 214 unread messages, nobody to study with. |
| 0:20-0:40 | The solution in one sentence | "With StudySpot, you'd have found a study group in a minute." Cut to the app. |
| 0:40-3:30 | The main user flow, as a story | Ona signs up -> picks her course -> finds a session -> joins it -> Lukas, the organizer, sees her on the list. Show both screens side by side for the "wow" moment. |
| 3:30-4:15 | A second feature, or the error handling | Creating a session, a full session, what happens offline. |
| 4:15-4:45 | How it's built (optional) | One architecture diagram: React, ASP.NET API, PostgreSQL, CI, metrics. |
| 4:45-5:00 | A memorable ending | Back to the opening scene: this time the group chat says "see you at 18:00, room 401". Who it's for, the team, and what's next. |

**Recording tips**

- Record from the final `main`, after the features are frozen. Re-recording is cheaper than editing around a bug.
- Use a full-screen browser at a readable zoom (125-150%), with bookmarks bar and notifications hidden.
- Use realistic data. `asdf` and `test test` look unfinished.
- Sound matters more than picture: a quiet room and a headset microphone. Subtitles are a bonus.
- Free tools: OBS Studio for recording, DaVinci Resolve or Clipchamp for cutting. You don't need special effects - a good story, a bit of humour and clean cuts sell more than animations.
- Watch a few hackathon demo videos (on Devpost, or search YouTube for "hackathon winner demo") to see how short pitches keep people watching.
- Several members can narrate the parts they built.

## ❌ Bad

- **A dry tour.** A silent screen recording that clicks through every page in menu order. Nobody watches it to the end, and it doesn't sell anything.
- **A code tour.** Nine minutes of scrolling through `Program.cs`. The video is about what the app does.
- **No sound and no captions.** The viewer can't tell what's happening or why.
- **Too short or too long.** A 90-second clip doesn't show enough; 12 minutes means nobody watches it to the end. The requirement says 4-6.
- **Showing what doesn't exist.** Mock-ups or "coming soon" screens presented as features.
- **A private link, or a file.** "Video unavailable" on presentation day, or a `.mp4` in the repository. It must be a YouTube link: open it in a private browser window to check.

## Common mistakes

- Recording a week early, then changing the UI, so the video shows an app that no longer exists.
- Forgetting to put the link in the README.
- A video that shows the login page for a minute and the main feature for ten seconds.

## Questions you may be asked

- Why did you pick this flow for the video?
- Something shown in the video: who built it, and how does it work?
- The architecture slide in the video: where is each box in your repository?

## Further reading

- [presentation-guide.md](../presentation-guide.md) - the pitch has the same story; the video can be your backup if the live demo fails.
