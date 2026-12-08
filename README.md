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

[게임 바로 하기](https://eyeopen-korea.pages.dev/)
