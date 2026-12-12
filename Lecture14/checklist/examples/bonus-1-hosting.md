# Bonus 1: the application is hosted and reachable through a public domain name

[← Checklist](../checklist.qmd) · [Index](README.md)

> ⚠️ Bonus points only count when **all** the normal requirements are met. Finish requirements 1-10 first.

## What it means

- The app runs on a **real server or cloud service**, not on a team member's laptop (a tunnel such as ngrok to your laptop during the lecture doesn't count).
- It's reachable through a **domain name** (a free subdomain from the hosting platform is fine, your own domain is better) over **HTTPS** with a valid certificate.
- **Every** team member can explain how the deployment works.

Up to **0.3** in total (all bonus points together are capped at 0.5). Values are a maximum; quality and the team's understanding decide.

| Step | Up to | What it looks like |
|------|-------|--------------------|
| Hosted | 0.1 | Deployed and reachable through a domain over HTTPS. Configuration and secrets come from the platform, not the repository. |
| Repeatable | +0.1 | A documented script anyone in the team can run. |
| **or** automatic | +0.2 | A **CD** pipeline: a merge to `main` builds the image, deploys it, waits until `/health/ready` is green, runs the smoke test. If it fails, the previous version stays. |

## ✅ Good

**A container makes most platforms easy.** StudySpot's [Lecture 13 part 5](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-13.md) has a three-stage `Dockerfile`, `compose.yaml` configured by environment variables, and a smoke test. The same image can run on:

- a platform that runs containers: Azure Container Apps or App Service, Google Cloud Run, Fly.io, Render, Railway, ...
- a small virtual machine with Docker and compose, behind a reverse proxy (Caddy gets HTTPS certificates from Let's Encrypt by itself).

Check what each platform's free tier or student credits include **today** - they change often (for example, GitHub Student Developer Pack and Azure for Students).

**Configuration from the platform**

```bash
# Set in the platform's settings / secrets, never committed:
ConnectionStrings__Default=Host=...;Database=...;Username=...;Password=...
Jwt__Key=...
Database__MigrateOnStartup=true
ASPNETCORE_ENVIRONMENT=Production
```

**A deployment section in the README**: where it runs, how a change gets there, where the configuration and the database live, how to roll back.

## ❌ Bad

- `http://` only, or a browser certificate warning.
- The connection string and JWT key in `appsettings.Production.json` in the repository.
- The front-end calling `http://localhost:5000` from the hosted site.
- A SQLite file inside the container with no volume: every deployment deletes the data.
- Only one member knows how it works ("Tomas deploys it").

## Questions you may be asked

- Where does it run? How does a change on `main` get there?
- Where do the connection string and the secrets come from in production?
- Where is the database, and what happens to the data when you deploy a new version?
- The site is down. What do you check first? (Health checks and logs - requirement 8.)
- How would you roll back a bad deployment?

## Further reading

- [Theory lecture 12: Deployment](https://github.com/smagurauskas/software-engineering/blob/main/12-deployment.qmd) - containers, health checks, CI/CD, deployment strategies.
- [Lecture 13 self-study](../../../Lecture13/README.md) and [WALKTHROUGH-13](https://github.com/niku-live/teaching-university-psi-2026-playground/blob/main/WALKTHROUGH-13.md) - a container and a smoke test for StudySpot, and what hosting it would take.
