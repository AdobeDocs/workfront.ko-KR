---
title: 다른 Workspace에서 기존 레코드 유형 추가
description: 레코드 유형은 Adobe Workfront Planning의 객체 유형입니다. Workfront Planning에서 다른 작업 영역에서 생성된 기존 레코드 유형을 추가할 수 있습니다.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: b977d5dd-8975-42c4-9968-a7ac357972e6
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/grtTc9KyoVJXzU27qkmFyJhY0mYtdSjz-Q1Pb-YqxLI'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 7f8e35111021c1bddf42537607f83b39f6f2c28c
workflow-type: tm+mt
source-wordcount: '891'
ht-degree: 1%
---
# 다른 작업 영역에서 기존 레코드 유형 추가

{{planning-important-intro}}


<span class="preview">이 페이지에서 강조 표시된 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다. 미리보기에 릴리스된 후 빠른 릴리스를 활성화한 고객을 위해 프로덕션 환경에서도 매월 동일한 기능을 사용할 수 있습니다. </span>

<span class="preview">빠른 릴리스에 대한 자세한 내용은 [조직의 빠른 릴리스 사용 또는 사용 안 함](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)을 참조하세요. </span>


작업 영역 관리자는 다른 작업 영역에 있는 레코드 유형을 Adobe Workfront Planning에서 관리하는 작업 영역에 추가할 수 있습니다.

작업 영역 관리자는 먼저 레코드 유형을 글로벌 레코드 유형으로 지정해야 기존 레코드 유형으로 관리하는 작업 영역에 레코드 유형을 추가할 수 있습니다. Workspace 관리자는 레코드 유형의 작업 영역 간 설정을 정의하여 레코드 유형을 만들거나 편집할 때 글로벌로 지정할 수 있습니다.

자세한 내용은 [레코드 형식에 대한 작업 영역 간 기능 구성](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md)을 참조하십시오.

이 문서에서는 기존 레코드 유형에서 레코드 유형을 추가하는 방법에 대해 설명합니다.

전역 레코드 형식에서 작업 영역에 레코드를 추가하기 전에 문서 [작업 영역 간 레코드 형식 개요](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md)를 참조하십시오.


## 액세스 요구 사항

+++ 을 확장하여 이 문서의 기능에 대한 액세스 요구 사항을 봅니다.

<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col>  
<tbody> 
    <tr> 
<tr> 
</tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront 패키지</p></td> 
   <td> 
<p>Planning 패키지가 있는 모든 Workfront 또는 워크플로우</p> 
또는
<p>모든 Workfront Planning을 독립 실행형 제품 패키지로</p> 
 </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront 라이선스</p></td> 
   <td><p>워크플로우 표준</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Planning 라이선스</p></td> 
   <td><p>계획 수립 표준</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>액세스 수준 구성</p></td> 
   <td> <p>워크플로우와 Planning 패키지가 모두 있는 경우 액세스 레벨에 워크플로우와 Planning 라이선스 유형을 모두 추가해야 합니다.</p>   
</td> 
  </tr>

<tr> 
   <td role="rowheader"><p>개체 권한</p></td> 
   <td>   <p>작업 공간에 대한 권한 관리</p>  
   <p>시스템 관리자는 만들지 않은 작업 영역을 포함하여 모든 작업 영역에 대한 권한을 가집니다</p>  </td> 
  </tr>  
</tbody> 
</table>

Workfront 액세스 요구 사항에 대한 자세한 내용은 Workfront 설명서의 [액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++   

<!--

Old:
<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 

  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront package</p></td> 
   <td> 
<ul><li><p>Any Workfront package</p></li>
<p>And</p>
<li><p>Any Planning package to create connectable record types</p></li>
<li><p>A Planning Plus package to create global record types</p></li>
</ul>
Or:
<ul><li><p>A Prime or Ultimate Workflow package</p> </li>
And
<li><p>A Planning Prime or Ultimate package</p></li></ul>
<p>For more information about what is included in each Workfront Planning package, contact your Workfront account manager. </p> 
   </td> 

  <tr> 
   <td role="rowheader"><p>Adobe Workfront license</p></td> 
   <td><p>Standard</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>   <p>Manage permissions to a workspace and to the record type</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  </td> 
  </tr>  
</tbody> 
</table>

-->

## 다른 작업 영역에서 기존 레코드 유형을 추가하여 레코드 유형 만들기

>[!NOTE]
>
>하나 이상의 다른 기본 작업 영역에 전역으로 지정된 레코드 유형이 하나 이상 있는지 확인합니다.
>
>자세한 내용은 [레코드 형식에 대한 작업 영역 간 기능 구성](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md)을 참조하십시오.

1. 레코드 유형을 만들려는 작업 영역(보조 작업 영역)으로 이동합니다.
1. 문서 [레코드 종류 만들기](/help/quicksilver/planning/architecture/create-record-types.md)에 설명된 대로 레코드 종류 만들기를 시작한 다음 **기존 항목 추가**&#x200B;를 클릭합니다. <!--check this - the option might have been renamed in the UI-->

   ![다른 작업 영역에서 추가할 수 있는 옵션과 함께 레코드 종류를 추가하는 모달](assets/add-record-type-from-existing-workspace-option-when-creating-records.png)

   >[!TIP]
   >
   >시스템의 다른 작업 영역에 추가하도록 구성된 레코드 형식이 없으면 **기존 항목 추가** 옵션이 표시되지 않습니다.

1. **계속**&#x200B;을 클릭합니다.
1. (조건부) **레코드 종류 선택** 상자에서 기존 작업 영역에서 추가할 레코드 종류의 카드를 클릭한 다음 **추가**&#x200B;를 클릭합니다.

   여러 레코드 유형을 클릭하여 선택한 다음 **추가**&#x200B;를 클릭합니다. 사용할 수 있는 모든 작업 영역의 모든 글로벌 레코드 유형이 목록에 표시됩니다.

   선택한 보조 작업 영역에 레코드 유형이 추가되고 보조 작업 영역의 **글로벌 레코드 유형** 아이콘 ![글로벌 레코드 아이콘](assets/global-icon-secondary-workspace.png)이 레코드 유형의 카드에 표시됩니다.

   >[!TIP]
   >
   >글로벌 레코드 유형 아이콘은 보조 작업 공간의 레코드 유형에 표시될 때 레코드 유형이 기존 레코드 유형에서 추가되었음을 나타내는 화살표를 포함합니다.


   다음과 같은 상황이 발생합니다.

   * 기존 글로벌 레코드 유형에서도 다음 정보가 추가됩니다.

     * 모든 원본 필드
     * 모든 레코드 연결
   * 보조 작업공간에서는 레코드 유형의 원본 작업공간에서 추가된 레코드를 볼 수 없습니다.
   * 해당 작업 영역에 대해 적어도 보기 권한이 있는 경우 해당 작업 영역에서 레코드 유형의 원래 작업 영역에서 추가된 레코드를 원래 작업 영역에서만 볼 수 있습니다.
   * 읽기 전용 **Workspace** 필드가 테이블 보기의 두 작업 영역에서 글로벌 레코드 형식에 추가됩니다. 필드에는 각 레코드가 생성된 작업 공간이 표시됩니다.

     >[!NOTE]
     >
     >프로덕션 환경에서는 가져온 레코드 유형의 모양, 추가 설정 또는 원본 필드를 편집할 수 없습니다. 원본 작업공간에서만 레코드 종류 및 원본 필드와 설정을 편집할 수 있습니다.
     >
     ><span class="preview">미리 보기 환경에서는 새 레코드 종류의 모양, 추가 설정 또는 원본 필드를 편집할 수 없지만 더 많은 필드를 추가할 수 있습니다. 새 필드는 보조 작업 영역에 대해 로컬입니다. </span>
     >      

1. (선택 사항) 보조 작업 영역의 글로벌 레코드 유형 아이콘 ![글로벌 레코드 아이콘](assets/global-icon-secondary-workspace.png) 위로 마우스를 가져가면 레코드 유형이 추가된 원래 작업 영역의 이름을 볼 수 있습니다.
1. (선택 사항) 을 클릭한 다음, 새로 추가된 레코드 유형을 작업 공간 내의 임의의 섹션으로 끌어다 놓습니다.
1. (선택 사항) 새 레코드 종류의 카드에서 또는 해당 페이지의 레코드 종류 이름 오른쪽에 있는 **자세히** 메뉴를 클릭한 후 다음 중 하나를 클릭합니다.

   * **공유**&#x200B;하여 보조 작업 영역에서 레코드 형식을 공유합니다.
   * 보조 작업 영역에서 레코드 종류를 삭제하려면 **삭제**&#x200B;하십시오. 보조 작업 영역에서 레코드 유형을 삭제하면 보조 작업 영역에서 추가된 레코드도 삭제됩니다.

     보조 작업 영역에서 추가된 보기는 삭제되지 않습니다. <!--checking with Lilit - not sure if this is by design??-->

   자세한 내용은 문서 [레코드 종류 삭제](/help/quicksilver/planning/architecture/delete-record-types.md)의 &quot;전역 레코드 종류 삭제&quot; 섹션을 참조하십시오.

1. <span class="preview">테이블 보기에서 오른쪽 상단의 **+** 아이콘을 클릭하여 새 필드를 추가합니다. </span>

   <span class="preview">보조 작업 영역에 최대 100개의 필드를 추가할 수 있습니다. 로컬 필드는 자체 작업 영역에서만 볼 수 있습니다. </span>

   <span class="preview">자세한 내용은 [필드 만들기](/help/quicksilver/planning/fields/create-fields.md).</span>를 참조하세요.

<!--
1. <span class="preview">(Optional) Click the **More** menu ![More menu](assets/more-menu.png) in the imported record type's card, or to the right of the record type's name on its page, then click **Share** to share it with other users in the same workspace, or adjust their permissions to the record type.</span>
-->








