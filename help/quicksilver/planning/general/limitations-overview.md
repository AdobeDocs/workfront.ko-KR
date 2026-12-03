---
title: Adobe Workfront Planning 객체 제한 사항 개요
description: Adobe Workfront Planning에는 인스턴스에서 생성할 수 있는 객체 수에 대한 제한이 있습니다. 제품 성능을 개선하고 Workfront Planning에 대한 경험을 개선하기 위해 오브젝트 제한이 적용됩니다.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 2a640cd5-f4a8-4ff3-81b6-32f85f6e4535
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/WmG-52JaTKD-0-bH2qKniwUBrpGyOKz5jJ3s9nwd12A'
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
topic_v2:
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: fa658b5cb085e16da5c92763a0b5d5dcc778ea13
workflow-type: tm+mt
source-wordcount: '653'
ht-degree: 2%
---
<!--keep the 30 connection limit in yellow till Jan 2026-->

# Adobe Workfront Planning 객체 제한 사항 개요

<span class="preview">이 페이지에서 강조 표시된 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다. 미리 보기에 릴리스된 후에는 빠른 릴리스를 활성화한 고객을 위해 프로덕션 환경에서도 매월 동일한 기능을 사용할 수 있습니다.</span>

<span class="preview">빠른 릴리스에 대한 자세한 내용은 [조직의 빠른 릴리스 사용 또는 사용 안 함](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)을 참조하세요. </span>

{{planning-important-intro}}


Adobe Workfront Planning에는 인스턴스에서 생성할 수 있는 객체 수에 대한 제한이 있습니다. 제품 성능을 개선하고 Workfront Planning에 대한 경험을 개선하기 위해 오브젝트 제한이 적용됩니다.

다음 표는 Workfront Planning에서 생성할 수 있는 객체 수에 대한 제한을 보여 줍니다. 제한 사항은 변경될 수 있습니다.

| Adobe Workfront Planning 개체 | 제한 |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
| 하나의 Workfront 인스턴스에 대한 작업 공간 수 | 무제한* |
| 하나의 작업 영역에 대한 섹션 수 | 50 |
| 하나의 작업 영역에 대한 레코드 유형 수 | 100(모든 섹션의 레코드 유형과 작업 공간 템플릿을 사용할 때 생성되는 레코드 유형 포함) |
| 프로덕션의 한 레코드 유형에 대한 레코드 수 | 25,000 |
| 미리 보기의 한 레코드 형식에 대한 <span class="preview">레코드 수</span> | <span class="preview">계획 선택: 25,000 <br> 계획 Prime: 50,000 <br> 계획 Ultimate: 100,000</span> |
| 하나의 작업 영역에 대한 레코드 수 | 계획 선택: 25,000 <br> 계획 Prime: 500,000 <br> 계획 Ultimate: 1,000,000 |
| Workfront Planning 인스턴스 하나에 대한 총 레코드 수 | Planning 선택: 500,000 <br> Planning Prime: 2,000,000 <br> Planning Ultimate: 무제한 |
| 하나의 레코드 유형 또는 분류법에 대한 필드 수 | 500 |
| 한 줄 텍스트 필드의 문자 수 | 1,000자 |
| 단락 필드의 문자 수 | 10,000자 |
| 하나의 레코드 종류에 대한 단락 필드 수 | 20개 단락 필드 |
| 레코드 유형 테이블에서 정보를 가져오는 데 사용할 수 있는 파일 크기 | 1MB |
| API를 통해 레코드 유형 테이블의 정보를 가져오는 데 사용할 수 있는 파일 크기 | 1.5MB |
| API 요청을 수행할 수 있는 속도입니다 | 분당 요청 200개 |
| 한 사용자가 하나의 레코드 유형에 대해 만들 수 있는 보기 수 | 100 |
| 레코드 유형을 만들기 위해 가져올 수 있는 Excel 파일의 CSV 크기 | 5MB |
| CSV 또는 Excel 파일로 가져와 레코드 유형을 만들 수 있는 행 수 | 25,000 |
| CSV 또는 Excel 파일로 가져와 레코드 유형을 만들 수 있는 열 수 | 500 |
| CX Enterprise Coworker을 사용하여 레코드를 만들 때 CSV 또는 Excel 파일로 가져올 수 있는 행 수입니다 | 10,000 이상 |
| 하나의 레코드 유형에 대한 공식 필드 수 | 20 |
| 하나의 레코드 유형에 대한 연결 필드 수 | 30 |
| 공식 필드 표현식의 문자 수 | 50,000 |
| Planning 객체를 공유할 수 있는 엔티티(사용자, 역할, 팀, 회사, 그룹) 수 | 100 |
| 한 번에 대량으로 공유할 수 있는 레코드 수 | 100 |
| 계층 내 레코드 유형의 수 | 4 |
| 작업 영역의 계층 수 | 5 |
| 계층 내에서 하위 레코드 종류의 한 레코드에 연결된 상위 레코드 종류의 레코드 수 | 10 |
| 레코드 사이에 계층 구조가 구성되지 않은 상태에서 다중 선택 연결 유형의 한 레코드에 연결된 레코드 수 | 500 |
| <span class="preview">레코드 종류당 조회 필드 수</span> | 40 |
| <span class="preview">레코드 종류당 긴 텍스트 조회 필드 수</span> | 5 |
| <span class="preview">단일 긴 텍스트 조회 필드 셀의 값(표 보기)에 있는 문자 수</span> | 50,000자 |
| <span class="preview">글로벌 레코드 종류를 </span>(으)로 가져올 수 있는 작업 영역 수 | 100 |
| <span class="preview">글로벌 레코드 형식에 사용할 수 있는 필드 수 </span> | 기본 원본 작업 영역의 <span class="preview">500 <br> 다른 모든 보조 작업 영역의 로컬 필드 100개</span> |



*작업 영역은 관리하기 어려워질 수 있고 워크플로가 너무 많이 조각날 수 있으므로 너무 많이 사용하지 않는 것이 좋습니다.

Workfront Planning 가격 및 패키징에 대한 자세한 내용은 계정 관리자에게 문의하십시오.

<!--
****************KEEP THIS COMMENTED OUT:

**This functionality has been temporarily removed and it will be available at a later date.**********************
-->


<!--
OLD limitations (before GA:)

|       Adobe Workfront Planning  object                                                          |                                                        Limit                                                    |
|-------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------:|
|     Number of Workspaces for one Workfront instance                                      |   1,000                                                                                                         |
|     Number of sections for one workspace                                      |   50                                                                                                         |
|     Number of Record Types for one workspace                                            |   1,000 (this includes record types from all sections and those that are created when using a workspace template)  |
|     Number of records for one record type                                               |   50,000                                                                                                        |
|     Number of fields for one record type or taxonomy                            |   500                                                                                                           |
|     Number of characters for a text field                                                               |   1,000 characters                                                                                              |
|     Size of file that you can paste in a record type table                    |   1MB                                                                                                           |
|     Size of file that you can import through the API for a record type table  |   1.5MB                                                                                                         |
|     The rate at which API requests can be made                                    |   200 requests per minute                                                                                       |
| Number of views one user can create for one record type | 100 |

-->
<!--| Size of CSV of Excel file you can import* | 5MB |-->

<!--
[!IMPORTANT]
>
>*This functionality has been temporarily removed and it will be available at a later date.
-->
