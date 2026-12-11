---
title: 계층 구조 및 이동 경로 개요
description: 작업 영역 관리자는 연결된 레코드 유형과 Adobe Workfront Planning의 다른 객체 유형 간에 유연하지만 구조화된 계층을 정의할 수 있습니다. 계층은 레코드 유형 간 또는 레코드 유형과 Workfront 프로젝트 간의 연결입니다.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: de066d44-d214-47cc-8483-37c2623585ea
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/5fAVg3RVgnHdJraHxLwM-u4rrUwzou9wDzR6KUKW1xY'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '1130'
ht-degree: 0%
---
# 계층 구조 및 이동 경로 개요

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

작업 영역 관리자는 연결된 레코드 유형과 Adobe Workfront Planning의 다른 객체 유형 간에 유연하지만 구조화된 계층을 정의할 수 있습니다.

계층은 레코드 유형 간 또는 레코드 유형과 Workfront 프로젝트 간의 연결입니다.

계층 만들기에 대한 자세한 내용은 [작업 영역 계층 만들기](/help/quicksilver/planning/architecture/create-workspace-hierarchies.md)를 참조하십시오.

작업 공간에서 계층을 사용하면 다음과 같은 이점이 있습니다.

* 팀이 실제로 계획, 운영 및 제공하는 방법을 반영하는 방식으로 작업을 구성합니다.
* 사용자가 현재 위치, 레코드 종류가 연결되는 방식 및 전략의 실행 흐름을 시스템에서 위치를 나타내는 탐색 표시 집합을 참조하여 이해할 수 있도록 합니다.
* 더 나은 탐색을 제공하고 모든 워크플로우에서 명확성과 연속성을 만듭니다.
* 조직의 작동 방식에 맞는 흐름을 정의하여 모든 작업 단계에서 유연성과 일관성을 모두 지원합니다.

## 계층 작업 시 고려 사항

* 하나의 작업 영역에 대해 최대 5개의 계층을 생성할 수 있습니다.
* 하나의 계층에서 최대 4개의 레코드 및 개체 유형을 연결할 수 있습니다.
* 레코드 유형 간의 연결은 해당 유형의 레코드 간의 연결로 더 많이 전달됩니다. 이동 경로 <!--<span class="preview">or the hierarchy map tab</span>-->에서 레코드 연결을 볼 수 있습니다.
* 작업 영역 계층 구조에서 다음 객체 유형만 연결할 수 있습니다.
  * 계층을 작성하는 작업 영역에 속하는 레코드 유형입니다.
  * Workfront 프로젝트. Workfront 프로젝트는 다른 레코드 유형의 상위 항목으로 추가할 수 없습니다. 항상 계층의 마지막 객체 유형입니다.
* 계층에 다음 객체 유형을 추가할 수 없습니다.
  * 연결 가능한 레코드 유형 또는 글로벌 레코드 유형으로 설정된 경우에도 다른 작업 영역의 레코드 유형입니다. 계층을 빌드하고 있는 작업 영역에 글로벌 레코드 유형이 추가된 경우에만 계층에 글로벌 레코드 유형을 추가할 수 있습니다.
  * 기타 모든 Workfront 개체.
  * Adobe Experience Manager Assets 또는 컨텐츠 조각.
* 계층은 Planning 레코드 유형과 Workfront 프로젝트를 동시에 포함할 수 있습니다.

  예를 들어 계획 전술 및 Workfront 프로젝트를 동일한 작업 공간 계층의 하위 항목으로 사용하는 캠페인 레코드 유형이 있을 수 있습니다.

* 선택한 레코드 유형 간의 연결이 이미 있으면 시스템이 기존 연결을 재사용합니다.
* 연결이 없으면 Workfront에서 계층 설정의 일부로 연결을 만듭니다.
* 계층에 포함할 레코드 및 개체 형식에 대해 연결된 필드에 대해 **연결된 레코드 형식에 해당 필드 만들기** 설정이 켜져 있어야 합니다.
* 레코드 유형이 계층의 일부인 경우 삭제할 수 없습니다.
* 필드에서 참조된 레코드 유형이 계층의 일부인 경우 연결 필드를 삭제할 수 없습니다. 레코드 유형을 삭제하려면 먼저 계층에서 레코드 유형을 제거하거나 계층을 삭제해야 합니다.
* 연결된 레코드 유형에서 조회 필드를 삭제할 수 있습니다. 필드의 정보는 복구할 수 없습니다.
* 다음은 계층 설정에 대한 규칙입니다.
  * 레코드 유형은 지정된 작업 영역에서 하나의 상위 레코드 유형만 가질 수 있습니다.

    예를 들어, [전략] 레코드 유형은 동일한 작업 영역에서 상위 레코드 유형으로 캠페인과 목표 레코드 유형을 모두 가질 수 없습니다.
  * 레코드 유형은 여러 계층의 상위 유형이 될 수 있습니다.

    예를 들어 한 작업 공간에 세 개의 서로 다른 계층이 있을 수 있으며, 각 계층에 상위 레코드 유형으로 캠페인이 있을 수 있습니다.
  * 하나의 레코드를 여러 레코드 유형에 연결하거나 여러 레코드 유형을 여러 레코드 유형에 연결하면 같은 유형의 여러 상위 레코드에 연결할 수 있습니다.

    예를 들어 전술 A는 캠페인 X와 캠페인 Y 모두에 속할 수 있습니다.
  * 레코드 유형은 한 번에 하나의 하위 레코드 유형에만 연결할 수 있습니다. 하위 레코드 유형은 다른 레코드 유형의 상위가 될 수도 있습니다.

    예를 들어 캠페인 레코드 유형은 동일한 계층(전술)의 다른 레코드 유형에 대해서만 상위가 될 수 있으며, 전술은 프로젝트에 대해 상위가 될 수 있는 프로그램의 상위가 될 수 있습니다.
  * 레코드 유형은 동일한 작업 영역에서 한 계층의 상위 항목일 수 없고 다른 계층의 하위 항목일 수 없습니다.
  * 글로벌 레코드 유형은 해당 작업 영역에 추가된 후 여러 계층 내의 여러 작업 영역에 나타날 수 있습니다.

    예를 들어 Campaign이 글로벌 레코드 유형이고 Workspace 1에 있는 계층의 일부인 경우 Workspace 2에 기존 레코드 유형으로 추가할 수 있으며 2에서 계층의 일부일 수 있습니다. 하지만 Workspace 1에서 글로벌 레코드 유형으로 지정되어야 Workspace 2의 계층 구조에 포함될 수 있지만 Workspace 2에 추가되지는 않습니다.
  * 연결된 레코드 유형이 계층의 일부인 경우 하위 레코드 유형에서 하나의 레코드를 상위 레코드 유형에서 최대 10개의 레코드까지 연결할 수 있습니다.

    예를 들어 상위 캠페인과 하위 레코드 담당자간에 계층 구조를 만드는 경우 동일한 담당자를 최대 10개의 캠페인에 연결할 수 있습니다.
  * 조직에서 Adobe GenStudio for Performance Marketing 패키지를 구입한 경우 다음 시나리오가 존재합니다.

    * Planning 레코드 유형에서 GenStudio 레코드 유형에 연결할 수 없습니다.
    * GenStudio 작업 영역에서 GenStudio 레코드 유형을 연결할 수 있습니다.
    * GenStudio 브랜드를 GenStudio 레코드 유형 및 Planning 레코드 유형에 연결할 수 있습니다.
    * 계층에 GenStudio 브랜드를 포함할 수 없습니다.

## 이동 경로를 볼 때 고려 사항

레코드 유형 간에 계층을 만들면 해당 레코드 유형에 속하는 레코드에 대한 이동 경로를 생성합니다.

예를 들어 계층을 만들고 전술, 활동 순으로 캠페인을 연결하는 경우 계층에 연결된 유형의 레코드로 이동하면 레코드가 배치된 위치를 계층 구조에서 볼 수 있습니다. 레코드가 여러 작업 공간에 표시되는 경우 이동 경로의 작업 공간 이름부터 시작하여 각 작업 공간의 경로를 볼 수 있습니다.

![이동 경로](assets/breadcrumbs-on-activities-planning-only.png)

<!--
<div class="preview">

In addition, you can view connections between records in the hierarchy map on the Connections tab of a record. For information, see [Manage the record page](/help/quicksilver/planning/records/manage-the-record-page.md). 

</div>

-->

다음 사항을 고려하십시오.

* 이동 경로는 레코드의 미리 보기 영역과 레코드의 세부 사항 페이지에 표시됩니다.
* 레코드 유형이 여러 계층의 일부인 경우 레코드 페이지의 레코드 이동 경로에서 계층 간을 전환할 수 있습니다.
* 계층의 레코드 유형에 여러 레코드가 있는 경우 이동 경로에서 레코드를 선택할 수 있습니다.
* 이동 경로는 회사에서 Workfront 및 Planning 패키지를 모두 구입한 경우 Workfront 및 Planning에서 작동합니다.

  예를 들어 Planning 캠페인 및 전술, Workfront 포트폴리오 및 프로그램에도 연결된 프로젝트를 볼 때 탐색 표시에서 Planning 및 Workfront 객체 유형 간을 전환할 수 있습니다.

  자세한 내용은 [작업 영역 계층 만들기](/help/quicksilver/planning/architecture/create-workspace-hierarchies.md)를 참조하십시오.
* 레코드를 편집하면 레코드가 속한 모든 작업 공간 및 모든 계층에서 변경 사항이 표시됩니다.
