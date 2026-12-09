# Eye Open Korea (눈떠보니 대한민국)

**A life-simulation game that lets you live one whole life in South Korea, built on official Korean statistics.**

**[▶ Play the live demo](https://eyeopen-korea.pages.dev/)** · works in desktop and mobile browsers, no sign-up

![Start screen](images/start.png)

## What it is

You open your eyes as a newborn somewhere in Korea, in 2026 or any year from 1970 on. Your region, neighborhood,
household finances and parents' jobs set the starting conditions. From there you study, work, form relationships,
move house, handle money and grow old. Each year advances on its own until a decision or review needs you.

The question behind the game: *if you are born in Korea, does everyone get the same chances?* At the end it turns to
real social data, including Korea's suicide statistics and the lives of those left behind, and to where people can
find help.

| Birth reveal | A life in progress |
|---|---|
| ![Birth reveal on a map of Korea](images/birth.png) | ![Main game screen with story, finances and people](images/life.png) |

## Highlights

- **Grounded in public data.** Birth shares by region, 2023 complete life tables, and cause-of-death composition come
  from Statistics Korea, with OECD comparisons. Every statistical input records its source, reference year,
  denominator and verification status. The game shows observed figures separately from the game's own draw weights
  and says so on screen.
- **A full life model.** Yearly survival, schooling and transfers, jobs and job loss, licenses, care work, housing
  deposits, loans, savings, investment and pensions all feed one ledger.
- **Reproducible lives.** The same life number, start year and choices give the same life, so two players can
  compare paths from one starting point.
- **Careful handling of a sensitive subject.** Suicide appears only in sourced statistics and optional, skippable
  story chapters after a clear notice. There are no method descriptions, personal risk scores or hidden counters, and
  help information is reachable from every screen.
- **Pixel art and responsive design.** Hand-tuned pixel scenes and character sheets, keyboard access, and reduced
  motion support.

<p align="center"><img src="images/mobile-start.png" alt="Mobile start screen" width="300"></p>

## How it's built

| | |
|---|---|
| Frontend | TypeScript, React 19, Vite 7 |
| Testing | Vitest (about 1,275 tests), Playwright end-to-end flows, 10,000-life distribution checks |
| Delivery | Static site on Cloudflare Pages, plus a single-file offline HTML build |
| Architecture | Simulation engine, story selection, evidence data, storage and UI kept as separate layers. Older engine and save versions are frozen so earlier saves still replay exactly. |

Development started in October 2026 and has gone through about 30 released iterations (current: P0.6.34).

## Built with AI coding tools

The whole game was written with AI coding assistants. The released versions were built with ChatGPT, and development
is now moving to Claude Code. My role was the one a product lead plays on a small team:

- **Set the question and the rules.** I decided what the game is about, which statistics count as evidence, and what
  the game must never do with a sensitive subject. Those rules were written down for the AI to follow on every task.
- **Ship small and often.** Each of the roughly 30 iterations was a playable release. I played it, wrote down what
  felt wrong, and turned that into the next task.
- **Make the AI prove its work.** Changes had to pass the automated tests (about 1,275), end-to-end browser flows and
  10,000-life distribution checks before release. Every statistic carries its source and year, so data claims can
  be checked rather than trusted.
- **Keep the human gate.** Nothing went to the public site without my explicit approval.

What I learned: AI tools make it possible to build something this large without a team, but the work moves from
writing code to deciding, checking and saying no.

## What's next

A pixel-art visual novel in a different genre, built with a team of Claude Code agents for writing, design, testing
and review, with me as producer. It is in the design stage.

## Status and limits

This is a research prototype. Survival and cause-of-death inputs follow official tables, but the combined effects of
choices, wages, housing and relationships are designed for play and are not calibrated as real-world predictions.
Independent user research and external expert review have not been done yet.

The source code is in a private repository. This repository is a public overview of the project.

---

## 한국어 소개

**눈떠보니 대한민국**은 한국에서 태어나 한 사람의 삶을 끝까지 살아 보는 생애 시뮬레이션 게임입니다. 태어난 시대와
동네, 집안 형편이 출발 조건이 되고, 공부·일·관계·이사·재정을 거쳐 나이 들어 갑니다. 출생 지역 비중, 생명표,
사망원인 같은 국가 통계를 출처와 함께 사용하며, 마지막에는 한국의 자살사망과 남겨진 사람들의 삶, 필요한 도움을
돌아봅니다.

게임 전체를 AI 코딩 도구로 만들었습니다. 출시 버전은 ChatGPT로 만들었고, 지금은 Claude Code로 옮기고 있습니다.
저는 무엇을 만들지와 지켜야 할 규칙을 정하고, 약 30번의 출시마다 직접 플레이해 다음 작업을 정하고, 자동 테스트와
출처 기록으로 AI의 작업을 검증하는 역할을 맡았습니다.

[게임 바로 하기](https://eyeopen-korea.pages.dev/)
