---
title: 레이아웃 템플릿을 사용하여 고정된 페이지 사용자 지정
user-type: administrator
product-area: system-administration;templates;setup
navigation-topic: layout-templates
description: 레이아웃 템플릿에서 사용자가 Adobe Workfront의 맨 위에서 항상 사용할 수 있도록 하려는 페이지를 고정할 수 있습니다. 메인 메뉴 또는 대시보드를 통해 액세스하는 페이지일 수 있습니다.
author: Lisa
feature: System Setup and Administration
role: Admin
exl-id: 55cc75c5-8b8c-48e7-b114-b41fe3d545d8
TQID: 'https://experienceleague.adobe.com/B-e1dKHbwsebC--FculRfneM-uqojz6REb1Fo6O486I'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: d3382524-5489-431b-bde9-271ab257bc37
    internal-label: Workfront Scenario Planner
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: fceb5125-bb41-419a-b0db-31958cb42f6c
    internal-label: Workfront Goals
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4dfc527b7be90a1d9cba77bad4fa0bf79ea6f50a
workflow-type: tm+mt
source-wordcount: '531'
ht-degree: 7%
---
# 레이아웃 템플릿을 사용하여 고정된 페이지 사용자 지정

{{preview-fast-release-general}}

레이아웃 템플릿에서 사용자가 Adobe Workfront의 맨 위에서 항상 사용할 수 있도록 하려는 페이지를 고정할 수 있습니다. 기본 메뉴 ![기본 메뉴 아이콘](assets/main-menu-icon-left-nav.png)을 통해 액세스하는 페이지 또는 대시보드일 수 있습니다.

사용자가 직접 추가한 핀은 레이아웃 템플릿에 추가한 핀 오른쪽에 표시됩니다.

페이지 고정에 대한 자세한 내용은 [페이지를 고정하여 작업 영역을 사용자 지정](../../../workfront-basics/the-new-workfront-experience/pin-pages.md)을 참조하십시오.

레이아웃 템플릿에 대한 자세한 내용은 [레이아웃 템플릿 만들기 및 관리](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md)를 참조하십시오.

그룹의 레이아웃 템플릿에 대한 자세한 내용은 [그룹의 레이아웃 템플릿 만들기 및 수정](../../../administration-and-setup/manage-groups/work-with-group-objects/create-and-modify-a-groups-layout-templates.md)을 참조하십시오.

레이아웃 템플릿을 구성한 후에는 다른 사용자가 변경 내용을 볼 수 있도록 사용자에게 할당해야 합니다. 사용자에게 레이아웃 템플릿을 할당하는 방법에 대한 자세한 내용은 [레이아웃 템플릿에 사용자 할당](../use-layout-templates/assign-users-to-layout-template.md)을 참조하십시오.

## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>Adobe Workfront 패키지</td> 
   <td><p>Any</p></td> 
  </tr> 
  <tr> 
   <td>Adobe Workfront 라이선스</td> 
   <td><p>표준</p>
       <p>플랜</p></td>
  </tr> 
  </tr> 
  <tr> 
   <td>액세스 수준 구성</td> 
   <td> <p>시스템 수준에서 이러한 단계를 수행하려면 시스템 관리자 액세스 수준이 필요합니다.</p>
        <p>그룹에 대해 이러한 작업을 수행하려면 해당 그룹의 관리자여야 합니다.</p> </td> 
  </tr> 
 </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 레이아웃 템플릿을 사용하여 페이지 고정

1. [레이아웃 템플릿 만들기 및 관리](../../../administration-and-setup/customize-workfront/use-layout-templates/create-and-manage-layout-templates.md)에 설명된 대로 레이아웃 템플릿 작업을 시작합니다.
1. **위쪽 탐색 영역**&#x200B;에서 **새 핀 추가**&#x200B;를 클릭합니다.

1. 표시되는 드롭다운 메뉴에서 다음 중 하나를 수행합니다.

   * 다음 영역 중에서 선택합니다.

     * 캘린더
     * 대시보드
     * 문서
     * 목표
     * 홈
     * 내 업데이트
     * 포트폴리오
     * 프로그램
     * 프로젝트
     * 보고서
     * 요청
     * 리소스 조달
     * 시나리오
     * 팀
     * 템플릿
     * 타임시트
     * 사용자
     * 블루프린트
     * 계획 수립
     * <span class="preview">사용자 지정 응용 프로그램</span>

     >[!NOTE]
     >
     > <span class="preview">사용자 지정 응용 프로그램을 별도로 만들어야 기본 메뉴 옵션으로 사용할 수 있습니다. 자세한 내용은 [Adobe App Builder을 사용하여 Workfront용 사용자 지정 응용 프로그램 만들기](/help/quicksilver/app-builder/app-builder.md).</span>를 참조하십시오.

     >[!IMPORTANT]
     >
     >목표, 시나리오 및 계획 영역을 보려면 추가 라이센스가 필요합니다.
     >
     >* Workfront 목표에 대한 자세한 내용은 [Adobe Workfront 목표 개요](../../../workfront-goals/goal-management/wf-goals-overview.md)를 참조하십시오.
     >
     >* Workfront 시나리오 플래너에 대한 자세한 내용은 [시나리오 플래너 개요](../../../scenario-planner/scenario-planner-overview.md)를 참조하십시오.
     >
     >* Workfront Planning에 대한 자세한 내용은 [Adobe Workfront Planning 시작](/help/quicksilver/planning/general/planning-overview.md)을 참조하십시오.

   * **대시보드 추가**&#x200B;를 클릭합니다.
     * **빠른 링크 이름** 필드에 수사적 이름을 입력하십시오.
     * 대시보드 유형을 선택한 다음 대시보드를 선택합니다.
     * **추가를 클릭합니다**.

1. 다른 페이지를 고정하려면 이전 단계를 반복합니다.

1. (선택 사항) 고정된 페이지의 이름을 바꾸고, 순서를 변경하고, 제거하려면 다음을 수행합니다.

   1. 고정 항목 행에서 기타 메뉴 아이콘 ![기타 아이콘](assets/more-icon.png)을 클릭하고 **고정 항목 관리**&#x200B;를 선택합니다.
   1. **고정 항목 관리** 상자에서 다음 중 하나 이상을 실행하십시오.

      * 고정된 페이지의 이름을 바꾸려면 **편집** 아이콘을 클릭하십시오. 새 이름을 입력하고 확인 표시 아이콘을 클릭하여 확인합니다.
      * 고정된 페이지를 표시할 순서대로 끌어서 놓습니다.
      * 목록에서 고정된 페이지를 제거하려면 **삭제** 아이콘을 클릭하십시오.

1. 레이아웃 템플릿을 계속 사용자 지정합니다. 언제든지 **적용**&#x200B;을 클릭하여 진행 상황을 저장할 수 있습니다.

   또는

   사용자 지정을 마쳤으면 **저장 후 닫기**&#x200B;를 클릭합니다.
