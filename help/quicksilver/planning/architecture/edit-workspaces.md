---
title: 작업 영역 편집
description: 기존 작업 영역의 정보를 편집하고 이름을 변경할 수 있습니다.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 374b6d9c-69a9-4a73-8708-51c14a78c7c9
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/krlFOQ-FeaEJt6oJgGp6FuE-6OaOxeW7sz48WmmuRbE'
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
source-git-commit: 578d30796b90bde9123847cc231e1a7948de4d52
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 0%
---
# 작업 영역 편집


<span class="preview">이 페이지의 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다. 미리보기에 릴리스된 후 빠른 릴리스를 활성화한 고객을 위해 프로덕션 환경에서도 매월 동일한 기능을 사용할 수 있습니다. </span>

<span class="preview">빠른 릴리스에 대한 자세한 내용은 [조직의 빠른 릴리스 사용 또는 사용 안 함](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)을 참조하세요. </span>



{{planning-important-intro}}

Adobe Workfront Planning에서 작업 공간은 팀이 작업을 계획하는 중앙 집중식 위치입니다.

작업 영역은 팀에서 사용하는 레코드 유형의 컬렉션으로, 팀의 작업 라이프사이클을 나타냅니다. Adobe Workfront Planning에서 작업 공간을 완전히 사용자 정의할 수 있습니다.

작업 영역 만들기에 대한 자세한 내용은 [작업 영역 만들기](/help/quicksilver/planning/architecture/create-workspaces.md)를 참조하십시오.

작업 영역에 대해 수행한 모든 변경 사항은 작업 영역에 대해 적어도 보기 권한이 있는 모든 사용자에게 표시됩니다.

다음과 같은 방법으로 작업 영역을 편집할 수 있습니다.

* 수동으로.

  이 문서에서는 작업 영역을 수동으로 편집하는 방법에 대해 설명합니다.

* AI 기반 Planning Designer 사용. 이 기능은 현재 제한된 Beta 프로그램에서만 사용할 수 있습니다.

  자세한 내용은 [Adobe Workfront Planning Designer 시작](/help/quicksilver/planning/general/planning-ai-designer.md)을 참조하십시오.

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
<ul> 
<li><p>Planning 패키지가 있는 모든 Workfront 또는 워크플로우</p></li>
또는
<li><p>독립 실행형 제품으로 구입할 경우 모든 Planning 패키지</p></li></ul>
   </td> 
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
<td> 
   <p> Products</p> </td> 
   <td> 
   <ul><li><p> Adobe Workfront</p></li> 
   <li><p> Adobe Workfront Planning<p></li></ul></td> 
  </tr>   
<tr> 
   <td role="rowheader"><p>Adobe Workfront plan*</p></td> 
   <td> 
<p>Any of the following Workfront plans:</p> 
<ul><li>Select</li> 
<li>Prime</li> 
<li>Ultimate</li></ul> 
<p>Workfront Planning is not available for legacy Workfront plans</p> 
   </td> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront Planning package*</p></td> 
   <td> 
<p>Any </p> 
<p>For more information about what is included in each Workfront Planning plan, contact your Workfront account manager. </p> 
   </td> 
 <tr> 
   <td role="rowheader"><p>Adobe Workfront platform</p></td> 
   <td> 
<p>Your organization's instance of Workfront must be onboarded to the Adobe Unified Experience to be able to access Workfront Planning.</p> 
<p>For more information, see <a href="/help/quicksilver/workfront-basics/navigate-workfront/workfront-navigation/adobe-unified-experience.md">Adobe Unified Experience for Workfront</a>. </p> 
   </td> 
   </tr> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront license*</p></td> 
   <td><p> Standard</p>
   <p>Workfront Planning is not available for legacy Workfront licenses</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Access level configuration</p></td> 
   <td> <p>You must add both a Workflow and a Planning license type to the access level when you have both a Workflow and a Planning package</p>   
</td> 
  </tr> 
<tr> 
   <td role="rowheader"><p>Object permissions</p></td> 
   <td>  <p>Manage permissions to the workspace </p>   </td> 
  </tr> 
</tbody> 
</table>
-->

## 작업 영역 편집

{{step1-to-planning}}

1. (조건부) Workfront 관리자인 경우 다음 중 하나를 클릭합니다.

   * 생성한 작업 영역에 액세스하기 위해 **내가 속한 작업 영역**
   * **모든 작업 영역** 사용자와 공유된 작업 영역 또는 사용자가 만든 작업 영역에 액세스할 수 있습니다.

   >[!NOTE]
   >
   >**샘플 작업 영역** 탭에서 작업 영역을 편집할 수 없습니다. 다중 작업 영역 템플릿 번들을 사용하여 샘플 작업 영역 탭의 작업 영역과 유사한 작업 영역을 만들고 직접 편집하는 것이 좋습니다. 자세한 내용은 [작업 영역 만들기](/help/quicksilver/planning/architecture/create-workspaces.md)를 참조하십시오.
1. (선택 사항) 추가 작업 영역을 표시하려면 **모두 표시**&#x200B;를 클릭합니다. 작업 영역 카드가 두 개 이상 있는 경우에만 **모두 표시** 링크가 표시됩니다.
1. (선택 사항) 화면에 표시되는 작업 영역의 수를 제한하려면 **간단히 표시**&#x200B;를 클릭합니다.
1. <span class="preview">(선택 사항 및 조건부) **내가 있는 작업 영역** 탭에서 작업 영역 카드 위로 마우스를 가져간 후 **자세히** 메뉴를 클릭한 다음 **고정**.</span>

   <span class="preview">작업 영역이 탭 맨 위에 고정됩니다. 다른 모든 작업 영역은 고정된 작업 영역 뒤에 알파벳순으로 표시됩니다.</span>

1. <span class="preview">(선택 사항 및 조건부) 고정된 작업 영역 또는 **자세히** 메뉴에서 **고정** 아이콘 ![](assets/pin-icon.png)을(를) 클릭한 다음 **고정 해제**&#x200B;를 클릭하여 탭 상단의 고정된 작업 영역 영역에서 작업 영역을 제거합니다.</span>

1. 작업 영역을 편집하려면 다음 중 하나를 수행합니다.

   * 작업 영역 카드 위로 마우스를 가져간 다음 카드의 오른쪽 상단에 있는 **추가** 메뉴 ![추가 메뉴](assets/more-menu.png)를 클릭합니다
     또는
   * 작업 영역 페이지의 오른쪽 위 모서리에 있는 **검색** 아이콘 ![검색 아이콘](assets/search-icon.png)을 클릭하여 이름으로 작업 영역을 검색하고 작업 영역 카드를 클릭하여 작업 영역을 연 다음 작업 영역 이름 오른쪽에 있는 **자세히** 메뉴 ![추가 메뉴](assets/more-menu.png)를 클릭합니다.

   >[!TIP]
   >
   >다음 키보드 조합을 사용하여 Workfront Planning 페이지에서 글로벌 검색 상자를 열고 작업 공간을 검색할 수 있습니다.
   >
   >* Windows의 경우 CTRL+K
   >* Mac의 경우 ⌘+K
   >
   >![글로벌 검색 상자](assets/global-search-box.png)

1. **편집**&#x200B;을 클릭합니다.

   **작업 영역 편집** 상자가 표시됩니다.

   ![작업 영역 상자 편집](assets/edit-workspace-box.png)

1. **작업 영역 편집** 상자에서 다음 정보를 업데이트하십시오.

   * 작업 공간의 이름을 추가합니다. <!--did they add a label for this field?-->
   * **설명**: 작업 영역에 대한 정보를 추가합니다.
   * 작업 영역과 연결할 아이콘을 선택합니다.

1. 작업 영역 편집 상자를 닫고 변경 내용을 적용하려면 **저장**&#x200B;을 클릭하십시오.

1. (선택 사항) 새 작업 공간 섹션을 추가하려면 다음 중 하나를 수행합니다.

   * 작업 영역의 맨 아래에 있는 **섹션 추가**&#x200B;를 클릭합니다.
   * 섹션 이름 위에 마우스를 올려 놓고 **자세히** 메뉴 ![추가 메뉴](assets/more-menu.png)를 클릭한 다음 **위에 섹션 추가** 또는 **아래에 섹션 추가**&#x200B;를 클릭합니다.

1. (선택 사항) 섹션의 위치를 변경하려면 다음 중 하나를 수행합니다.

   * 구역 이름을 마우스로 가리키고 **grab** 아이콘 ![Grab 아이콘](assets/grab-icon.png)을 클릭한 다음 올바른 위치에 끌어다 놓습니다.
   * 구역 이름을 마우스로 가리키고 **자세히** 메뉴 ![추가 메뉴](assets/more-menu.png)를 클릭한 다음 **위로 이동** 또는 **아래로 이동**&#x200B;을 클릭합니다. 섹션은 작업 영역 내에서 위나 아래로 이동합니다.

1. (선택 사항) 작업 영역 섹션을 삭제하려면 다음을 수행합니다.

   1. 구역 이름을 마우스로 가리킨 다음 **자세히** 메뉴 ![추가 메뉴](assets/more-menu.png)를 클릭한 다음 **삭제**&#x200B;를 클릭합니다. <!--add screen shot when UI is final?-->
   1. 새 섹션을 선택하여 모든 레코드 종류를 이동한 다음 **삭제**&#x200B;를 클릭합니다. <!--check the button name; logged a bug to change it to "Delete" from "Delete section".-->

      모든 레코드 유형이 선택 섹션으로 이동하고 섹션이 삭제됩니다.

1. (선택 사항) 작업 영역에 레코드 종류를 추가하려면 **레코드 종류 추가**&#x200B;를 클릭합니다.

   자세한 내용은 [레코드 종류 만들기](/help/quicksilver/planning/architecture/create-record-types.md)를 참조하세요.

1. (선택 사항) 레코드 종류 카드 위에 마우스를 올려 놓고 오른쪽 상단의 **자세히** 메뉴 ![추가 메뉴](assets/more-menu.png)를 클릭한 다음 **편집**&#x200B;을 클릭하여 레코드 종류의 모양을 수정합니다.

   자세한 내용은 [레코드 종류 편집](/help/quicksilver/planning/architecture/edit-record-types.md)을 참조하세요.

1. (선택 사항) 레코드 종류 카드 위에 마우스를 놓고 오른쪽 상단의 **자세히** 메뉴 ![추가 메뉴](assets/more-menu.png)를 클릭한 다음 **삭제**&#x200B;를 클릭하여 레코드 종류를 삭제합니다.

   자세한 내용은 [레코드 종류 삭제](/help/quicksilver/planning/architecture/delete-record-types.md)를 참조하세요.

1. (선택 사항) 레코드 유형 카드를 마우스 오른쪽 단추로 클릭하여 새 위치로 끌어서 놓습니다. 한 작업 영역 섹션에서 다른 작업 영역으로 레코드 유형을 끌어다 놓을 수 있습니다.

   ![작업 영역에서 레코드 형식을 끌어서 놓기](assets/drag-and-drop-record-types-in-a-workspace.png)

1. (선택 사항) 작업 영역의 오른쪽 상단에 있는 **공유**&#x200B;를 클릭하여 다른 사용자와 작업 영역을 공유합니다.

   자세한 내용은 [작업 영역 공유](/help/quicksilver/planning/access/share-workspaces.md)를 참조하십시오.
