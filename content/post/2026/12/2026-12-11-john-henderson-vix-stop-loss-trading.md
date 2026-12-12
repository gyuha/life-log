---
title: "VIX 20이면 쉬고 8% 손절? John Henderson 트레이딩 쇼츠 팩트체크"
date: 2026-12-11T00:00:00+09:00
draft: false
categories:
  - 경제
tags:
  - 투자
description: "John Henderson 인터뷰를 요약한 쇼츠의 VIX 20 회피, 10~15% 익절, 8% 손절, 51% 적중률 주장을 원본 자막과 Cboe·SEC 자료로 구분해 설명한다."
---

“주식으로 진짜 부자가 되려면 이렇게 하라”는 쇼츠는 한 트레이더가 절반 가까이 틀리면서도 큰돈을 벌었다고 소개한다. 핵심 규칙은 세 가지다. **VIX가 20을 넘으면 거래를 쉬고, 거래량이 급증한 종목이 1~2일 안에 10~15% 오르면 팔며, 8% 하락하면 손절한다.** [쇼츠 원문](https://youtube.com/shorts/V63R8yBGFTs)의 자동 자막은 이를 “1억 3,700만 원으로 80억을 번 존 헨더슨”이라고 옮긴다.

하지만 원본 인터뷰를 확인하면 숫자와 맥락에 차이가 있다. 원본 영상은 John Henderson을 소개하면서 **10만 달러를 600만 달러 이상으로 키웠고 7,000% 이상의 수익률을 기록했다**고 설명한다. 쇼츠의 원화 환산 숫자는 원본 제목·자막과 일치하지 않는다. 따라서 이 글은 매매법을 따라 하라고 권하지 않고, 원본에서 확인되는 원칙과 검증되지 않은 일반화를 분리한다.

<!--more-->

## Sources

- [입력 쇼츠: 주식으로 부자가 되려면 이렇게 하라는 영상](https://youtube.com/shorts/V63R8yBGFTs) — 한국어 자동 생성 자막을 확인했다.
- [원본 인터뷰: Professional Trader: Inflection Point Trading Made Him 7000%](https://www.youtube.com/watch?v=ALJreq_g3gM) — John Henderson의 원문 소개와 인터뷰 자막을 대조했다.
- [Cboe VIX FAQ](https://www.cboe.com/tradable_products/vix/faqs) — VIX의 산출 대상과 의미를 확인했다.
- [Investor.gov: Stop, Stop-Limit, and Trailing Stop Orders](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-15) — 손절 주문의 작동 방식과 가격 변동 위험을 확인했다.

## 쇼츠의 숫자와 원본 인터뷰는 다르다

쇼츠는 1억 3,700만 원으로 80억을 벌었다고 말하지만, 원본 영상의 소개는 “$100,000를 $6 million 이상으로 만들었다”는 내용이다. 원본은 2017년 8월부터 2025년 3월까지 7,000% 이상의 수익률이라는 설명도 덧붙인다. [원본 00:00](https://youtu.be/ALJreq_g3gM?t=0) · [원본 00:15](https://youtu.be/ALJreq_g3gM?t=15)

두 표현은 환율을 적용해도 같은 숫자가 아니다. 쇼츠 자막이 다른 영상·기사의 수치를 섞었거나 자동 번역 과정에서 변형됐을 가능성을 열어 두어야 한다. 원본 인터뷰 역시 개인의 계좌·거래명세를 감사한 성과 보고서가 아니므로, 소개 문구만으로 누구나 재현할 수 있는 수익률이라고 볼 수 없다.

```mermaid
flowchart TD
    A["쇼츠 자막"] --> B["1억 3,700만 원 → 80억"]
    C["원본 인터뷰 소개"] --> D["$100,000 → $6M 이상"]
    B --> E{"숫자가 일치하는가?"}
    D --> E
    E -->|"아니오"| F["원본 기준으로만 확인하고 일반화 보류"]
    classDef sourceTone fill:#c5dcef,color:#333,stroke:#7fa5c4
    classDef claimTone fill:#ffc8c4,color:#333,stroke:#c9817d
    classDef checkTone fill:#fde8c0,color:#333,stroke:#c9a768
    classDef resultTone fill:#c0ecd3,color:#333,stroke:#80b995
    class A,C sourceTone
    class B,D claimTone
    class E checkTone
    class F resultTone
```

## “절반을 틀려도 번다”의 실제 의미

원본 인터뷰에서 Henderson은 2024년 자신의 적중률이 51%였다고 말하며, 중요한 것은 승률이 아니라 **이기는 포지션을 유지하고 지는 포지션을 자르는 것**이라고 설명한다. [원본 58:40](https://youtu.be/ALJreq_g3gM?t=3520) 이 말은 손익비가 승률과 함께 봐야 한다는 뜻이다.

예를 들어 1번 이겼을 때 평균 +3, 1번 졌을 때 평균 -1이라면 승률이 40%여도 거래비용 전 기대값은 양수일 수 있다. 반대로 승률이 70%여도 드문 대형 손실 하나가 누적 수익을 모두 지울 수 있다. 따라서 “51% 적중”만으로 전략의 우수성을 평가할 수 없다.

```mermaid
flowchart TD
    A["승률"] --> C["기대값 계산"]
    B["평균 이익·평균 손실"] --> C
    D["수수료·슬리피지"] --> C
    C --> E{"장기 기대값이 양수인가?"}
    E -->|"예"| F["그래도 낙폭·파산위험 점검"]
    E -->|"아니오"| G["승률이 높아도 전략 재검토"]
    classDef inputTone fill:#c5dcef,color:#333,stroke:#7fa5c4
    classDef calcTone fill:#fde8c0,color:#333,stroke:#c9a768
    classDef safeTone fill:#c0ecd3,color:#333,stroke:#80b995
    classDef dangerTone fill:#ffc8c4,color:#333,stroke:#c9817d
    class A,B,D inputTone
    class C,E calcTone
    class F safeTone
    class G dangerTone
```

## VIX 20은 절대 신호가 아니라 개인의 위험관리 기준이다

Henderson은 자신이 감정적인 편이라 VIX가 20을 넘으면 거래하지 않는다고 말한다. VIX가 20 아래, 중간 10대일 때 더 차분한 환경을 선호한다는 **개인용 fail-safe** 설명이다. [원본 02:27](https://youtu.be/ALJreq_g3gM?t=147)

Cboe에 따르면 VIX는 S&P 500 옵션 가격에서 계산한 향후 30일 기대 변동성의 지표다. 방향을 예측하는 지수가 아니라 “얼마나 크게 움직일 것으로 가격에 반영됐는가”를 나타낸다. [Cboe VIX FAQ](https://www.cboe.com/tradable_products/vix/faqs) 따라서 VIX 20은 시장 전체에 적용되는 매수·매도 경계선이 아니다. Cboe도 20이라는 수준은 관습적으로 많이 언급되지만 임의적 기준이라고 설명한다.

```mermaid
flowchart TD
    A["SPX 옵션 가격"] --> B["VIX 계산"]
    B --> C["향후 30일 기대 변동성"]
    C --> D["개인 위험관리 기준"]
    D --> E{"VIX ≥ 20?"}
    E -->|"예"| F["포지션 축소·거래 중단을 검토"]
    E -->|"아니오"| G["다른 조건과 함께 판단"]
    classDef marketTone fill:#c5dcef,color:#333,stroke:#7fa5c4
    classDef signalTone fill:#e0c8ef,color:#333,stroke:#a183bd
    classDef actionTone fill:#fde8c0,color:#333,stroke:#c9a768
    classDef altTone fill:#c0ecd3,color:#333,stroke:#80b995
    class A marketTone
    class B,C signalTone
    class D,E actionTone
    class F,G altTone
```

VIX가 높을 때 쉬는 규칙은 손실 회피에 도움이 될 수 있지만, 반대로 급락 뒤 반등 구간을 놓칠 수 있다. 더구나 VIX는 미국 대형주 옵션의 기대 변동성을 반영하므로 한국 개별주, 암호자산, 특정 테마주의 위험을 그대로 측정하지 않는다.

## 10~15% 익절과 8% 손절은 백테스트가 필요한 숫자다

쇼츠는 거래량이 급증한 종목이 하루나 이틀 사이 10~15% 오르면 팔고, 8% 빠지면 즉시 끊으라고 한다. 원본 인터뷰에서도 Henderson은 1~2일에 10~15%가 오르는 종목을 언급하고, 스윙 트레이드에는 보통 8% 손절을 쓴다고 말한다. [원본 01:18](https://youtu.be/ALJreq_g3gM?t=78) · [원본 39:44](https://youtu.be/ALJreq_g3gM?t=2384)

그러나 이는 그의 포지션 크기·매수 기준·보유 종목·시장 환경에 맞춘 규칙이다. 모든 종목에 8%를 적용하면 변동성이 큰 종목은 정상적인 일중 흔들림에도 손절될 수 있고, 변동성이 낮은 종목에는 지나치게 넓을 수 있다.

SEC의 Investor.gov는 손절 주문이 특정 가격에 도달하면 시장가 주문으로 바뀔 수 있으며, 빠른 시장에서는 실제 체결 가격이 손절 가격과 달라질 수 있다고 설명한다. [Investor.gov 손절 주문 안내](https://www.investor.gov/introduction-investing/general-resources/news-alerts/alerts-bulletins/investor-bulletins-15) 따라서 8% 손절은 손실을 정확히 8%로 제한하는 보증서가 아니다.

```mermaid
flowchart TD
    A["매수"] --> B["포지션 크기·변동성 기록"]
    B --> C["익절·손절 규칙 사전 설정"]
    C --> D{"가격이 기준 도달?"}
    D -->|"익절"| E["수익 실현 후 비용·세금 기록"]
    D -->|"손절"| F["시장가 전환·슬리피지 확인"]
    D -->|"아니오"| G["새 정보와 추세 재평가"]
    classDef tradeTone fill:#c5dcef,color:#333,stroke:#7fa5c4
    classDef ruleTone fill:#fde8c0,color:#333,stroke:#c9a768
    classDef outcomeTone fill:#c0ecd3,color:#333,stroke:#80b995
    classDef riskTone fill:#ffc8c4,color:#333,stroke:#c9817d
    class A,B tradeTone
    class C,D ruleTone
    class E,G outcomeTone
    class F riskTone
```

실전에서 검증하려면 최소한 진입 기준, 종목별 변동성, 포지션 크기, 거래비용, 갭 하락, 손절 후 재진입 규칙을 고정한 뒤 과거 데이터와 별도 기간에서 테스트해야 한다. 결과는 수익률 하나가 아니라 최대낙폭, 손익비, 연속 손실, 회전율, 생존기간으로 평가해야 한다.

## 핵심 요약

1. 쇼츠의 원화 수익 숫자는 원본 인터뷰의 “$100,000에서 $6M 이상”이라는 소개와 일치하지 않는다.
2. 원본에서 확인되는 핵심은 승률 51% 자체가 아니라 손실을 작게 자르고 이익 포지션을 오래 유지하려는 손익 구조다.
3. VIX 20은 Henderson 개인의 위험관리 기준이다. Cboe의 VIX는 향후 30일 S&P 500 기대 변동성을 나타내며, 모든 시장과 종목에 통하는 방향 신호가 아니다.
4. 10~15% 익절과 8% 손절은 특정 트레이더의 경험칙이다. 손절 주문도 급변장에서는 지정 가격보다 불리하게 체결될 수 있다.

## 결론

이 쇼츠에서 배울 수 있는 것은 “8%에서 무조건 팔면 부자가 된다”는 공식이 아니다. 더 유용한 교훈은 **자신의 손실 한도와 거래하지 않을 조건을 사전에 정하고, 그 규칙을 비용과 낙폭까지 포함해 검증하라**는 것이다. VIX 20, 10~15%, 8%라는 숫자는 출발점일 뿐이며, 투자자의 자본·시장·시간 간격에 맞춘 검증 없이는 투자 신호가 될 수 없다.
