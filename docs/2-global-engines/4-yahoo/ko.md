---
x-title: Yahoo Search — Bing 인덱스를 쓰면서 자체 크롤러와 제품을 운영
x-desc: >-
  Yahoo Search는 2009년부터 Bing 인덱스로 동작하지만, Yahoo는 자체 SEO
  파이프라인(Yahoo Site Explorer / Slurp 크롤러)과 자체 제품 생태계를
  운영하며 과거에는 고유한 랭킹 신호도 가지고 있었습니다. 2026년에 Yahoo를
  위해 최적화하는 방법.
x-sidebar: Yahoo Search
x-keywords: yahoo search, yahoo seo, slurp, yahoo site explorer, yahoo answers
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Yahoo Search'
      inLanguage: 'ko'
      about: 'Yahoo 검색 엔진 최적화'
---

# Yahoo Search — Bing 인덱스를 쓰면서 자체 크롤러와 제품을 운영

**Yahoo Search**는 Yahoo Inc.의 검색 엔진입니다. 2009년부터 Yahoo의 웹 검색 결과는 2015년에 연장된 10년 계약에 따라 **Microsoft Bing 기반**으로 제공됩니다. 하지만 Yahoo는 **자체 크롤러**와 **자체 제품 생태계**(Yahoo Mail, News, Finance, Sports, Answers)를 운영하며, 과거에는 **고유한 랭킹 신호**도 가지고 있었습니다.

이 글에서는 Yahoo 고유의 SEO를 다룹니다. Yahoo를 위해 어떻게 최적화하는지, Yahoo가 Bing 위에 무엇을 더하는지, Yahoo SEO 담당자가 알아야 할 제품은 무엇인지 설명합니다.

> **TL;DR.** Yahoo 웹 결과 = Bing. 다만 Yahoo는 자체 크롤러(Slurp / Yahoo!), 자체 제품 연동(Yahoo News, Yahoo Answers, Yahoo Finance)을 더하고, 과거에는 고유한 랭킹 신호도 가지고 있었습니다. 먼저 Bing에 맞춰 최적화하고, Yahoo News와 Yahoo 제품 연동은 따로 조정하세요.

## 왜 Yahoo인가?

- **전 세계 검색 시장의 약 1.5%** (StatCounter 2026년 2분기).
- **미국 데스크톱 검색 시장의 약 2.5%** (미국에서 더 높음).
- **역사적으로 중요한 브랜드** — 연령대가 높은 사용자층, Finance·News 같은 버티컬.
- **Yahoo News / Finance / Sports / Mail** — 큰 규모의 이용자.
- **Yahoo Answers** — 과거의 Q&A 사이트로, "yahoo answers" 의도의 검색어에서는 여전히 색인되어 있습니다.

Yahoo의 웹 결과는 Bing 백엔드에서 나오지만, Yahoo의 제품 생태계(News, Finance, Mail)는 자체 운영입니다. Yahoo News는 별도의 버티컬로 최적화할 수 있습니다.

## Yahoo + Bing — 백엔드 이야기

**2009년**, Yahoo와 Microsoft는 10년 계약을 체결했습니다. Yahoo 웹 검색은 Bing의 인덱스를 사용하고, Microsoft는 Yahoo의 검색 광고 사업에 대한 장기 독점권을 얻습니다. 이 계약은 **2015년에 10년 더 연장**되었고, Yahoo는 일반 웹 검색에 계속 Bing의 인덱스를 사용합니다.

Yahoo가 독립적으로 운영하는 것:

- **Yahoo News** — 자체 편집팀 + 자체 랭킹.
- **Yahoo Finance** — 자체 데이터 + 자체 랭킹.
- **Yahoo Sports** — 자체 콘텐츠 + 자체 랭킹.
- **Yahoo Mail** — 자체 제품.
- **Yahoo Answers** — 과거의 Q&A 서비스. 2020년대 들어 활동이 줄었습니다.
- **Yahoo 크롤러** (Yahoo! Slurp / `Y!J-ASR` / Yahoo! Pipes 크롤러) — Yahoo는 일부 URL을 Bingbot와 별개로 직접 크롤링합니다.

## Yahoo 웹 검색 최적화 방법

이미 Bing에 맞춰 최적화했다면(`bing-indexnow.en.md` 참고) Yahoo 웹 검색의 90%는 끝난 셈입니다.

### 공통되는 90%

Yahoo 웹 검색은 Bing의 인덱스를 사용합니다. 랭킹 요소도 겹칩니다. 백링크, 콘텐츠 품질, E-E-A-T와 유사한 신호, HTTPS, 모바일 친화성, 구조화 데이터, 페이지 속도 — 모두 Bing과 공통입니다.

이 요소들을 최적화하면 두 곳 모두에서 순위가 올라갑니다.

### Yahoo 고유의 10%

다른 점:

- **도메인 연식** — Yahoo의 예전 알고리즘은 Bing이나 Google보다 도메인 연식을 더 비중 있게 봤습니다. 오래된 도메인이 여전히 약간 유리합니다.
- **`.com` / `.net` 도메인** — Yahoo는 과거에 특정 최상위 도메인을 선호했습니다. 지금도 작은 요소입니다.
- **제목 + URL 정확 일치** — Bing도 이미 정확 일치를 반영하지만, Yahoo는 더 크게 반영합니다.
- **Yahoo 제품 연동** — Yahoo News나 Yahoo Finance에 인용되면 Yahoo 웹 검색에서의 노출이 늘어납니다.
- **Yahoo Slurp 크롤러** — Yahoo의 크롤링 일부는 자체 에이전트 `Y!J-ASR`로 이루어집니다. `robots.txt`에서 차단하지 마세요.

### Yahoo News SEO

Yahoo News는 자체 편집·랭킹 파이프라인을 가진 별도 제품입니다.

노출되려면:

- Yahoo News Publisher를 통해 **Yahoo News에 제출**합니다 ([Yahoo News Publisher](https://partner.yahoo.com/)).
- **오리지널 뉴스 / 보도자료** — Yahoo News는 애그리게이터가 아닌 원본 출처를 선호합니다.
- **작성자 바이라인** — Yahoo News는 작성자 바이라인을 매우 중시합니다.
- **시의성** — 뉴스의 신선도가 중요하며, 오래된 글은 가치가 떨어집니다.
- **브랜드 권위** — 자리 잡은 뉴스 출처가 더 많이 노출됩니다.

### Yahoo Finance SEO

Yahoo Finance도 비슷합니다.

- **티커 심볼 커버리지** — 콘텐츠가 상장 기업을 다루면 Yahoo Finance가 링크할 수 있습니다.
- **오리지널 금융 분석** — Yahoo Finance는 애널리스트를 인용합니다.
- **보도자료** — Yahoo Finance는 가장 큰 PR 배포 네트워크 중 하나입니다.

### Yahoo Answers SEO (과거)

Yahoo Answers는 도메인 권위가 높은 Q&A 플랫폼이었습니다. 2021년에 서비스가 종료되었습니다(읽기 전용 아카이브는 보존). 해당 URL은 일부 과거 검색어에서 여전히 순위에 오르며, "yahoo answers" 의도의 검색어는 니치 주제에서 가치가 있을 수 있습니다.

SEO 관점에서 Yahoo Answers의 후속 서비스는 없습니다.

## Yahoo의 크롤러

Yahoo는 **Yahoo! Slurp**(`Y!J-ASR` / `Mozilla/5.0 (compatible; Yahoo! Slurp;`로도 불림)을 크롤러로 사용합니다. Yahoo의 크롤링 중 일부는 Bingbot와 독립적이고, 일부는 공유됩니다.

### Yahoo! Slurp 사용자 에이전트

```
Mozilla/5.0 (compatible; Yahoo! Slurp; http://help.yahoo.com/help/us/ysearch/slurp)
```

`robots.txt`에서 허용합니다:

```txt
User-agent: Yahoo! Slurp
Allow: /
```

Yahoo Slurp를 차단하지 마세요. 차단하면 Yahoo의 독립 크롤러가 페이지를 놓칠 수 있습니다(Bing의 크롤러가 대신 수집할 수도 있습니다).

## IndexNow와 Yahoo

IndexNow는 Bing이 지원합니다. Yahoo 웹 검색은 Bing의 인덱스로 동작하므로 **IndexNow로 제출한 내용은 Yahoo에도 자동으로 반영**됩니다. 따로 제출할 필요가 없습니다.

Yahoo News / Finance / Sports(Yahoo 자체 제품)에는 IndexNow가 직접적인 도움이 되지 않습니다. 해당 Yahoo Publisher 채널로 제출하세요.

## Yahoo 웹마스터 도구 — 과거

Yahoo에는 웹마스터 도구로 **Yahoo Site Explorer**가 있었으나, Microsoft Bing과의 계약이 발효된 2011년에 종료되었습니다. 현재 Yahoo 전용 웹마스터 도구는 없습니다.

Yahoo 웹 검색(Bing 기반)에는 **Bing 웹마스터 도구**(`bing-indexnow.en.md` 참고)를 사용하세요. Yahoo News는 Yahoo News Publisher로 제출합니다.

## Yahoo 빠른 체크리스트

- [ ] Bing에 맞춰 최적화합니다(BWT + IndexNow + Bing 랭킹 요소). Yahoo 웹은 따라옵니다.
- [ ] `robots.txt`에서 Yahoo! Slurp를 허용합니다.
- [ ] Yahoo News 노출을 원하면 Yahoo News Publisher에 제출합니다.
- [ ] Yahoo Finance 노출을 원하면 Yahoo Finance가 승인한 PR 채널로 보도자료를 배포합니다.
- [ ] 애널리틱스에서 Yahoo 트래픽을 추적합니다 — Yahoo 검색 트래픽은 적지만 가치가 있습니다.

## Yahoo vs Bing vs Google — 한눈에 보기

| 항목 | Yahoo | Bing | Google |
| --- | --- | --- | --- |
| 인덱스 | Bing의 것 (2009년부터) | Bing의 것 | Google의 것 |
| 크롤러 | Yahoo! Slurp + Bingbot | Bingbot | Googlebot |
| 웹마스터 도구 | 없음 (BWT 사용) | Bing 웹마스터 도구 | Google Search Console |
| IndexNow 지원 | ✅ (Bing 경유) | ✅ | ❌ |
| 뉴스 | Yahoo News (자체) | Microsoft News | Google 뉴스 |
| 금융 | Yahoo Finance (자체) | MSN Money | Google Finance (지원 중단) |
| 도메인 연식 비중 | 높음 | 보통 | 보통 |
| 시장 점유율 (2026년 2분기) | 전 세계 약 1.5% | 약 3.5% | 약 91% |

## 다음으로 볼 글

Yahoo Search는 Bing의 인덱스로 동작하므로 [Bing + IndexNow](https://x-cmd.com/seo/bing-indexnow), [DuckDuckGo](https://x-cmd.com/seo/duckduckgo), [Yandex](https://x-cmd.com/seo/yandex), [Baidu](https://x-cmd.com/seo/baidu), [Shenma](https://x-cmd.com/seo/shenma), [Sogou](https://x-cmd.com/seo/sogou)도 함께 살펴보세요.

## 출처 및 공식 자료

- **[Yahoo Search](https://search.yahoo.com/)**
- **[Yahoo Help — Slurp](https://help.yahoo.com/kb/SLN22600.html)**
- **[Yahoo News Publisher](https://partner.yahoo.com/)**
- **[Bing 웹마스터 도구 (Yahoo 웹용)](https://www.bing.com/webmasters)**
- **[Bing + Yahoo 파트너십 (Wikipedia)](https://en.wikipedia.org/wiki/Yahoo!_Search#Microsoft_partnership)**
