---
title: "51줄 Python이 2600만 달러를 벌었다? UChicago 트레이딩 콘테스트 해부"
date: 2026-12-05T00:00:00+09:00
draft: false
categories:
  - 경제
tags:
  - 투자
  - 생성형ai
description: "학생팀의 2022 UChicago 트레이딩 콘테스트 수익 $26,850,723 주장을 공개 저장소와 노트북으로 대조하고, 시장조성처럼 보이는 설명과 실제 Black–Litterman 리밸런싱 구조를 구분한다."
---

“학생팀이 라이브 트레이딩 콘테스트에서 2600만 달러를 벌었다. Python은 51줄이고, 가격 방향을 맞히는 대신 현재가보다 조금 낮은 매수 주문과 조금 높은 매도 주문을 계속 냈다”는 X 게시물이 화제가 됐다. [원문 게시물](https://x.com/foodloss_otoko/status/2124557763594637648?a=VEbItZUyOwwr34T0YTo&s=35)의 영상에는 `uchicago_case3` GitHub 화면과 `UChicago 2022`, `3rd place`, `live round P&L $26M+`, `Black-Litterman`이라는 문구가 보인다.

다만 공개 저장소가 말하는 것은 **2022년 대회 라이브 라운드의 종료 P&L**이지, 학생들이 실제 증권시장에서 2600만 달러의 현금을 인출했다는 감사된 실적이 아니다. 또한 영상의 “양쪽에 주문을 둔다”는 요약과 저장소의 실제 코드인 **예측 데이터 기반 포트폴리오 리밸런싱**은 같은 전략이라고 단정하기 어렵다.

<!--more-->

## Sources

- [X 원문: 학생팀의 2600만 달러·51줄 Python 주장](https://x.com/foodloss_otoko/status/2124557763594637648?a=VEbItZUyOwwr34T0YTo&s=35) — 일본어 게시물과 첨부 영상의 화면을 확인했다.
- [GitHub: aardisaputra/uchicago_case3](https://github.com/aardisaputra/uchicago_case3) — README의 대회·수익·모델 설명과 `case3.ipynb` 구조를 확인했다.
- [UChicago Trading Competition 공식 페이지](https://tradingcompetition.uchicago.edu/competition.html) — 2022년 대회와 순위의 공식 맥락을 확인했다.
- [Investor.gov: AI와 투자 사기 경고](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-alerts/artificial-intelligence-fraud) — AI·온라인 정보만으로 투자 결정을 내리지 말라는 주의사항을 참고했다.
- [ESMA: Using AI for Investing](https://www.esma.europa.eu/sites/default/files/2025-03/ESMA_Warning_on_the_use_of_AI_-_EN.pdf) — AI 출력의 부정확성·불완전성·최신성 한계를 참고했다.

## 먼저 확인할 수 있는 사실과 확인할 수 없는 사실

GitHub README는 이 프로젝트를 “UChicago Trading Competition 2022 Case 3의 Stock Portfolio Rebalancing Bot”이라고 설명한다. README가 직접 적은 수치는 **3위**와 **라이브 라운드 종료 수익 $26,850,723**이며, 전략은 **Black–Litterman 모델 기반**이다. 이는 원문 영상의 큰 숫자와 일치하지만, 저장소 자체가 대회 운영 서버의 원장이나 거래 명세를 제공하는 것은 아니다.

UChicago 공식 페이지는 해당 행사가 알고리즘 트레이딩 대회라는 맥락과 2022년 순위를 확인해 준다. 그러나 공식 페이지에서 README의 정확한 `$26,850,723` 계산 과정까지 확인되지는 않는다. 따라서 이 글에서는 숫자를 “공개 저장소가 보고한 대회 P&L”로 표현한다.

```mermaid
flowchart TD
    A["X 게시물의 주장"] --> B["GitHub README 대조"]
    B --> C["3위·라이브 라운드 P&L $26,850,723"]
    C --> D{"실제 현금 수익인가?"}
    D -->|"공개 자료만으로 확정 불가"| E["대회 점수·시뮬레이션 조건으로 한정"]
    D -->|"추가 원장·규정 확인"| F["독립 검증 필요"]
    classDef claimTone fill:#ffc8c4,color:#333,stroke:#c9817d
    classDef evidenceTone fill:#c5dcef,color:#333,stroke:#7fa5c4
    classDef cautionTone fill:#fde8c0,color:#333,stroke:#c9a768
    class A claimTone
    class B,C evidenceTone
    class D,E,F cautionTone
```

## “현재가 아래 매수·위 매도”는 시장조성의 직관이다

게시물의 설명만 보면 전략은 현재 가격 주변에 매수호가(bid)와 매도호가(ask)를 동시에 두고 체결될 때 스프레드를 얻는 **양면 호가**에 가깝다.

```mermaid
flowchart TD
    A["참고 가격"] --> B["조금 낮은 매수호가"]
    A --> C["조금 높은 매도호가"]
    B --> D["매수 체결"]
    C --> E["매도 체결"]
    D --> F["재고·가격위험 관리"]
    E --> F
    F --> G["스프레드·수수료·슬리피지 반영"]
    classDef priceTone fill:#c5dcef,color:#333,stroke:#7fa5c4
    classDef quoteTone fill:#c0ecd3,color:#333,stroke:#80b995
    classDef riskTone fill:#ffc8c4,color:#333,stroke:#c9817d
    classDef resultTone fill:#fde8c0,color:#333,stroke:#c9a768
    class A priceTone
    class B,C quoteTone
    class D,E,F riskTone
    class G resultTone
```

이 구조는 “가격 방향을 맞히지 않아도 된다”는 장점처럼 들리지만, 주문이 한쪽만 체결되면 재고가 쌓인다. 급격한 가격 이동, 체결 지연, 수수료, 호가 우선순위, 정보가 빠른 상대의 **역선택(adverse selection)**도 결과를 바꾼다. 그러므로 매수·매도 주문을 놓는다는 설명만으로 안정적인 수익 전략이라고 결론 내릴 수 없다.

## 공개 노트북은 오히려 포트폴리오 리밸런싱에 가깝다

`case3.ipynb`를 읽으면 단순한 51줄짜리 호가 봇만 보이는 것이 아니다. 코드에는 9개 자산의 가격과 세 명의 분석가 예측 데이터를 읽고, 로그수익률·분산-공분산 행렬·시가총액 가중치·시장 내재수익률을 계산하는 단계가 있다. 이후 Black–Litterman 식으로 기대수익률을 만들고 최종 포트폴리오 가중치를 반환한다.

```mermaid
flowchart TD
    A["9개 자산 가격"] --> B["로그수익률·공분산"]
    C["분석가 3명 예측"] --> D["시장 전망(view)"]
    E["시가총액·위험회피도"] --> F["시장 내재수익률"]
    B --> G["Black–Litterman 결합"]
    D --> G
    F --> G
    G --> H["기대수익률"]
    H --> I["목표 포트폴리오 가중치"]
    I --> J["다음 시점 리밸런싱"]
    classDef inputTone fill:#c5dcef,color:#333,stroke:#7fa5c4
    classDef modelTone fill:#e0c8ef,color:#333,stroke:#a183bd
    classDef outputTone fill:#c0ecd3,color:#333,stroke:#80b995
    class A,C,E inputTone
    class B,D,F,G,H modelTone
    class I,J outputTone
```

Black–Litterman은 시장 포트폴리오가 암묵적으로 반영하는 기대수익률에 투자자의 전망과 그 신뢰도를 결합하는 틀이다. 이 저장소에서는 `tau`, 위험회피 파라미터, picking matrix, 공분산 행렬을 사용해 여러 예측을 섞는다. 즉 “51줄”이라는 표현은 전체 아이디어와 데이터 준비·실행 환경을 대표하지 않는다. 저장소의 핵심 함수와 입력 CSV가 이미 존재하고, 실제 대회 러너와 체결 규칙은 별도 환경에 있었을 가능성이 있기 때문이다.

## 숫자를 재현하려면 무엇을 확인해야 하나

README의 P&L만 복사하는 대신 다음 순서로 검증해야 한다.

```mermaid
flowchart TD
    A["README의 P&L 주장"] --> B["대회 규정·초기자본 확인"]
    B --> C["노트북·CSV·파라미터 고정"]
    C --> D["동일 기간 재실행"]
    D --> E["수익·최대낙폭·회전율 계산"]
    E --> F["수수료·슬리피지·한도 반영"]
    F --> G["독립 기간·시나리오 검증"]
    classDef sourceTone fill:#c5dcef,color:#333,stroke:#7fa5c4
    classDef testTone fill:#fde8c0,color:#333,stroke:#c9a768
    classDef reportTone fill:#c0ecd3,color:#333,stroke:#80b995
    class A,B,C sourceTone
    class D,E,F testTone
    class G reportTone
```

특히 대회 P&L에는 실제 시장과 다른 가격·주문 체결 규칙, 포지션 한도, 평가 시점이 적용될 수 있다. 초기 자본, 레버리지, 거래비용, 미실현 손익 처리, 데이터가 미래 정보를 포함했는지(look-ahead bias)를 모르면 숫자만으로 전략의 우수성을 비교할 수 없다.

## 투자자 관점에서의 안전한 해석

AI가 붙은 쇼츠나 X 스레드는 복잡한 시스템을 “51줄”과 “2600만 달러”라는 두 숫자로 압축한다. Investor.gov와 ESMA도 온라인 AI 정보가 부정확하거나 불완전할 수 있으므로 그것만으로 투자 결정을 내리지 말라고 경고한다. 이 사례에서 안전한 결론은 다음 세 가지다.

- **확인된 것:** 공개 GitHub 프로젝트는 2022 UChicago 대회 Case 3, 3위, 종료 P&L $26,850,723, Black–Litterman 기반이라고 명시한다.
- **추정에 그치는 것:** X 영상의 양면 호가 설명이 저장소의 전체 구현과 동일한지, 또는 영상 편집자가 시장조성 직관으로 단순화했는지는 확인되지 않는다.
- **확인되지 않은 것:** 이 수익이 실제 현금 수익인지, 동일한 코드를 오늘의 거래소에서 재현할 수 있는지, 미래 데이터·대회 전용 규칙의 영향을 제거했는지는 공개 자료만으로 알 수 없다.

## 핵심 요약

1. `$26,850,723`은 GitHub README가 보고한 **2022 대회 라이브 라운드 P&L**이며, 감사된 실거래 수익으로 단정하면 안 된다.
2. “아래에 사고 위에 판다”는 설명은 시장조성의 직관이지만, 저장소의 노트북은 예측 데이터와 Black–Litterman을 이용한 포트폴리오 리밸런싱 구조를 보여준다.
3. 실제 전략을 평가하려면 대회 규정, 입력 데이터, 비용, 체결·재고 제약, 미래정보 누수와 독립 검증 결과를 함께 확인해야 한다.

## 결론

이 사례의 진짜 교훈은 짧은 코드가 거액을 보장한다는 것이 아니다. **시장 가정과 데이터·평가 규칙이 코드보다 먼저 결과를 만든다**는 점이다. 공개 저장소는 Black–Litterman 리밸런싱을 공부할 좋은 출발점이지만, X의 숫자를 투자 신호로 복사하기보다 동일한 입력과 비용을 고정한 재현 실험으로 다시 검증해야 한다.
