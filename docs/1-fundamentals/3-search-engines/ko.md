---
x-title: 세계의 검색 엔진 — 표 하나로 보는 필드 가이드
x-desc: >-
  이 라이브러리가 다루는 모든 검색 엔진을 한곳에 정리했습니다. 어느 나라
  엔진인지, 자체 색인을 운영하는지, 자국 시장에서 규모는 얼마나 되는지,
  사용자는 대략 몇 명인지, SEO에서 언제 중요한지, 사이트를 어떻게 색인에
  등록하는지를 담았습니다. 각 행은 해당 엔진을 자세히 다룬 글로 연결됩니다.
x-sidebar: 검색 엔진 한눈에 보기
x-keywords: 검색 엔진 목록, 전체 검색 엔진, 국가별 검색 엔진, 자체 색인, 시장 점유율, naver, yandex, seznam, coccoc, baidu, 검색 엔진 비교
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: '세계의 검색 엔진 — 표 하나로 보는 필드 가이드'
      inLanguage: 'ko'
      about: '세계 검색 엔진 비교: 색인 소유 여부, 자국 시장 점유율, 사용자 추정치, SEO 관련성, 색인 등록 방법'
---

# 세계의 검색 엔진 — 표 하나로 보는 필드 가이드

이 페이지는 라이브러리 전체의 지도입니다. 별도 글이 있는 검색 엔진은 모두 여기에 한 번씩 나오며, 각 엔진이 무엇인지 설명하는 다섯 가지 사실을 함께 보여 줍니다. 어느 나라가 본거지인지, 자체 색인을 운영하는지, 그 시장에서 규모가 얼마나 되는지, 대략 몇 명이 쓰는지, 사이트가 검색 결과에 노출되려면 무엇이 필요한지입니다. 엔진 이름을 누르면 해당 글 전체로 이동합니다.

열을 읽을 때 주의할 점이 두 가지 있습니다. 오해가 가장 많이 생기는 부분이기 때문입니다.

**'색인'은 이 페이지에서 가장 많은 것을 알려 주는 열입니다.** 웹을 직접 크롤링하고 순위를 매기는 엔진, 즉 자체 색인을 가진 엔진은 별개의 목적지이며 별도의 제출과 별도의 순위 최적화 작업이 필요합니다. *Bing*이나 *Google*로 표기된 엔진은 다른 회사의 결과를 자체 인터페이스로 보여 줄 뿐이므로, 원본 색인에 도달했다면 이미 그 엔진에도 도달한 것입니다. *메타* 엔진은 검색어를 여러 엔진에 전달한 뒤 돌아온 결과를 합칩니다. 국가 단위 이상의 규모로 자체 색인을 가진 엔진은 이제 일곱 곳 안팎이며, 이 표의 전체 구조는 그 엔진들이 누구인지에서 비롯됩니다.

**'점유율'과 '사용자'는 서로 다른 것을 측정합니다.** 점유율은 [StatCounter](https://gs.statcounter.com/search-engine-market-share)의 2025년 월평균을 기준으로 한 자국 시장 내 검색 비중입니다. 이는 외부 유입(referral) 기준이므로, 검색어에 자체 페이지에서 직접 답하는 엔진은 과소 집계됩니다(특히 Naver가 그렇습니다. 검색량 기준 수치는 [한국](https://x-cmd.com/seo/korea)을 참고하세요). 사용자 수치는 앱 MAU, 사이트 방문 수, 일일 검색량 추정치처럼 출처마다 정의가 달라서, 비교 가능한 통계가 아니라 대략적인 규모를 가늠하는 참고 자료로만 보시기 바랍니다. 믿을 만한 공개 수치가 없는 경우 셀에 '—'로 표시했습니다.

## 글로벌 엔진

| 엔진 | 본거지 | 색인 | 점유율 (2025) | 사용자 (추정) | 중요해지는 때 | 등록 방법 |
| --- | --- | --- | --- | --- | --- | --- |
| [Google](https://x-cmd.com/seo/google-seo) | 미국 | 자체 | 전 세계 약 89.9% | 하루 수십억 건의 검색 (제3자 추정) | 거의 모든 곳에서 첫 번째 엔진 | [Search Console](https://search.google.com/search-console) + 사이트맵 |
| [Bing](https://x-cmd.com/seo/bing-indexnow) | 미국 | 자체 | 전 세계 약 4.0%, 일본 데스크톱 19.0%, 독일 데스크톱 15.8% | — | 사무용 데스크톱 이용자층, 한 번의 제출로 위성 엔진까지 반영 | [Bing Webmaster Tools](https://www.bing.com/webmasters) + [IndexNow](https://www.indexnow.org/) |
| [DuckDuckGo](https://x-cmd.com/seo/duckduckgo) | 미국 | 대부분 Bing의 색인 | 전 세계 약 0.8% | — | 개인정보를 중시하는 이용자, 별도로 할 일은 없음 | Bing을 통해 포함됨 |
| [Yahoo! Search](https://x-cmd.com/seo/yahoo) | 미국 | Bing의 색인 | 전 세계 약 1.4% | — | 포털 이용자층, 대체로 고연령층이며 미국 밖에도 있음 | Bing을 통해 포함됨 |
| [Ecosia](https://x-cmd.com/seo/western-europe) | 독일 | Bing의 색인 | 독일 1.1% | — | 개인정보 보호 정서의 풍향계일 뿐, 공략 대상은 아님 | Bing을 통해 포함됨 |
| [Startpage](https://x-cmd.com/seo/western-europe) | 네덜란드 | Google의 색인 (프록시) | 네덜란드 1% 미만 | — | 위와 같음, Google 색인 기준 | Google을 통해 포함됨 |
| [Qwant](https://x-cmd.com/seo/western-europe) | 프랑스 | 자체 (소규모) | 프랑스 0.9% | — | EU 데이터 주권이라는 서사 | 주요 등록 포털 없음, 크롤링으로 사이트를 발견 |
| [MetaGer](https://x-cmd.com/seo/western-europe) | 독일 | 메타 검색 | 독일 0.5% 미만 | — | 비영리 메타 검색 엔진, 이 그룹에서 가장 오래됨 | 제출할 것 없음 — 다른 엔진에 실시간으로 질의 |

## 자국 시장 엔진

자국에서 글로벌 엔진을 앞서거나 진지하게 맞서는 엔진들입니다. 자체 색인 열이 의미를 갖는 곳이 바로 여기입니다.

| 엔진 | 본거지 | 색인 | 점유율 (2025) | 사용자 (추정) | 중요해지는 때 | 등록 방법 |
| --- | --- | --- | --- | --- | --- | --- |
| [Naver](https://x-cmd.com/seo/korea) | 한국 | 자체 | 유입 기준 45.6%, 검색량 기준 62.9% | 앱 MAU 약 4,690만 (2026년 7월, 모바일인덱스) | 한국어, 지역, 쇼핑 검색 — 한국 웹의 주된 관문 | [Naver Search Advisor](https://searchadvisor.naver.com/) + 자체 버티컬 서비스에 노출 |
| [Daum](https://x-cmd.com/seo/korea) (Kakao) | 한국 | 자체, 축소 중 | 1.2% | Daum 앱 MAU 약 630만 (2026년 7월) | 카카오톡 안의 검색(`#`)으로 명맥을 유지 | 웹 제출이 아니라 카카오톡 생태계 |
| [Yahoo! JAPAN](https://x-cmd.com/seo/japan) | 일본 | Google의 색인 | 9.4% (모바일 12.2%) | — | 20년간 이어진 일본 휴대폰 이용자의 습관, 모바일에서 가장 강함 | Google을 통해 포함됨 — 별도 색인 없음 |
| [Yahoo! Taiwan](https://x-cmd.com/seo/taiwan) | 대만 | Google의 색인 | 13.3% (데스크톱 17.1%) | — | 대만 데스크톱에서 꾸준한 2위 | Google을 통해 포함됨 |
| [Yandex](https://x-cmd.com/seo/russia) | 러시아 | 자체 | 73.2% | — | 러시아어 시장, 그것이 전부 | [Yandex.Webmaster](https://webmaster.yandex.com/) + IndexNow |
| [Seznam](https://x-cmd.com/seo/czech) | 체코 | 자체 (2005년부터) | 11.6% (데스크톱 14.1%) | 월 약 2억 1,400만 방문 (SimilarWeb, 2025년 4월) | 체코어 검색, EU에 남은 유일한 자국 색인 | [Seznam Webmaster Tools](https://reporter.seznam.cz/wm/) + IndexNow |
| [Cốc Cốc](https://x-cmd.com/seo/vietnam) | 베트남 | 자체 | 4.4% (2025년 말 5.3–6.0%) | — | 베트남어 검색과 자체 브라우저 | robots.txt에서 `coccocbot` 허용 — 크롤링으로 사이트를 발견 |
| [Baidu](https://x-cmd.com/seo/baidu) | 중국 | 자체 | 중국어 검색에서 압도적 | — | 중국어 웹 | [Baidu Search Resource Platform](https://ziyuan.baidu.com/) (ICP 备案이 필요한 경우가 많음) |
| [Shenma](https://x-cmd.com/seo/shenma) | 중국 | 자체 | 모바일 중심, UC Browser 내장 | — | 중국 모바일 이용자, UC의 설치 기반 | Baidu 생태계 + UC Browser 노출 |
| [Sogou](https://x-cmd.com/seo/sogou) | 중국 | 자체 | WeChat 콘텐츠 검색 계층 | — | WeChat의 폐쇄형 콘텐츠 안에서의 검색 | [Sogou webmaster platform](https://zhanzhang.sogou.com/) + WeChat 노출 |

## 검색 엔진은 아니지만 검색어를 가져가는 곳

점유율 표는 검색 엔진을 거친 검색만 집계합니다. 여러 시장에서 정보를 찾는 행위 중 점점 더 많은 비중이 검색 엔진을 거치지 않으며, 이들을 빼면 어떤 SEO 목록도 완전하다고 할 수 없습니다.

| 서비스 | 지역 | 답해 주는 것 | 도달 범위 (추정) | 다루는 글 |
| --- | --- | --- | --- | --- |
| TikTok 검색 | 전 세계 젊은 이용자, [동남아시아](https://x-cmd.com/seo/southeast-asia)에서 가장 강함 | 음식, 여행, 제품, "살 만한가" — 영상으로 답함 | — | [동남아시아](https://x-cmd.com/seo/southeast-asia) |
| Shopee / Lazada / Tokopedia | 동남아시아 | 구매 의도가 담긴 제품 검색 | — | [동남아시아](https://x-cmd.com/seo/southeast-asia) |
| Mercado Livre / Shopee BR | 브라질 | 같은 용도, 포르투갈어 | — | [브라질](https://x-cmd.com/seo/brazil) |
| 카카오톡 `#` 검색 | 한국 | 채팅창 안에서 입력한 검색어에 Daum이 답함 | 카카오톡은 한국 이용자의 약 90% 이상에 도달 | [한국](https://x-cmd.com/seo/korea) |
| LINE | 일본, 대만 | 서비스, 공식 계정, 지역 의도 | — | [일본](https://x-cmd.com/seo/japan), [대만](https://x-cmd.com/seo/taiwan) |
| WhatsApp Business | 브라질, 인도 | 검색 트래픽이 전환되는 랜딩 접점 | 브라질 인터넷 이용자의 90% 이상 | [브라질](https://x-cmd.com/seo/brazil) |

## 이 표에 담긴 세 가지 사실

**규모 있는 자체 색인 엔진은 이제 일곱 곳 안팎입니다**: Google, Bing, Yandex, Baidu, Naver, Seznam, Cốc Cốc (Qwant의 색인은 작지만 실재합니다). 나머지 행은 모두 이 일곱 곳 중 하나 위에 만들어진 서비스이며, '등록 방법'이 반복되는 이유도 여기에 있습니다. 관문은 일곱 개뿐입니다.

**래퍼 계열은 보이는 것보다 큽니다.** Bing의 색인은 DuckDuckGo, Yahoo! Search, Ecosia, 그리고 (자체 랭킹 계층을 얹어) 여러 시장의 Yahoo! 포털을 조용히 뒷받침하고, Google의 색인은 Yahoo! JAPAN, Yahoo! Taiwan, Startpage를 뒷받침합니다. 점유율 1%의 '작은' 엔진이 사실은 거대한 색인의 눈에 보이는 가장자리일 수 있습니다.

**IndexNow 하나로 일곱 개의 관문 중 세 곳을 한꺼번에 처리할 수 있습니다.** Bing, Yandex, Seznam이 모두 이를 지원하므로, 엔드포인트 하나와 Google Search Console만으로 자체 색인 엔진 일곱 곳 중 네 곳을 커버하고, 이들을 통해 래퍼 행의 대부분도 함께 커버됩니다.

## 다음으로 볼 글

지역별 시장이 어떻게 다른지 알고 싶다면 [지역 개요](https://x-cmd.com/seo/overview)부터 보시고, 아니면 위 표에서 대상 독자층에 맞는 행을 고르세요. 표 뒤에 있는 원리인 크롤링, 색인, 순위 결정은 [SEO 기초](https://x-cmd.com/seo/seo-basics)에, 이 모든 엔진에서 사이트를 비교할 때 쓰는 링크 권위 지표는 [DA / DR](https://x-cmd.com/seo/da)에 있습니다.

## 출처 및 공식 자료

- **[StatCounter — 검색 엔진 시장 점유율](https://gs.statcounter.com/search-engine-market-share)** — 점유율 열에 쓴 2025년 유입 기준 평균.
- **[IndexNow](https://www.indexnow.org/)** — 공통 즉시 제출 프로토콜 (Bing, Yandex, Seznam).
- **[Google Search Console](https://search.google.com/search-console)**, **[Bing Webmaster Tools](https://www.bing.com/webmasters)**, **[Naver Search Advisor](https://searchadvisor.naver.com/)**, **[Yandex.Webmaster](https://webmaster.yandex.com/)**, **[Seznam Webmaster Tools](https://reporter.seznam.cz/wm/)**, **[Baidu Search Resource Platform](https://ziyuan.baidu.com/)**, **[Sogou webmaster platform](https://zhanzhang.sogou.com/)** — 일곱 개의 관문.
