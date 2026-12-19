---
x-title: 바이두 SEO — 중국어 검색, ICP 등록, 바이두 검색 리소스 플랫폼(Baidu Search Resource Platform)
x-desc: >-
  바이두는 중국어권 검색 시장을 장악한 검색 엔진으로, 2026년 기준 중국어 검색
  시장의 약 75%를 차지합니다. 중국 본토 사이트는 ICP 등록이 필요합니다.
  Baidu Search Resource Platform(ziyuan.baidu.com)에서 사이트맵과 수동 URL
  제출을 할 수 있습니다.
x-sidebar: 바이두 SEO
x-keywords: baidu seo, baidu search resource platform, icp 등록, baidu spider, baidu zhanzhang, 바이두 SEO
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Baidu SEO'
      inLanguage: 'ko'
      about: '바이두 검색 엔진 최적화'
---

# 바이두 SEO — 중국어 검색, ICP 등록, 바이두 검색 리소스 플랫폼(Baidu Search Resource Platform)

**바이두(Baidu)**는 중국어권 검색 시장을 장악한 검색 엔진으로, 2026년 기준 **중국어 검색 시장의 약 75%**를 차지합니다. 중국 본토를 대상으로 하는 중국어 콘텐츠라면 바이두가 기본 검색 엔진입니다. 구글은 그곳에서 대부분 차단되어 있습니다.

바이두에는 자체 랭킹 요소, 자체 크롤러(Baiduspider / Baiduspider-image), 자체 웹마스터 도구(Baidu Search Resource Platform, 百度搜索资源平台), 그리고 자체 제품 생태계(Baidu Tieba, Baike, Zhidao, Maps)가 있습니다.

이 글에서는 바이두 고유의 SEO를 다룹니다. 바이두에 맞게 최적화하는 방법, ICP 등록 요건, 그리고 바이두가 구글과 어떻게 다른지를 설명합니다.

> **TL;DR.** 바이두 SEO = ICP 등록 + 중국어 콘텐츠 + Baidu Search Resource Platform + 바이두 자체 제품과의 연계. 구글보다 색인이 느리고, 오래된 도메인을 선호하며, title / meta / 키워드 밀도에 큰 비중을 두고, Schema.org JSON-LD를 지원합니다.

## 왜 바이두인가?

- **중국어 검색 시장의 약 75%** (StatCounter, 2026년 2분기).
- **쿼리 수 기준 중국 본토 검색 트래픽의 약 50% 이상.**
- **중국어 브라우저의 기본 검색 엔진.**
- **AI 기능에 대한 적극적인 투자** — Baidu Ernie, 중국어 AI Overviews.

타깃 독자가 중국 본토에 있거나 중국어를 사용한다면 바이두가 1순위입니다. 홍콩, 대만, 해외 중국어권 독자도 바이두를 쓰지만, 그쪽에서는 구글이 더 강력한 2순위입니다.

## 바이두 vs 구글 — 무엇이 다른가

바이두의 알고리즘은 기본(콘텐츠 품질, 백링크, 기술적 건전성)에서는 구글과 비슷하지만 강조하는 부분이 다릅니다.

### 바이두가 구글과 다른 점

- **ICP 등록 필수** (중국 본토 사이트). 등록하지 않으면 검색 결과가 제한되거나 제거될 수 있습니다.
- **title과 meta keywords의 비중이 더 큽니다.** 바이두는 전통적으로 `<meta name="keywords">` 태그를 반영합니다(구글은 무시합니다).
- **키워드 밀도** — 바이두는 본문 내 키워드 반복을 구글보다 더 중요하게 봅니다.
- **도메인 연식** — 바이두는 구글보다 오래된 도메인을 더 우대합니다.
- **Tieba / Baike / Zhidao 링크** — 바이두는 검색 결과에서 자사 제품을 더 높게 노출합니다.
- **HTTPS** — 2015년부터 필수.
- **느린 색인** — 신규 사이트는 1~4주 (구글은 1~7일).
- **모바일 친화성** — 자체 모바일 규칙이 있습니다.

### 바이두가 구글과 같은 점

- **콘텐츠 품질 + E-E-A-T와 유사한 신호** (바이두에는 자체 버전이 있으며 "搜索结果质量"이라고 부르기도 합니다).
- **백링크** — 품질과 양.
- **구조화 데이터** — 바이두는 Schema.org JSON-LD를 지원합니다.
- **모바일** — 모바일 친화성은 필수입니다.
- **페이지 속도** — 바이두 자체 MIP 프레임워크 포함 (2026년에는 대부분 사용이 중단되었고 표준 Accelerated Mobile Pages로 대체되었습니다).
- **사이트맵** — XML 사이트맵을 받습니다.

## ICP 등록 (备案)

중국 본토 서버에 대해서는 중국이 공업정보화부(MIIT)에 **ICP 등록**(备案, "bei'an")을 요구합니다.

ICP 등록이 없으면:

- 중국 본토 서버에서 제공되는 사이트는 중국 ISP에 의해 차단될 수 있습니다.
- 바이두가 등록하지 않은 사이트를 검색 결과에서 노출하지 않을 수 있습니다.
- Apple은 중국 외 앱 게시자가 중국에서 앱을 제공하려면 ICP 등록을 요구합니다.

등록 방법:

1. 중국 본토 서버(Aliyun, Tencent Cloud 등)에 사이트를 호스팅합니다.
2. 호스팅 업체에 가입합니다.
3. 호스팅 업체의 포털에서 등록을 제출합니다. 업체가 대신 MIIT에 신고합니다.
4. 승인까지 7~20일을 기다립니다.
5. 사이트 푸터에 ICP 번호를 추가합니다(필수).

두 가지 유형이 있습니다:

- **ICP备案** (bei'an) — 중국에서 제공되는 모든 사이트에 필요.
- **公安备案** (gongan bei'an) — 사용자 생성 콘텐츠(포럼, 댓글)가 있는 사이트에 필요.

해외 서버(홍콩, 싱가포르, 미국)에는 ICP 등록이 **필요하지 않습니다**. 바이두는 그래도 사이트를 색인하지만, 중국에서 호스팅한 사이트보다 경쟁 우위가 작을 수 있습니다.

## Baidu Search Resource Platform

**[百度搜索资源平台](https://ziyuan.baidu.com/)**은 바이두의 무료 웹마스터 도구입니다. 구글 서치 콘솔 + Bing 웹마스터 도구에 해당합니다.

### 설정

1. [百度搜索资源平台](https://ziyuan.baidu.com/)에 접속합니다.
2. 바이두 계정(百度账号)으로 로그인합니다.
3. 다음 방법 중 하나로 사이트를 인증합니다:
   - **HTML 파일** — 루트에 `baidu_verify_*.html`.
   - **메타 태그** — `<meta name="baidu-site-verification" content="...">`.
   - **DNS CNAME** — 바이두 전용 인증 레코드.
4. 인증이 끝나면 24~72시간 안에 데이터 수집이 시작됩니다.

### 일간 / 주간 워크플로

1. **数据监控** → 검색어, 색인된 페이지, 크롤링 오류.
2. **链接提交** → 사이트맵 제출, 수동 URL 제출, API 제출.
3. **抓取诊断** → 크롤러 상태, robots.txt 점검.
4. **搜索展现** → SERP 노출 모습, 리치 결과.
5. **移动适配** → 모바일 친화성 테스트.
6. **百度站长工具** → 백링크 분석, 키워드 분석.

## 바이두에 URL 제출하기

바이두에는 URL을 제출하는 방법이 네 가지 있습니다:

### 1. 사이트맵 제출

구글 / Bing과 같은 XML 사이트맵 형식입니다. Baidu Search Resource Platform의 사이트맵 도구로 제출합니다.

### 2. 수동 제출

Search Resource Platform에 URL 하나 또는 최대 20개를 붙여 넣습니다. 중요한 신규 콘텐츠에만 아껴서 사용하세요.

### 3. API 제출

```sh
curl -X POST "https://ziyuan.baidu.com/linksubmit/jsonandsubmit" \
  -d 'site=example.com&token=YOUR_TOKEN&type=original' \
  -F "urls[]=https://example.com/new-page-1" \
  -F "urls[]=https://example.com/new-page-2"
```

제한: 1회 제출당 URL 1,000개, 사이트당 하루 10회 제출.

### 4. 자동 푸시 (JS 스니펫)

바이두는 페이지에 삽입하는 JavaScript 스니펫을 제공합니다. 사용자가 페이지를 방문할 때마다 그 URL을 바이두로 푸시합니다.

```html
<script>
(function(){
    var bp = document.createElement('script');
    bp.src = '//push.zhanzhang.baidu.com/push.js';
    var s = document.getElementsByTagName("script")[0];
    s.parentNode.insertBefore(bp, s);
})();
</script>
```

바이두에서 가장 쉬운 "자동 푸시" 방식입니다. 페이지가 조회될 때마다 URL이 바이두의 큐에 들어갑니다.

## 바이두 고유의 랭킹 요소

### 콘텐츠

- **title** — 가중치가 가장 큰 온페이지 신호. 핵심 키워드를 넣으세요.
- **meta description** — 바이두는 반영합니다(구글은 랭킹에 쓰지 않습니다).
- **meta keywords** — 바이두는 읽습니다(구글은 무시합니다).
- **H1 / H2 / H3** — 구조가 중요합니다.
- **키워드 밀도** — 2~3%가 예전부터의 적정선입니다(구글은 무시합니다).
- **오리지널 콘텐츠** — 바이두는 스크래핑하거나 긁어모은 콘텐츠에 불이익을 줍니다.
- **Baidu Tieba / Baike / Zhidao 노출** — 바이두 제품에 관련 페이지가 있으면 사이트에 간접적으로 도움이 될 수 있습니다.

### 기술

- **ICP 등록** — 중국 본토용.
- **HTTPS** — 필수.
- **모바일 친화성** — 필수.
- **페이지 속도** — 바이두의 MIP(mobile instant page) 프레임워크는 2026년에는 대부분 사용이 중단되었습니다.
- **구조화 데이터** — 바이두는 Schema.org JSON-LD를 지원하며, 바이두 전용 스키마(Baidu Tongyong, 百度通用)도 지원합니다.
- **사이트맵** — Search Resource Platform에서 제출합니다.

### 오프페이지

- **백링크** — 품질과 양. 바이두는 중국 도메인(`.cn`, `.com.cn`, `.com`)의 백링크를 해외 도메인보다 더 높게 평가합니다.
- **앵커 텍스트** — 바이두는 정확히 일치하는 앵커 텍스트를 구글보다 더 중요하게 봅니다.
- **도메인 연식** — 오래된 중국 도메인이 더 잘 노출됩니다.

## 바이두 AI 기능

2026년 현재 바이두는 다음을 제공합니다:

- **AI 摘要** — 중국어 쿼리용 AI Overview에 해당.
- **Baidu Ernie** — 바이두의 기반 LLM.
- **AI Search** — 채팅 기반 검색 인터페이스.

구글 / DuckDuckGo와 같은 패턴입니다. 신뢰할 수 있는 출처를 인용하고, 직접 경험을 담은 긴 중국어 콘텐츠가 유리합니다.

## 흔한 바이두 SEO 실수

- **ICP 등록 없음** — 중국 밖에서 호스팅하는 사이트는 필요 없지만, 중국 본토에서 호스팅하면서 ICP가 없는 사이트는 불리합니다.
- **중국을 겨냥하면서 영어 콘텐츠만 제공** — 바이두는 중국어 콘텐츠를 더 높게 평가합니다. 중국어 간체로 번역하고 중국어 간체 키워드를 사용하세요.
- **title 키워드 스터핑** — `<title>SEO|SEM|PPC|...
  </title>` 같은 형태는 불이익을 받습니다.
- **숨김 텍스트** — 배경과 글자를 같은 색으로 하면 불이익을 받습니다.
- **링크 구매** — 바이두가 노출을 제한할 수 있습니다.
- **사이트맵 미제출** — 사이트맵이 없으면 바이두 크롤러가 페이지를 놓칠 수 있습니다.
- **Tieba / Baike / Zhidao 노출 없음** — 바이두 자체 제품에 노출되어 있으면 간접적으로 도움이 됩니다.

## 바이두 빠른 체크리스트

중국 시장용 사이트를 위한 1시간짜리 체크리스트입니다:

- [ ] ICP 등록 완료 (중국 본토 서버).
- [ ] 푸터에 ICP 번호 표시.
- [ ] Baidu Search Resource Platform 계정 생성.
- [ ] HTML / meta / DNS 중 하나로 사이트 인증.
- [ ] XML 사이트맵 제출.
- [ ] 자동 푸시 JS 스니펫 설치.
- [ ] 모든 title + meta description을 중국어 간체로 작성.
- [ ] HTTPS 강제 적용.
- [ ] 모바일 친화성 테스트 통과.
- [ ] 구조화 데이터 적용 (JSON-LD 또는 바이두 전용).
- [ ] 중국 `.cn` / `.com.cn` 도메인에서 백링크 3개 이상.

## 바이두 vs 구글 — 한눈에 보기

| 항목 | 바이두 | 구글 |
| --- | --- | --- |
| 언어 | 중국어(간체) 중심 | 글로벌 |
| ICP 등록 | 필수 (중국 본토) | 없음 |
| Meta keywords | 반영 | 무시 |
| 키워드 밀도 | 반영 | 무시 |
| 도메인 연식 | 반영 | 약하게 반영 |
| Tieba / Baike | 자사 제품이 상위 노출 | 해당 없음 |
| 사이트맵 | ✅ | ✅ |
| 구조화 데이터 | Schema.org + 바이두 전용 | Schema.org |
| 색인 속도 | 1~4주 (느림) | 1~7일 |
| AI 기능 | AI 摘要 + Ernie | AI Overviews + Gemini |
| 시장 점유율 (2026년 2분기) | 중국어권 약 75% | 전 세계 약 91% |

## 다음으로 읽을 글

바이두와 같은 중국어권 검색 엔진으로는 [Shenma](https://x-cmd.com/seo/shenma)와 [Sogou](https://x-cmd.com/seo/sogou)가 있습니다.

## 출처 및 공식 자료

- **[Baidu Search Resource Platform](https://ziyuan.baidu.com/)**
- **[Baidu Tieba](https://tieba.baidu.com/)**
- **[Baidu Baike](https://baike.baidu.com/)**
- **[Baidu Zhidao](https://zhidao.baidu.com/)**
- **[Baidu Maps](https://map.baidu.com/)**
- **[ICP 등록 안내 (Aliyun)](https://help.aliyun.com/knowledge_detail/31745.html)**
- **[Baidu Search Help (zh)](https://help.baidu.com/question?prod_en=zhidao)**
