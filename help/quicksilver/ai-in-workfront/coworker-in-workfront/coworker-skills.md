---
title: CX Enterprise Coworker의 Workfront 기술 및 기능
content-type: reference
description: Adobe Workfront에서 Coworker가 사용할 수 있는 기술과 기능에 대해 알아봅니다.
author: Becky
feature: Get Started with Workfront
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
source-git-commit: 67d5ab98bdddbf4ed82724c2c0138d70ee3d2793
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 3%
---
# CX Enterprise Coworker의 Workfront 기술 및 기능

>[!IMPORTANT]
>
>AI 어시스턴트는 2027년 4월 15일 이후부터 사용할 수 없습니다.

이 문서에서는 현재 Workfront의 CX Enterprise Coworker에서 사용할 수 있는 기능 및 기술에 대해 설명합니다.

## 기능

다음은 Workfront에서 Coworker가 제공하는 일반적인 기능입니다. 동료가 단계별 플랜을 제안하고 실행하기 전에 승인을 일시 중지하려면 채팅 입력 상자에서 플랜 모드를 켜십시오.

* **작업에 대해 찾고 보고합니다.** 프로젝트, 작업, 문제, 사용자 및 포트폴리오를 일반 언어로 검색하고 나열합니다.
* **작업을 요약합니다.** &quot;이 프로젝트의 마지막 주&quot;를 포함하여 프로젝트, 작업 및 문제를 요약합니다.
* **작업을 만들고 관리합니다.** 템플릿으로 빌드된 프로젝트를 포함하여 프로젝트, 작업 및 할당을 생성, 업데이트 및 삭제합니다.
* **승인을 관리합니다.** 참가자 및 단계를 추가 또는 제거하고, 기한을 설정하고, 미리 알림을 보내고, 승인 템플릿을 만들거나 적용합니다.
<!--
Pushed to the Jan 7 release. Uncomment at release.
* **Make approval decisions.** Approve or reject approvals on your behalf.
* **Manage grouped approvals.** Create and update grouped approvals.
-->
* **Workfront Planning을 사용하여 작업** Planning Designer을 포함하여 레코드, 레코드 유형 및 보기를 쿼리하고 관리합니다.
* **관념화 공간 사용(베타)** 아이디어를 브레인스토밍하고, 캠페인 브리핑을 만들고, 연구를 실행하세요.
* **제품 질문에 답변합니다.** Workfront 설명서에서 지침 및 참조 정보를 검색합니다.
* **Adobe에서 작업** 오른쪽 패널에서 다른 Adobe 제품에 연결하거나 전체 Coworker 인터페이스로 이동합니다.
* **사용 권한을 준수합니다.** 기본적으로 읽기 전용 권한으로 Workfront에서 이미 허용되는 작업으로 작업을 제한합니다.

## 기술

이러한 스킬이 다루는 능력은 대화 인터페이스를 통해 동료에서 이용할 수 있으며, 이러한 스킬을 직접 호출할 필요는 없습니다. 그러나 스킬을 직접 호출하려면 슬래시 `/`을(를) 입력하고 스킬의 이름을 입력하여 [동료] 패널에서 호출할 수 있습니다.

예를 들어 프롬프트는 문서 [Adobe Workfront MCP 서버 사용](/help/quicksilver/ai-in-workfront/workfront-mcp-server/use-workfront-mcp-server.md)에서 프롬프트를 참조하십시오.

* [Workfront 계획 기술](#workfront-planning-skills)
* [Workfront 스킬](#workfront-skills)

### Workfront 계획 기술

* [Workfront Planning 솔루션 설계자](#workfront-planning-solution-architect)
* [Workfront 계획 관리](#manage-workfront-planning)
* [관념화 공간(베타) 기술](#ideation-space-beta-skills)

#### Workfront Planning 솔루션 설계자

이름: `wf-planning-solution-architect`

이 스킬은 다음을 포함하되 이에 제한되지 않는 Workfront Planning과 관련된 질문에 답변할 수 있습니다.

* Workspace 디자인
* 공식 필드 구문
* API 필터링
* 레코드 연결
* 자동화 옵션
* 보고
* 액세스 및 권한
* 통합
* 가격 책정 계층별 제품 제한

#### Workfront 계획 관리

이름: `manage-workfront-planning`

이 스킬은 다음과 같은 Workfront Planning 객체를 쿼리하고 관리합니다.

* 작업 영역
* 섹션
* 레코드 유형
* 필드
* 보기 횟수
* 레코드
* 비즈니스 규칙

#### 관념화 공간(베타) 기술

>[!NOTE]
>
>관념화 공간은 현재 Workfront Planning의 추가 기능으로 Beta에서 사용할 수 있습니다.
>
>Ideation Space에 대한 자세한 내용은 [Adobe Workfront Planning의 Ideation Space 시작](/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md)을 참조하십시오.

관념화 공간은 Adobe Planning에 직접 내장된 Workfront의 AI 기반 전략 관념화 기능입니다. 이는 마케팅 팀에게 캠페인 전략을 위한 구조화된 데이터 기반의 시작 지점을 제공하며, 수동 연구 및 추측 작업을 조직의 실제 성과 기록에서 기반으로 하는 AI 생성 브리핑으로 대체합니다.

동료는 Workfront Planning Idea 공간으로 작업할 수 있는 다양한 기술을 보유하고 있습니다. 이러한 커버 작업은 다음과 같습니다.

<!--list duplicated in: help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-prompts-and-best-practices.md-->

* 캠페인 아이디어 — 첨부된 소스 문서 및 기타 소스를 사용하여 캠페인 및 기타 주제에 대한 캔버스에 아이디어 카드를 브레인스토밍하고 생성합니다. 이것은 관념화의 주요 출발점이다.
* 캠페인 대화 - Ideation Space 앱 내에서 대화형으로 캠페인 아이디어를 진행합니다.
* 캠페인 개요 — 체계적인 캠페인 개요를 작성하고 구체화합니다. 이때 가드레일을 사용하여 완성도를 높이고 진행 중에 확인할 수 있습니다.
* 문서 Q&amp;A — 아이디어 세션에 첨부한 문서에 대해 질문합니다.
* 연구 — 캔버스에 여러분의 생각을 알리기 위해 연구를 끌어옵니다.
* 시작 프롬프트 — 아이디어를 시작하거나 확장하는 제안 프롬프트를 가져옵니다.
* 캔버스 열기 — Ideation Space 캔버스를 시작하거나 이동합니다(앱 외부의 일반 채팅에서 시작할 때 사용).

### Workfront 스킬

* [Workfront 개체 관리](#manage-workfront-objects)
* [Workfront 데이터 쿼리](#query-workfront-data)

#### Workfront 개체 관리

이름: `manage-workfront-objects`

이 스킬은 Workfront 프로젝트, 작업, 문제, 포트폴리오 및 프로그램을 만들고 업데이트합니다. 예로는 다음이 있습니다.

* 프로젝트 만들기
* 작업 추가
* 계획된 일자 설정
* 작업 할당

#### Workfront 데이터 쿼리

이름: `query-workfront-data`

이 스킬은 Workfront 오브젝트를 찾고, 나열하고, 보고합니다. 다음은 이러한 Workfront 개체의 몇 가지 예이지만 목록이 완전하지 않습니다.

* 프로젝트
* 작업
* 문제
* 사용자
* 포트폴리오



