# 1. A short video (4 to 6 minutes) shows how the application works

[← Checklist](../checklist.qmd) · [Index](README.md)

## What it means

- A **4-6 minute** video of your application: its main features and user flows, shown the way a user would use them.
- It **can** also show key architectural and code design decisions. Optional, and keep it short - a minute at most.
- It's uploaded to a public video service (YouTube, unlisted is fine, or Vimeo) or given as a file, and **linked in your README**.

The video is what people will see of your project after the course: a future employer looking at your GitHub, a friend you send the link to. Make it the version you'd want them to see.

## ✅ Good: a structure that fits in 5 minutes

| Time | Part | Example |
|------|------|---------|
| 0:00-0:20 | The problem | "Before an exam, first-year students look for study partners in five different group chats." |
| 0:20-0:40 | The solution in one sentence | "StudySpot shows the open study sessions for your course, and you join one in a minute." |
| 0:40-3:30 | The main user flow | Sign up -> pick a course -> find a session -> join it -> the organizer sees you on the list. |
| 3:30-4:15 | A second feature, or the error handling | Creating a session, a full session, what happens offline. |
| 4:15-4:45 | How it's built (optional) | One architecture diagram: React, ASP.NET API, PostgreSQL, CI, metrics. |
| 4:45-5:00 | Who it's for, what's next | "Built by team X for VU first-years. Next: notifications." |

**Recording tips**

- Record from the final `main`, after the features are frozen. Re-recording is cheaper than editing around a bug.
- Use a full-screen browser at a readable zoom (125-150%), with bookmarks bar and notifications hidden.
- Use realistic data. `asdf` and `test test` look unfinished.
- Sound matters more than picture: a quiet room and a headset microphone. Subtitles are a bonus.
- Free tools: OBS Studio for recording, DaVinci Resolve or Clipchamp for cutting. A plain recording with a voice-over is enough - no special effects needed.
- Several members can narrate the parts they built.

## ❌ Bad

- **A code tour.** Nine minutes of scrolling through `Program.cs`. The video is about what the app does.
- **No sound and no captions.** The viewer can't tell what's happening or why.
- **Too short or too long.** A 90-second clip doesn't show enough; 12 minutes means nobody watches it to the end. The requirement says 4-6.
- **Showing what doesn't exist.** Mock-ups or "coming soon" screens presented as features.
- **A private link.** "Video unavailable" on presentation day. Open the link in a private browser window to check.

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
