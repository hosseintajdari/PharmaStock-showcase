# PharmaStock

**Pharmacy stock counts with an audit trail.**

[English](README.md) · [فارسی](README.fa.md)

![Status](https://img.shields.io/badge/status-in%20build-0969da?style=flat-square) ![Core](https://img.shields.io/badge/core-private-57606a?style=flat-square) ![Evidence](https://img.shields.io/badge/evidence-dated%202026--12--25-1a7f37?style=flat-square)



> This is a public showcase. The product core is private; no operational
> code, keys or user data are published here. Status figures below are
> read from the private repository and dated 2026-12-25, so the work can be
> judged on evidence rather than claims.

## The problem

Stock counts in a pharmacy live on paper and memory: what was counted, where, by whom and what the shelf actually looked like is lost within a week.

## Who it serves

Pharmacy teams who need locations, counts and shelf photos recorded once, with observations highlighted for human review instead of silent correction.

## Design

- Locations, counts and shelf photos in one record.
- Full audit history; observations are flagged for a human, never auto-fixed.
- Isolated from the real pharmacy system; synthetic data only until backup and restore are verified.
- Conversational entry through a standard protocol, with a real visual workspace beside it.

## Architecture, at showcase level

TypeScript service with a React workspace, served through the Model Context Protocol so an assistant can open the same workspace the human sees. No inventory data, code or keys are published here.

## Honest status — 2026-12-25

| Evidence | Figure |
| --- | --- |
| Merged pull requests in the private core | **6** |
| Repository created | **2026-11-18** |
| Data in use today | **Synthetic only** |
| Last core activity | **2026-12-25** |

Real pharmacy data is deliberately not claimed; it waits on verified backup and restore.

## Why a private core with a public showcase

The users' data is a trust and the core is the asset. This page shows the
problem, the design and the dated evidence — enough for an employer or
partner to judge the work, nothing an imitator can lift.
