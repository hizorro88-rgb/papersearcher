---
title: "수집 현황"
description: "소스별 상태와 실행 기록"
comments: false
search:
  boost: 0.4
---

# 수집 현황

## 소스 상태

| 소스 | 마지막 실행 | 결과 | 건수 |
|---|---|---|---|
| pubmed | 2026-12-13T08:56:18+00:00 | 정상 | 61 |
| clinicaltrials | 2026-12-13T08:56:18+00:00 | 정상 | 26 |
| europepmc | 2026-12-13T08:56:53+00:00 | 실패: HTTPStatusError: Server error '503 Service Temporarily Unavailable' for url 'https://www.ebi.ac.uk/europepmc/webservices/rest/search?query=%28%28TITLE%3A%22pancreatic+cancer%22+OR+TITLE%3A%22pancreatic+adenocarcinoma%22+OR+TITLE%3APDAC+OR+TITLE%3A%22pancreatic+ductal%22%29+AND+%28SRC%3APPR%29%29+AND+%28FIRST_PDATE%3A%5B2026-12-10+TO+2026-12-13%5D%29&format=json&resultType=core&pageSize=100&sort=P_PDATE_D+desc' For more information check: https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/503 | 0 |

## 최근 실행

| 날짜 | 신규 | 갱신 | 누적 | LLM | 성공/실패 | 토큰(입력/출력) |
|---|---|---|---|---|---|---|
| 2026-12-13 | 0 | 0 | 1822 | gemini-3.8-flash | 25/2 | 58643/21678 |
| 2026-12-12 | 34 | 1 | 1822 | gemini-3.5-flash-lite | 61/1 | 126759/42722 |
| 2026-12-11 | 26 | 2 | 1788 | gemini-3.5-flash-lite | 50/3 | 104656/34202 |
| 2026-12-10 | 23 | 1 | 1762 | gemini-3.5-flash-lite | 42/3 | 88425/28557 |
| 2026-12-09 | 25 | 1 | 1739 | gemini-3.5-flash-lite | 48/0 | 94711/31439 |
| 2026-12-08 | 19 | 1 | 1714 | gemini-3.5-flash-lite | 32/6 | 61517/20450 |
| 2026-12-07 | 13 | 0 | 1695 | gemini-3.6-flash | 23/9 | 50126/17201 |
| 2026-12-06 | 2 | 0 | 1682 | gemini-3.6-flash | 33/1 | 75701/27217 |
| 2026-12-05 | 27 | 6 | 1680 | gemini-3.5-flash-lite | 66/2 | 142126/49187 |
| 2026-12-04 | 12 | 0 | 1653 | gemini-3.5-flash-lite | 47/3 | 108365/35692 |
| 2026-12-03 | 28 | 2 | 1641 | gemini-3.5-flash-lite | 68/1 | 154867/51560 |
| 2026-12-02 | 37 | 4 | 1613 | gemini-3.5-flash-lite | 58/0 | 128094/41645 |
| 2026-12-01 | 20 | 4 | 1576 | gemini-3.5-flash-lite | 40/0 | 78782/25302 |
| 2026-11-30 | 5 | 0 | 1556 | gemini-3.6-flash | 7/11 | 15592/5771 |
| 2026-11-29 | 13 | 0 | 1551 | gemini-3.6-flash | 15/7 | 27380/8948 |
| 2026-11-28 | 25 | 0 | 1538 | gemini-3.6-flash | 31/4 | 59699/18755 |
| 2026-11-27 | 51 | 0 | 1513 | gemini-3.5-flash-lite | 78/3 | 148471/48655 |
| 2026-11-26 | 27 | 1 | 1462 | gemini-3.5-flash-lite | 55/7 | 114907/40368 |
| 2026-11-25 | 23 | 2 | 1435 | gemini-3.5-flash-lite | 41/4 | 87205/30101 |
| 2026-11-24 | 21 | 4 | 1412 | gemini-3.6-flash | 33/0 | 59709/20413 |
| 2026-11-23 | 15 | 0 | 1391 | gemini-3.6-flash | 23/5 | 44873/14407 |
| 2026-11-22 | 6 | 0 | 1376 | gemini-3.6-flash | 18/5 | 40760/14866 |
| 2026-11-21 | 28 | 4 | 1370 | gemini-3.5-flash-lite | 72/0 | 165857/52171 |
| 2026-11-20 | 19 | 0 | 1342 | gemini-3.5-flash-lite | 53/5 | 134963/43022 |
| 2026-11-19 | 31 | 0 | 1323 | gemini-3.5-flash-lite | 67/4 | 159700/50542 |
| 2026-11-18 | 24 | 2 | 1292 | gemini-3.5-flash-lite | 34/5 | 70395/23320 |
| 2026-11-17 | 20 | 5 | 1268 | gemini-3.8-flash | 25/0 | 51098/17597 |
| 2026-11-16 | 6 | 0 | 1248 | gemini-3.8-flash | 32/0 | 65184/21187 |
| 2026-11-15 | 22 | 0 | 1242 | gemini-3.5-flash-lite | 49/14 | 124184/36706 |
| 2026-11-14 | 23 | 0 | 1220 | gemini-3.5-flash-lite | 45/12 | 107322/32327 |

요약 상태: AI 1820 · 발췌 2 · 수동 0 · 대기 0
