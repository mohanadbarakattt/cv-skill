<h1 align="center">CV skill</h1>

<p align="center"><b>Your AI writes a CV from your real work, with the proof in bold, and checks the finished PDF.</b></p>

<p align="center"><img src="assets/demo.gif" width="830" alt="Animation: someone asks &quot;Make my CV for an AI engineer role.&quot;, the skills run, and a before and after appears"></p>

```
npx skills add mohanadbarakattt/cv-skill
```

Then ask your AI:

> Make my CV for an AI engineer role.

Free, [MIT](LICENSE), no account.

## Before and after

Made-up person. One line of the CV.

| Before | After |
|---|---|
| Responsible for the company website | Rebuilt the shop's site: loads in 2 seconds, was 6 |

## What is inside

It reads your old CV, projects and code first. Every number needs a source, and the PDF is read back the way screening software reads it.

| Skill | Job |
|---|---|
| `write-cv` | Gathers your real work and turns it into a clear CV as a PDF |

**Needs:** An old CV or a list of jobs. Access to your repositories, files or portfolio makes it much better.

## Install

**Any coding agent** (Claude Code, Codex, Cursor and others): `npx skills add mohanadbarakattt/cv-skill`

**Claude Code plugin:**

```
/plugin marketplace add mohanadbarakattt/cv-skill
/plugin install job-search@cv-skill
```

**ChatGPT, Gemini or any other AI:** give it [all-in-one.md](all-in-one.md), the whole kit in one file.

**By hand:** copy the folders in `skills/` into your agent's skills folder. For Claude Code that is `~/.claude/skills/`.

## What it will not do

- It will not invent a job, a number or a skill.
- It cannot promise an interview.
- It never sends or uploads your CV unless you ask.

## More free kits

[SEO and GEO skill](https://github.com/mohanadbarakattt/seo-geo-skill) · [Website skills](https://github.com/mohanadbarakattt/website-skills) · [Marketing team skills](https://github.com/mohanadbarakattt/marketing-team-skills) · [Sales team skills](https://github.com/mohanadbarakattt/sales-team-skills) · [Reverse engineering skills](https://github.com/mohanadbarakattt/reverse-engineering-skills) · [Video studio skills](https://github.com/mohanadbarakattt/video-studio-skills) · [Explainer video skills](https://github.com/mohanadbarakattt/explainer-video-skills) · [Desktop app skills](https://github.com/mohanadbarakattt/desktop-app-skills) · [Product launch skills](https://github.com/mohanadbarakattt/product-launch-skills) · [Builder skills](https://github.com/mohanadbarakattt/builder-skills)

All of them, with pictures and an AI connector: [mbai-group.com/open-source](https://mbai-group.com/open-source)

Did it help, or go wrong? [Open an issue](https://github.com/mohanadbarakattt/cv-skill/issues) and say what you asked and what came back.


Like this? Tip $5 in crypto: https://nowpayments.io/payment/?iid=5335075414
