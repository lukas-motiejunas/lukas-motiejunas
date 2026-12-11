<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Lukas Motiejūnas. Moving into cybersecurity. Small tools, tested and measured." src="assets/banner-light.svg" width="100%">
</picture>
</p>

Hi, I'm Lukas, from Vilnius, Lithuania. I'm moving into cybersecurity: I study computer science (information systems) at Vilniaus kolegija, and I'm looking for a cybersecurity role. I am not a pentester yet. My foundation is system administration and supporting IT environments, plus 9 years of running my own online sales business.

The projects below are how I practise: small tools built with AI coding agents, where the security-minded parts are tested and the limits are written down.

## What I'm building

- **[scrub](https://github.com/lukas-motiejunas/scrub)**: cleans a git repo before you share it. It finds hidden and bidi characters (the "Trojan Source" trick), strips metadata from photos and video, and removes personal tool state and AI-attribution lines from files and history. Every command is a dry run until `--apply`, and a history rewrite writes a verified backup first.
- **[claude-setup-kit](https://github.com/lukas-motiejunas/claude-setup-kit)**: a Claude Code setup where rules are hooks that refuse, not notes to remember: no force push, no `--no-verify`, no push that contains a word from a private deny list. Its GitHub token wrapper never prints the token.
- **[better-prompts](https://github.com/lukas-motiejunas/better-prompts)**: a local editor that turns long, messy, multi-author notes into one faithful Markdown prompt and shows what changed. It listens on `127.0.0.1` only, and raw HTML in a draft is shown as text, never run.
- **[ha-jokes](https://github.com/lukas-motiejunas/ha-jokes)**: "Ha?", a blind joke test. People rate jokes 1 to 5, and AI critics are graded by how well they predict the people.
- **video-kit** (private for now): a pipeline that films software demos, with narration and code-drawn animation. The first two demo videos are being rendered.

## How I work

- **Agents write, a person decides.** I use Claude Code. One session plans and hands written briefs to worker sessions, then checks what comes back. Steps that cannot be undone wait for a person: video-kit refuses to render until the storyboard is approved.
- **Tests first, and tests that bite.** scrub has 402 tests, better-prompts 229, claude-setup-kit 166, ha-jokes 156, video-kit 57. In claude-setup-kit a script plants 21 bugs to check that the tests fail: 21 of 21 were caught.
- **Measured numbers only.** Each repo says what ran for real, what was only tested against fakes, and what is not built. A number comes with how it was measured: one better-prompts pass over a 52,352-character source took 70.9 s and cost $0.0157 at API list price (one run, not an average).

Test counts are from 11 December 2026.

## Learning and certifications

- **Vilniaus kolegija / University of Applied Sciences**: Professional Bachelor of Computer Science, Information Systems (September 2026 to February 2030, in progress). Focus: cybersecurity, networks and network security, cryptography, operating systems, programming.
- **TryHackMe Pre Security (SEC0)**, August 2026.
- **"Kibernetinė higiena darbe" (Cyber hygiene at work)**, NKSC, Lithuania's National Cyber Security Centre, September 2026.
- **CodeAcademy cybersecurity certificate**, January to May 2025: network security, Linux, vulnerability assessment, security fundamentals, incident response, hands-on labs.

## Background

Since November 2017 I have been self-employed in online sales: product listing, pricing, customer communication, order fulfilment, and coordinating a remote team of virtual assistants. That is the everyday side of e-commerce that security has to protect.

This GitHub account is new: everything here was built in December 2026.

## Contact

[LinkedIn](https://www.linkedin.com/in/lukas-motiej%C5%ABnas-9abb72367/)
