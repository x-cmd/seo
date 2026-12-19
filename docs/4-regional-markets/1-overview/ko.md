---
x-title: 지역 검색 엔진 — Google이 기본이 아닌 시장
x-desc: >-
  미국 시장 밖의 검색 엔진을 다룬 실전 가이드입니다. 로컬 검색 엔진이 실제로
  어떻게 동작하는지, 점유율 수치가 왜 서로 다른지, 그리고 한국·일본·베트남·
  체코·러시아 등에서 어떤 검색 엔진을 최적화할 가치가 있는지 설명합니다.
x-sidebar: 지역 검색 엔진
x-keywords: 지역 검색 엔진, 로컬 검색 엔진, naver, seznam, coccoc, 시장 점유율, 해외 seo, 국가별 검색 엔진
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: '지역 검색 엔진 — Google이 기본이 아닌 시장'
      inLanguage: 'ko'
      about: '검색 엔진 시장 점유율과 국가별 로컬 검색 엔진'
---

# 지역 검색 엔진 — Google이 기본이 아닌 시장

**짧은 답:** Google은 전 세계 검색의 약 90%를 처리하므로 "Google만 하면 된다"는 말이 대체로 맞습니다. 하지만 열 개 시장 중 하나꼴로 로컬 검색 엔진이 무시할 수 없는 점유율을 차지합니다. 러시아에서는 Google의 거의 세 배이고, 한국에서는 쿼리 수 기준으로 Google보다 검색이 많습니다. 그 이유는 따로 짚어 볼 만합니다. 이 페이지에서는 어떤 시장이 해당하는지, 로컬 검색 엔진이 실제로 어떻게 동작하는지, 그리고 그 점유율 수치를 어떻게 읽어야 하는지 설명합니다.

> **TL;DR.** Google ≈ 전 세계 90%. 예외는 러시아(Yandex ≈ 73%), 한국(Naver ≈ 46–63%, 집계 방식에 따라 다름), 대만(Yahoo! ≈ 13%), 체코(Seznam ≈ 12%), 일본(Yahoo! ≈ 9%), 베트남(Cốc Cốc ≈ 4%)입니다. 로컬 검색 엔진을 신경 쓸 가치가 있는지는 세 가지로 갈립니다. **자체 색인**이 있고, **자체 웹마스터 도구**가 있고, 사용자가 **다르게 검색**한다는 것입니다. 어떤 시장이 이 세 가지 중 하나라도 충족하지 못하면 Google 최적화로 충분합니다.

## 다른 검색 엔진도 정말 최적화해야 할까?

먼저 스스로에게 물어보세요. *내 사용자는 어디에 있고, 그 시장 사람들이 검색하는 방식대로 검색하는가?*

대부분의 사이트는 한 나라를 대상으로 판매합니다. 그 나라가 미국, 영국, 독일, 프랑스, 인도, 브라질이거나 동남아시아 대부분이라면 Google과 그 위성 한두 개가 전부입니다. 사용자가 러시아, 한국, 체코, 베트남, 일본, 대만에 있다면 답이 달라지며, 이 페이지에서 그 내용을 정확히 설명합니다.

함정은 "로컬"이라고 해서 자동으로 "최적화할 가치가 있다"는 뜻은 아니라는 점입니다. 로컬 검색 엔진이 노력을 들일 만한 경우는 **빌려 올 수 없는 색인**을 가지고 있을 때뿐입니다. 로컬 검색 엔진이 Google의 결과를 다른 껍데기로 다시 보여 주는 것뿐이라면 Google에서의 순위가 이미 그 엔진까지 커버하므로, 두 번째 전략을 세워 봐야 일만 늘어납니다.

## 모두가 인용하는 숫자, 그리고 그것이 흥미로운 부분을 가리는 이유

2025년 전 세계 검색 점유율입니다. 월별 데이터의 평균입니다.

[![2025년 전 세계 검색 점유율](https://x-cmd.com/draw?type=pie&t=market-mono&unit=%25&title=Worldwide%20search%20share%202025&labels=Google,Bing,Yandex,Yahoo!,DuckDuckGo,Baidu,Naver,CocCoc,Ecosia,Other&values=89.9,4.0,2.2,1.4,0.8,0.7,0.3,0.2,0.1,0.4)](https://x-cmd.com/draw/explore?type=pie&t=market-mono&unit=%25&title=Worldwide%20search%20share%202025&labels=Google,Bing,Yandex,Yahoo!,DuckDuckGo,Baidu,Naver,CocCoc,Ecosia,Other&values=89.9,4.0,2.2,1.4,0.8,0.7,0.3,0.2,0.1,0.4)

남은 몫의 목록으로 읽으세요. Google이 쿼리 열 개 중 아홉 개를 가져가고, 나머지를 모두 합쳐 약 열 개 중 하나입니다. Bing이 4%로 2위인 이유는 사용자의 사랑이 아닙니다. Windows와 Edge에서 기본 검색 엔진으로 탑재되어 있고, 많은 사람이 이를 바꾸지 않기 때문입니다. Yandex가 2.2%로 3위인 것은 거의 전적으로 러시아 시장을 차지하고 있기 때문입니다. 1% 미만은 전 세계 기준으로는 반올림 오차이지만, 그중 여러 엔진은 자국 시장을 지배합니다.

이 챕터의 교훈이 이 차트 하나에 담겨 있습니다. **전 세계 점유율은 시장 점유율이 아닙니다.** 전 세계 0.3%인 검색 엔진이 한 나라에서는 과반을 차지할 수 있습니다.

## 로컬 검색 엔진이 취할 수 있는 세 가지 형태

로컬 검색 엔진이 중요한 시장을 찾았다면, 다음 질문은 그것이 어떤 종류의 엔진인가입니다. 형태는 세 가지뿐이며, 작업에 미치는 영향은 매우 다릅니다.

### 1. 독립 색인

엔진이 직접 웹을 크롤링하고 찾은 것을 순위화합니다. Naver, Yandex, Baidu, Seznam, Cốc Cốc가 이런 방식입니다.

두 번째 SEO 전략이 필요한 것은 이 형태뿐입니다. 엔진에 자체 크롤러, 자체 순위 신호, 자체 웹마스터 도구가 있다면 Google에 제출해 놓고 기다리는 것만으로는 부족합니다. 그 엔진의 방식대로 그곳에도 색인되어야 합니다.

### 2. 라이선스 래퍼

다른 곳의 색인을 빌려 오고, 자체 인터페이스와 자체 버티컬, 때로는 자체 순위 레이어를 얹습니다. Yahoo! JAPAN은 Google의 색인에서 결과를 가져오고, Yahoo! 대만도 마찬가지입니다. Ecosia는 Bing의 색인 위에서 동작하면서 자체 기후 데이터를 더합니다.

이 형태는 훨씬 적은 비용으로 커버할 수 있습니다. Google 작업의 대부분이 그대로 이어집니다. 이어지지 않는 것은 *표시 방식*과 관련된 모든 것입니다. 어떤 결과가 먼저 나오는지, 리치 결과 카드가 붙는지, 제목과 설명이 어떻게 잘리는지, 그리고 엔진 자체 생태계의 버티컬 전체가 오가닉 목록 앞에 놓이는지 같은 것들입니다.

### 3. 메타 검색

엔진이 쿼리를 다른 엔진들에 보내고 돌아온 결과를 합칩니다. Startpage, MetaGer, Qwant는 모두 한때 이런 방식으로 운영되었습니다.

최적화하는 입장에서는 거의 공짜입니다. Startpage가 Google을 프록시한다면 Google에서의 순위가 곧 Startpage에서의 순위입니다. 따로 제출할 것도, 새로 익힐 도구도 없습니다.

## 진짜 로컬 강자가 있는 시장은 어디인가

우리가 다루는 각 시장에서 Google의 가장 큰 경쟁자입니다. 2025년 평균 기준입니다.

[![시장별 Google의 최대 경쟁자 2025](https://x-cmd.com/draw?type=hbar&t=opendata&unit=%25&title=Biggest%20rival%20to%20Google%20by%20market%202025&labels=Russia%20-%20Yandex,South%20Korea%20-%20Naver,Taiwan%20-%20Yahoo!,Czechia%20-%20Seznam,Japan%20-%20Yahoo!,Germany%20-%20Bing,France%20-%20Bing,Philippines%20-%20Bing,Netherlands%20-%20Bing,Brazil%20-%20Bing,Vietnam%20-%20CocCoc,Indonesia%20-%20Bing,Thailand%20-%20Bing,India%20-%20Bing&values=73.2,45.6,13.3,11.6,9.4,6.4,5.4,5.7,4.9,5.9,4.4,2.5,1.4,1.3)](https://x-cmd.com/draw/explore?type=hbar&t=opendata&unit=%25&title=Biggest%20rival%20to%20Google%20by%20market%202025&labels=Russia%20-%20Yandex,South%20Korea%20-%20Naver,Taiwan%20-%20Yahoo!,Czechia%20-%20Seznam,Japan%20-%20Yahoo!,Germany%20-%20Bing,France%20-%20Bing,Philippines%20-%20Bing,Netherlands%20-%20Bing,Brazil%20-%20Bing,Vietnam%20-%20CocCoc,Indonesia%20-%20Bing,Thailand%20-%20Bing,India%20-%20Bing&values=73.2,45.6,13.3,11.6,9.4,6.4,5.4,5.7,4.9,5.9,4.4,2.5,1.4,1.3)

눈에 띄는 점이 두 가지 있습니다. 첫째, 의미 있는 막대는 상위 다섯 개입니다. 러시아, 한국, 대만, 체코, 일본입니다. 그 아래에서는 "로컬" 엔진이 Bing 기본 설정의 꼬리일 뿐이며, Google과 Bing으로 시장이 커버됩니다.

둘째, 막대에 *어떤* 엔진이 올라 있는지 보세요. 독일, 프랑스, 브라질, 필리핀, 네덜란드, 인도에 Bing이 있다는 것은 Bing 웹마스터 도구 계정, 사이트맵, [IndexNow](https://www.indexnow.org/)라는 한 벌의 작업으로 이 시장들을 한꺼번에 커버할 수 있다는 뜻입니다. Bing의 색인은 Yahoo 검색, DuckDuckGo, Ecosia에도 공급되므로, Bing에 색인된 사이트는 하나의 비용으로 네 개 엔진에 도달합니다.

같은 내용을 표로 전부 정리했습니다. 형태와, 그 시장이 주목할 만한지를 가르는 도구를 함께 담았습니다.

| 시장 | 최대 경쟁자 | 2025년 점유율 | 형태 | 자체 웹마스터 도구? |
| --- | --- | ---: | --- | --- |
| 러시아 | Yandex | 73.2% | 독립 색인 | 있음 — [Yandex.Webmaster](https://webmaster.yandex.com/) |
| 대한민국 | Naver | 45.6% | 독립 색인 | 있음 — [Naver Search Advisor](https://searchadvisor.naver.com/) |
| 대만 | Yahoo! 대만 | 13.3% | 라이선스 래퍼(Google 색인) | 없음 — Google과 같은 색인 |
| 체코 | Seznam | 11.6% | 독립 색인 | 있음 — [Seznam Webmaster Tools](https://reporter.seznam.cz/wm/) |
| 일본 | Yahoo! JAPAN | 9.4% | 라이선스 래퍼(Google 색인) | 없음 — Google과 같은 색인 |
| 독일 | Bing | 6.4% | 독립 색인(미국) | 있음 — [Bing Webmaster Tools](https://www.bing.com/webmasters) |
| 브라질 | Bing | 5.9% | 독립 색인(미국) | 있음 — Bing Webmaster Tools |
| 필리핀 | Bing | 5.7% | 독립 색인(미국) | 있음 — Bing Webmaster Tools |
| 프랑스 | Bing | 5.4% | 독립 색인(미국) | 있음 — Bing Webmaster Tools |
| 네덜란드 | Bing | 4.9% | 독립 색인(미국) | 있음 — Bing Webmaster Tools |
| 베트남 | Cốc Cốc | 4.4% | 독립 색인 | 있음 — Cốc Cốc 광고/크롤러 도구 |
| 인도네시아 | Bing | 2.5% | 독립 색인(미국) | 있음 — Bing Webmaster Tools |
| 태국 | Bing | 1.4% | 독립 색인(미국) | 있음 — Bing Webmaster Tools |
| 인도 | Bing | 1.3% | 독립 색인(미국) | 있음 — Bing Webmaster Tools |

점유율은 [StatCounter](https://gs.statcounter.com/search-engine-market-share/all/south-korea)의 2025년 연간 평균이며 소수점 첫째 자리까지 반올림했습니다. 한국의 Naver 수치는 쿼리 수 기준으로는 훨씬 높습니다. 다음 섹션을 참고하세요.

짚어 둘 그룹이 하나 있습니다. 독일, 프랑스, 네덜란드, 오스트리아에는 규모는 작지만 목소리가 큰 프라이버시 우선 검색 엔진들이 있습니다. [Ecosia](https://www.ecosia.org/)(베를린, Bing 색인 위에서 동작하며 광고 수익을 나무 심기에 기부), [Startpage](https://www.startpage.com/)(네덜란드, EU 서버에서 Google 결과를 프록시), [Qwant](https://www.qwant.com/)(프랑스, EU 호스팅, Bing을 떠난 뒤로는 자체 색인), [MetaGer](https://metager.org/)(독일, 메타 검색)입니다. 합쳐서 각 시장의 1%에서 2% 사이로, 표에 올릴 만큼은 실재하지만 별도 전략을 정당화하기에는 너무 작습니다. 이들이 의미 있는 것은 해당 국가의 프라이버시 논의를 보여 주는 신호이고, 그중 둘이 Bing 색인 위에서 돌아가기 때문에 어차피 하게 될 Bing 작업에 함께 따라온다는 점 때문입니다.

## 수치가 서로 다른 이유 — 숫자만이 아니라 측정 방식을 읽어라

한국의 시장 점유율을 찾아보면 적어도 세 가지 다른 답이 나옵니다. 모두 실제 수치입니다. 측정하는 대상이 다를 뿐입니다.

**StatCounter**는 *리퍼럴*, 즉 검색 엔진에서 웹사이트로 나가는 클릭을 셉니다. **InternetTrend**는 *쿼리*를 세며, 엔진 자체 페이지에서 답이 끝나는 것도 포함합니다.

한국은 이 차이가 가장 큰 시장입니다. Naver가 한국어 질문의 상당 부분을 Naver 안에서 답하기 때문입니다. 지식iN 답변, 블로그 결과, 카페 글, 플레이스 정보 등이 그렇습니다. 한국 사용자는 여러분의 사이트를 한 번도 클릭하지 않고도 완전한 답을 얻을 수 있으므로 StatCounter에는 그 방문이 잡히지 않습니다.

2025년 기준으로 두 출처는 다음과 같이 말합니다.

| 검색 엔진 | InternetTrend(쿼리) | StatCounter(리퍼럴) |
| --- | ---: | ---: |
| Naver | 62.9% | 45.6% |
| Google | 29.6% | 45.8% |
| Bing | 3.1% | 5.0% |
| Daum | 2.9% | 1.2% |

같은 시장, 같은 해에 17포인트 차이가 납니다. 어느 쪽이 "맞는지"는 무엇을 측정하려는지에 달렸습니다. *내가 얼마나 많은 검색을 확보할 수 있는가*를 묻는다면 쿼리 수치를 쓰세요. *방문자를 얼마나 얻을 수 있는가*를 묻는다면 리퍼럴 수치를 쓰거나, 더 좋게는 자체 애널리틱스를 쓰세요.

같은 함정은 어디에나 있습니다. 블로그가 점유율을 제시하면 행동하기 전에 측정 방법부터 찾아보세요. 출처, 날짜, 측정 기준 없이 나온 숫자는 대개 틀렸고, 독립된 두 트래커와 모순되는 숫자도 대개 틀렸습니다.

## 로컬 시장에 진입하면 실제로 무엇이 달라지는가

중요도 테스트를 통과하는 것은 시작일 뿐입니다. 로컬 강자가 있는 시장은 보통 미국과 네 가지 구체적인 면에서 다릅니다.

**언어는 번역이 아닙니다.** 한국이나 체코의 검색자는 번역된 키워드가 아니라, 현지인이 현지 질문을 던지는 방식으로 입력합니다. 한국어 쿼리는 자연스러운 완전한 문장인 경우가 많고, 체코어 쿼리에는 부주의한 URL 설계에서 사라져 버리는 발음 부호가 들어 있습니다. 기계 번역은 사용자에게도 엔진에게도 기계 번역으로 읽힙니다.

**결과 페이지는 링크 목록이 아닙니다.** Naver는 블로그, 카페, 플레이스, 쇼핑, 지식 답변 등 자체 버티컬로 *스마트블록*을 구성합니다. 페이지 상단은 여러분의 웹사이트가 아닙니다. Naver에서는 오가닉 페이지에서 순위를 얻는 것만큼 버티컬 생태계 *안에* 존재하는 것이 중요합니다.

**제출은 별개의 작업입니다.** Google Search Console은 Naver, Seznam, Yandex에는 아무 역할도 하지 않습니다. 각각 고유의 소유권 확인 절차, 고유의 사이트맵 엔드포인트, 때로는 고유의 색인 프로토콜이 있습니다. Seznam과 Yandex는 둘 다 [IndexNow](https://www.indexnow.org/)를 받으므로, 빠른 색인은 기다리는 문제가 아니라 해결된 문제가 됩니다.

**링크의 의미가 다릅니다.** 로컬 엔진이 자체 색인으로 순위를 매기는 시장에서는 현지 디렉터리나 현지 뉴스 사이트의 링크가, 같은 링크가 해외 사이트에서 Google로 올 때보다 훨씬 큰 비중을 갖습니다. 체코 사이트에서 오는 체코어 링크가 통화입니다.

## 로컬 검색 엔진이 중요한지 판단하는 방법

순서대로 던지는 여섯 가지 질문으로, 두 번째 엔진이 무언가를 바꾸는 시장과 아무것도 바꾸지 않는 시장을 가를 수 있습니다.

1. **그 시장이 내 트래픽에서 얼마나 큰가?** 세션의 약 5% 미만이면, 그 나라 로컬 엔진의 자국 점유율이 어떻든 내 수치를 크게 움직일 수 없습니다.
2. **로컬 엔진에 자체 색인이 있는가?** Google이나 Bing의 결과를 다시 보여 주는 것이라면 Google·Bing 작업이 이미 거기까지 닿아 있습니다. 따로 할 일은 없습니다.
3. **자체 웹마스터 도구가 있는가?** Naver, Seznam, Yandex, Baidu, Bing은 각각 하나씩 운영합니다. 도구가 없는 엔진은 예외 없이 다른 곳의 색인에 얹혀 있습니다.
4. **자체 버티컬 생태계가 있는가?** Naver, Daum, Kakao, Cốc Cốc, Seznam에는 웹 검색 결과에서의 순위뿐 아니라 그 안에 존재하는 것이 곧 노출인 서비스가 있습니다.
5. **쿼리 언어가 다른가?** 한국어, 일본어, 체코어, 베트남어 쿼리는 현지 언어의 문장이며, 기계 번역된 페이지는 이에 제대로 답하지 못합니다.
6. **여러 엔진이 하나의 제출을 공유하는가?** Bing의 색인은 Yahoo, DuckDuckGo, Ecosia에 공급되고, IndexNow는 Bing, Yandex, Seznam에 함께 닿습니다.

## 다음으로 볼 곳

아래의 각 시장에는 로컬 엔진, 출처가 있는 점유율 수치, 해당 시장의 실제 검색 방식, 제출 워크플로를 담은 전용 페이지가 있습니다. 하나만 읽는다면 [한국](https://x-cmd.com/seo/korea)을 읽으세요. 실제로 경쟁하는 로컬 엔진의 가장 명확한 사례이고, 두 측정 방식이 가장 크게 엇갈리는 시장입니다.

[글로벌 엔진](https://x-cmd.com/seo/google-seo)과 [중국 엔진](https://x-cmd.com/seo/baidu)의 엔진 페이지에서는 기본 개념을 다룹니다. 크롤러가 무엇인지, 색인이 무엇인지, [IndexNow](https://www.indexnow.org/)가 어디에 들어맞는지입니다.

## 출처 및 공식 리소스

- **[StatCounter 검색 엔진 시장 점유율](https://gs.statcounter.com/search-engine-market-share/all/south-korea)** — 이 챕터 전반에서 사용한 리퍼럴 기반 수치.
- **[Naver tops 60% in Korea's search market (Yonhap)](https://en.yna.co.kr/view/AEN20260104002400320)** — InternetTrend의 쿼리 수 기준 수치.
- **[Naver Search Advisor](https://searchadvisor.naver.com/)** — Naver의 웹마스터 도구.
- **[Seznam Webmaster Tools](https://reporter.seznam.cz/wm/)** — Seznam의 웹마스터 도구.
- **[Yandex.Webmaster](https://webmaster.yandex.com/)** — Yandex의 웹마스터 도구.
- **[IndexNow](https://www.indexnow.org/)** — 공용 즉시 제출 프로토콜.
- **[JFTC — Mobile Software Competition Act](https://www.jftc.go.jp/en/pressreleases/yearly-2025/March/250331.html)** — 일본의 스마트폰 검색 관련 규정.
- **[x-cmd/draw](https://github.com/x-cmd/draw)** — 이 페이지의 그림에 사용한 차트 엔드포인트.
