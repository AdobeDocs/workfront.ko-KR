---
title: Workspace 계층 만들기
description: 작업 영역 관리자는 Adobe Workfront Planning의 레코드 유형 간에 여러 작업 영역 계층을 생성할 수 있습니다. 작업 영역에서 레코드 유형을 연결하고 계층을 만들면 레코드 유형이 서로 연결되며, 한 레코드 유형이 상위로 지정되고 최대 3개의 다른 레코드 유형이 하위로 구성됩니다.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 2f83c427-4439-499d-a0b2-fc8630552cae
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/SrMrI5ZjxxF1E40TcOgwNjTwWUMpQ3EeXREFjDmr45E'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '973'
ht-degree: 1%
---
# 작업 영역 계층 만들기

<!--
<span class="preview">The information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>    

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

작업 영역 관리자는 Adobe Workfront Planning의 레코드 유형 간에 여러 작업 영역 계층을 생성할 수 있습니다.

레코드 유형이 작업 영역 내에서 연결되면 이러한 연결을 구성하는 계층 구조를 만들 수 있습니다.

계층은 레코드 및 객체 유형을 상위-하위 관계로 구성하며 각각 최대 4개의 객체 유형을 포함할 수 있습니다. 하나의 작업 영역에서 최대 5개의 계층을 생성할 수 있습니다.

두 레코드 유형 간의 연결이 아직 없는 경우 계층 구조를 설정할 때 만들 수 있습니다. 계층이 정의되면 작업 공간 내에서 관련 레코드 유형 간에 구조화된 경로를 설정합니다.

계층은 헤더에 표시되는 각 레코드에 대해 이동 경로 <!--<span class="preview"> and hierarchy maps </span>-->을(를) 생성합니다. 이렇게 하면 사용자는 워크플로의 모든 단계에서 계층 구조에서 자신의 위치를 알 수 있습니다.

계층 및 이동 경로에 대한 일반적인 정보는 [계층 및 이동 경로 개요](/help/quicksilver/planning/architecture/hierarchy-and-breadcrumb-overview.md)를 참조하십시오.

<!--
<div class="preview">

For information about record hierarchies, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md). 

</div>
-->

## 액세스 요구 사항

+++ 을 확장하여 액세스 요구 사항을 보고 이 문서의 단계를 수행하십시오.  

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
<ul> 
<li><p>Planning 패키지가 있는 모든 Workfront 또는 워크플로우</p></li>
또는
<li><p>독립 실행형 제품으로 구입할 경우 모든 Planning 패키지</p></li></ul>
   </td> </tr>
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

## 작업 공간 계층 만들기

{#step1-to-planning}

1. 작업 영역 카드를 클릭합니다.
1. 작업 영역 이름 오른쪽에 있는 **기타** 메뉴 ![기타 메뉴](assets/more-menu.png)를 클릭한 다음 **설정**&#x200B;을 클릭합니다.
기본적으로 **계층** 섹션이 열립니다.
1. **계층** 페이지의 오른쪽 상단 모서리에서 **새 계층**&#x200B;을 클릭합니다.
1. **개체 추가**&#x200B;를 클릭하고 드롭다운 메뉴에서 개체 유형을 선택합니다. 이 유형이 계층의 첫 번째 객체 유형이 됩니다. <!--logged bug to correct to "Add object type"-->

   첫 번째 객체 유형은 Planning 레코드 유형만 될 수 있습니다.

   Workfront 프로젝트는 계층 구조에서 다른 오브젝트 유형의 상위로 선택할 수 없습니다.

1. **개체 추가**&#x200B;를 클릭하여 계층 구조의 첫 번째 자식 항목인 두 번째 개체 형식을 추가한 다음 드롭다운 메뉴에서 다른 개체 형식을 선택합니다.
각 추가 객체 유형은 이전 객체 유형의 하위가 됩니다.

   ![필드를 선택하지 않은 새 계층 상자](assets/new-hierarchy-modal-without-connecte-fielf-selected.png)

1. **연결된 필드 선택**&#x200B;을 클릭하여 두 개체를 연결하는 필드를 나타냅니다.
1. (조건부) 연결 필드가 여러 개일 경우 목록에서 하나를 선택합니다.

   또는

   새 연결 필드를 추가하려면 **새 연결 추가**&#x200B;를 클릭하십시오.

   이렇게 하면 상위로 사용 중인 레코드 유형에서 연결 필드가 만들어지고 하위로 사용 중인 레코드 유형에서 해당 연결 필드가 만들어집니다.

   Workfront 프로젝트에 대한 연결을 만드는 경우 프로젝트에 필드가 만들어지지 않습니다.

1. (조건부) 연결된 필드가 없으면 **연결 만들기**&#x200B;를 클릭하고 새 연결을 추가한 다음 **저장**&#x200B;을 클릭합니다.

1. (조건부) 새 연결을 추가하는 경우 다음을 수행합니다.

   1. **이름** 상자에 연결된 필드의 이름을 추가하십시오.
   1. 다음 연결 유형 중에서 선택합니다.

      * **다대다**
      * **일대다**
      * **다대일**
      * **일대일**

   1. 다음 유형의 레코드 모양새 중 하나를 선택합니다.

      * **이름 및 이미지**
      * **이름**
      * **이미지**

      자세한 내용은 [레코드 종류 연결](/help/quicksilver/planning/architecture/connect-record-types.md)을 참조하세요.

   1. **저장**&#x200B;을 클릭합니다.

1. (조건부) 연결된 필드를 만들 때 **연결된 레코드 형식에 해당 필드 만들기**&#x200B;를 선택하지 않은 경우 오류가 발생하여 먼저 <!--check back on these steps; this is supposed to be seamless, but now you have to abandon creating a hierarchy to do this-->을(를) 수행해야 합니다.

   1. **새 계층 구조** 상자에서 **취소**&#x200B;를 클릭합니다.
   1. 작업 영역 이름의 왼쪽에 있는 뒤로 화살표를 클릭한 다음, 상위로 선택할 레코드 종류의 카드를 클릭합니다.
   1. 위 단계에서 선택한 레코드 종류의 테이블 보기를 연 다음 하위 항목으로 사용할 개체 형식이 있는 연결 필드로 이동하여 열 머리글 위로 마우스를 가져간 다음 **편집** 필드를 클릭합니다.
   1. **연결된 레코드 종류의 해당 필드 만들기** 설정을 켜고 **저장**&#x200B;을 클릭하세요.
   1. 작업 영역의 **설정** 영역으로 돌아가서 **새 계층**&#x200B;을 다시 클릭한 다음 단계에 따라 계층을 만듭니다.

1. (선택 사항) 위의 단계에 따라 계층에 최대 4개의 객체 유형을 계속 추가합니다. 먼저 모든 개체 유형을 추가한 다음 이들 사이에 연결 필드를 추가할 수 있습니다.
1. (선택 사항) 연결을 제거하려면 **제거** 아이콘 ![제거 아이콘](assets/minus-icon.png)을 클릭합니다.
1. 계층을 저장하려면 **저장**&#x200B;을 클릭하세요.

   >[!TIP]
   >
   >연결된 필드가 모두 없으면 **저장** 단추가 흐리게 표시됩니다.

   다음과 같은 상황이 발생합니다.

   * 작업 영역의 **계층** 섹션에 계층 구조가 추가되었습니다.
   * 연결 필드를 채우는 레코드는 레코드의 페이지로 이동할 때 이동 경로에 있는 모든 연결을 표시합니다.

   <!--
   <div class="preview">

   * The hierarchy map is created for the record's Connections page. For information, see [Manage the record page layout](/help/quicksilver/planning/records/manage-the-record-page.md).
   
   </div>
   -->

   >[!NOTE]
   >
   >하위 레코드 유형에서 하나의 레코드를 상위 레코드 유형에서 최대 10개의 레코드까지 연결할 수 있습니다.
   >
   >자세한 내용은 [계층 구조 및 이동 경로 개요](/help/quicksilver/planning/architecture/hierarchy-and-breadcrumb-overview.md)를 참조하십시오.

1. (선택 사항) 계층 위로 마우스를 가져간 다음 **자세히** 메뉴를 클릭합니다.

   ![계층 추가 메뉴 확장](assets/hierarchy-more-menu-expanded.png)

1. 다음 중 하나를 클릭합니다.

   * **편집**: 변경할 수 있는 **계층 구조 편집** 상자가 열립니다.
   * **삭제**: 이렇게 하면 계층이 영구적으로 삭제됩니다. 삭제된 계층은 복구할 수 없습니다. 연결 필드는 삭제되지 않습니다.

1. (선택 사항) 계층에서 마지막 레코드 유형의 이름을 클릭한 다음 해당 레코드 유형의 보기에서 레코드의 이름을 클릭합니다. 레코드의 세부 정보 페이지가 열립니다. 레코드 페이지 상단의 레코드 이동 경로에서 만든 계층 구조를 찾습니다.

   자세한 내용은 [레코드 페이지 레이아웃 관리](/help/quicksilver/planning/records/manage-the-record-page.md)를 참조하십시오.





