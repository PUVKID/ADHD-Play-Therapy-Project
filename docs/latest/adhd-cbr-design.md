<!-- ky-reader:start -->
<p align="center"><a href="../../README.md"><img src="../../assets/ky/mark.svg" alt="Home" width="24"/></a> &nbsp; <a href="adhd-cbr-design.md">한국어</a> &nbsp; · &nbsp; <a href="../../en/README.md">English overview</a> &nbsp; · &nbsp; <a href="https://puvkid.github.io/PUVKID/?lang=ko#project=ADHD-Play-Therapy-Project&amp;view=doc&amp;file=docs%2Flatest%2Fadhd-cbr-design.md"><strong>웹에서 보기 ↗</strong></a></p>
<p align="center"><a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md"><img src="../../assets/ky/l1.svg" alt="Level 1 · Beginner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md"><img src="../../assets/ky/l2.svg" alt="Level 2 · Explorer" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md"><img src="../../assets/ky/l3.svg" alt="Level 3 · Practitioner" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md"><img src="../../assets/ky/l4.svg" alt="Level 4 · Advanced" width="16%"/></a> <a href="../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md"><img src="../../assets/ky/l5.svg" alt="Level 5 · Expert" width="16%"/></a></p>
<p align="center"><img src="../../assets/ky/rule.svg" alt="" width="560"/></p>
<!-- ky-reader:end -->

<a id="-digital-play-therapy-algorithm-for-adhd-adolescent-patients"></a>

# Digital Play Therapy Algorithm for ADHD Adolescent Patients

<!-- reading-levels17:start -->
<details>
<summary><strong>읽기 수준 선택</strong></summary>

| 레벨 | 읽는 목적 |
| :---: | :--- |
| **[LEVEL 1 - Beginner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A81.md)** | 목적과 입력·출력을 쉬운 말로 이해하기 |
| **[LEVEL 2 - Explorer](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A82.md)** | 주요 기능과 전체 처리 흐름 살펴보기 |
| **[LEVEL 3 - Practitioner](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A83.md)** | 설정·실행 순서와 결과 확인하기 |
| **[LEVEL 4 - Advanced](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A84.md)** | 구현 선택과 조건·한계 비교하기 |
| **[LEVEL 5 - Expert](../%EC%9D%BD%EA%B8%B0%EC%95%88%EB%82%B4/%EB%A0%88%EB%B2%A85.md)** | 세부 근거와 재현 조건 검토하기 |

</details>
<!-- reading-levels17:end -->

청소년의 특성과 게임 반응을 사례로 보관하고, 비슷한 사례를 이용해 디지털 놀이치료 게임을 추천하는 설계 연구입니다.

[목적·구성·사용법·결과의 상세 안내](../versions/final-paper.md) · [프로젝트](../../README.md) · [전체 차수](../REVISION_INDEX.md)

<a id="-이-자료를-읽는-순서"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 이 자료를 읽는 순서

1.

PDF의 서론에서 ADHD 청소년을 위한 추천의 필요성과 기존 게임 기반 접근을 읽습니다.
2. Ⅱ장의 CBR 설명에서 사례에 무엇을 저장하고 새로운 사용자와 어떻게 연결하는지 따라갑니다.
3. 시스템 구조 그림에서 사용자·게임 후보·사례 검색·평가의 관계를 확인합니다.
4. 결론에서 제안한 추천 방식의 활용 방향과 실제 효과 평가가 필요한 부분을 구분합니다.

<a id="-연결된-내용"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 연결된 내용

| 구성 | 읽을 내용 |
| :---: | :--- |
| **사례 구성** | 나이·성별 등 사용자 특성과 게임 유형·반응·성과를 한 사례로 연결합니다. |
| **사례 검색** | 새로운 사용자의 특성에 맞는 과거 사례를 찾아 추천 근거로 사용합니다. |
| **게임 후보 구성** | 게임 메타데이터와 이전 반응을 바탕으로 개인에게 맞는 콘텐츠를 선택하는 흐름을 설명합니다. |
| **추천 후 평가** | 게임 이용 이후 반응과 인지 성과를 관찰하고 다음 추천에 반영하는 설계를 제시합니다. |

<a id="-해석-범위"></a>

<img src="../../assets/ky/section.svg" width="46" height="5" alt=""/>

## 해석 범위

**이 자료의 결과는 추천 시스템의 설계와 처리 흐름입니다.**

정량 성능 결과표나 참여자 수·대조군 비교·통계 검정으로 입증한 임상 효과는 원고에 제시되지 않습니다.

<details>
<summary><strong>파일·크기·SHA-256과 자료 연결</strong></summary>

| 원문 파일 | 바이트 | SHA-256 |
| :---: | ---: | :--- |
| <a id="layout18-table-2-row-1"></a> [게재 논문 읽기](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12025366) | 719215 | `5642ce41fdf8048a498f49374c2e694d7d473c76378bdc19ef5e39590dceb85c` |


</details>

[전체 설명으로 이동](../versions/final-paper.md)
