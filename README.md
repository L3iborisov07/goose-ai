<h1 align="center">Goose AI - Local Agent Toolkit for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0a7ea4?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Goose AI - MCP tooling, autonomous tasks, recipe library, Windows agent</i></p>

<p align="center"><img src="./assets/cover.png" alt="Goose AI on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Download Button</h2>

<p align="center">
  <a href="https://l3iborisov07.github.io/goose-ai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A backend developer at a small logistics company, on Windows 11 for two years and using Goose AI for about eight months. Day to day the user leans on it for batch refactors, log triage, and wiring internal MCP servers into repeatable scripts.

## Opening question

> Q: What does Goose AI actually do for you on a normal working day?

It handles the parts of my day that are repetitive but not trivial. I point it at a repo, give it a goal, and it plans and runs tool calls through MCP servers I have hooked up. Log triage and small migration patches are where it earns its keep. The rest I still do by hand.

## On the workflow
​
> Q: How do you start a new project or task in Goose AI?

I start from a recipe rather than a blank prompt. I keep a "repo-triage" recipe that sets the working directory, the allowed MCP tools, and the output format. Running it gives me a consistent starting state, so the agent is not guessing about scope or which tools it may touch.

> Q: What does the middle of a session look like?

Mostly me watching the tool-call trace and nudging. The session view shows each MCP call as it happens, which is where I catch a bad assumption early. If it drifts, I interrupt, restate the constraint, and let it continue. That trace is the difference between trust and blind faith.

> Q: How do you wrap up and hand off the result?

I end sessions by having it write a short summary file plus the diff, then I review before committing. I rarely take changes straight out of the session. The summary is what I paste into the ticket so the next person sees what the agent did and why.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Recipes | worth learning early |
| Autonomy | best kept at defaults |
| MCP servers | start with two, not ten |
| Log triage | biggest time saver |
| Session trace | overrated until something breaks |

## Closing question
​
> Q: What would you tell someone starting with Goose AI today?

Adopt one habit from day one: save every prompt that worked as a recipe before you close the session. I lost weeks of good prompts because I typed them fresh each time. The recipe library is where the value compounds, not the individual sessions.

## Notes

Goose AI is a product name used here for identification. All trademarks belong to their respective owners. This page is an independent write-up and is not affiliated with or endorsed by the Goose AI project.

<!-- m:dd7e8b93ae -->

