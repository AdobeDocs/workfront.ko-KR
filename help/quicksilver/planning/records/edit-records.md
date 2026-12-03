---
title: 레코드 편집
description: Adobe Workfront Planning에서 레코드 정보를 편집할 수 있습니다. 레코드 만들기 및 편집을 시작하려면 먼저 레코드 유형을 만들어야 합니다.
feature: Workfront Planning
role: User
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 981b8e44-b548-4f94-bf89-5f5dec3a6166
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/yrm4kF5GdUGyOaR1AraNwLk3HHpEm1lEkT6r9HQsd4Q'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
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
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 7f8e35111021c1bddf42537607f83b39f6f2c28c
workflow-type: tm+mt
source-wordcount: '3191'
ht-degree: 0%
---
# 레코드 편집

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

레코드와 연결된 필드의 값을 편집하여 Adobe Workfront Planning에서 레코드 정보를 편집할 수 있습니다.

레코드 만들기 및 편집을 시작하려면 먼저 레코드 유형을 만들어야 합니다.

자세한 내용은 [레코드 종류 만들기](/help/quicksilver/planning/architecture/create-record-types.md)를 참조하세요.

레코드 만들기에 대한 자세한 내용은 [레코드 만들기](/help/quicksilver/planning/records/create-records.md)를 참조하세요.

&lt;!— 여기에서 세부 정보 보기의 필드가 표 보기의 필드와 동일하다고 언급하십시오. 이 문서는 레코드 관리 보기에서 연결되어 있으며 이 정보를 참조합니다.—>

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
   <td role="rowheader"><p>Adobe Workfront 라이선스 구성</p></td> 
   <td><p><span class="preview">통화 유형 필드를 편집하려면 재무 데이터에 대한 편집 액세스 권한이 있어야 합니다.</span></p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>개체 권한</p></td> 
   <td>   <p>작업 공간, 레코드 유형 및 레코드에 대한 권한 관리에 대해 또는 그 이상의 권한 기여</p>  
   <p>시스템 관리자는 만들지 않은 작업 영역을 포함하여 모든 작업 영역에 대한 권한을 가집니다</p> </td> 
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
   <td> <p>Standard</p> 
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
   <td>  <p>Contribute or higher permissions to a workspace and record type </a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create</p>  </td> 
  </tr>
  -->

## 레코드 편집에 대한 고려 사항

* 작업 영역에 대한 권한이 부여된 경우 직접 만든 레코드나 다른 사용자가 만든 레코드를 편집할 수 있습니다.
* 다음 영역에서 레코드 필드를 편집할 수 있습니다.

  * 레코드 보기의 레코드 미리 보기
  * 레코드의 세부 정보 페이지
  * 테이블 보기에서 인라인입니다.
  * 레코드 크기 조정 또는 드래그 앤 드롭 시 표시되는 달력 및 타임라인 보기입니다. 레코드의 날짜가 업데이트됩니다.

* 사용자가 보기에서 레코드를 편집하면 변경 내용이 모든 보기에서 즉시 표시되고 레코드 페이지가 다른 모든 사용자에게 표시됩니다.

* 다음 유형의 필드는 자동으로 업데이트되며, 해당 값을 수동으로 편집할 수 없습니다.
  * 다른 레코드의 연결된 필드
  * 공식 유형 필드
  * 시스템 필드 (작성자, 생성자, 마지막 수정자, 마지막 수정 날짜, 승인 날짜, 승인자 , 레코드 ID)
* 표시되는 레코드가 다른 레코드에 연결되어 있는 경우 편집 중인 레코드의 새 정보는 해당 레코드가 연결된 모든 작업 영역에서 연결된 레코드에 반영됩니다.
* 레코드를 일괄적으로 편집할 수 없습니다. <!--this will probably change-->
* URL은 http://, https://, ftp:// 또는 <www>. .
* 각 레코드에 표지 이미지를 추가할 수 있습니다. 이 이미지는 각 레코드에 대해 고유하며, 동시에 모든 레코드에 적용되지 않습니다. 자세한 내용은 [레코드에 표지 이미지 추가](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md)를 참조하십시오.
* 레코드의 세부 정보 페이지에서 필드의 순서를 편집할 수 있습니다. 자세한 내용은 [레코드 페이지 레이아웃 관리](/help/quicksilver/planning/records/manage-the-record-page.md)를 참조하십시오.
* 타임라인 및 달력 보기에서 레코드의 크기를 조정하거나 위치를 변경하여 레코드의 시작 및 종료 날짜를 편집할 수 있습니다.

  레코드에 대해 선택한 시작 및 종료 날짜가 읽기 전용인 경우 레코드 크기를 조정하거나 위치를 변경할 수 없습니다. 예를 들어 레코드의 시작 및 종료 날짜에 대해 조회 또는 공식 필드를 사용할 때는 타임라인 및 달력 보기에서 레코드의 크기를 조정하거나 위치를 변경할 수 없습니다. <!--this also repeats below, for the timeline and the calendar views; also update there, if this changes-->

  레코드의 날짜를 편집하려면 이 문서의 다음 섹션 중 하나를 참조하십시오.

  * [레코드 유형의 달력 보기에서 레코드 편집](#edit-a-record-in-the-calendar-view-of-a-record-type)
  * [레코드 유형의 타임라인 보기에서 레코드 편집](#edit-a-record-in-the-timeline-view-of-a-record-type)

<!--
<div class="preview">

* Single-line text and number fields can be set to have unique values. Any duplicate values are highlighted with a warning. For information, see [Create fields](/help/quicksilver/planning/fields/create-fields.md). 

</div>
-->

## 레코드 편집

다음 영역에서 레코드를 편집할 수 있습니다.

* [테이블 보기](#edit-a-record-inline-in-the-table-view-of-a-record-type)
* [타임라인 보기](#edit-a-record-in-the-timeline-view-of-a-record-type)
* [달력 보기](#edit-a-record-in-the-calendar-view-of-a-record-type)
* [보기의 레코드 미리보기](#edit-a-record-from-the-records-preview-in-a-view)
* [레코드의 페이지](#edit-a-record-from-the-records-page)
* [계획 섹션의 Workfront 개체](#edit-a-record-from-a-workfront-object-in-the-planning-section)

### 레코드 유형의 표 보기에서 인라인 레코드 편집

테이블 보기에서 레코드를 편집할 때 레코드를 볼 때 다른 사용자가 편집하고 있는 필드가 표시됩니다.

자세한 내용은 [레코드 보기 관리](/help/quicksilver/planning/views/manage-record-views.md)를 참조하십시오.

그룹화 또는 하위 그룹화의 마지막 레코드 뒤에 새 레코드를 추가하면 Workfront에서 새 레코드에 대한 그룹화에 포함된 필드를 자동으로 업데이트합니다. 필요한 경우 이러한 필드를 수동으로 편집할 수 있으며 그룹화에서 레코드가 제거될 수 있습니다.

자세한 내용은 [레코드 만들기](/help/quicksilver/planning/records/create-records.md)를 참조하세요.

{{step1-to-planning}}

1. 레코드를 편집할 작업 영역을 클릭합니다

   작업공간이 열리고 레코드 유형이 카드로 표시됩니다.
1. 레코드 유형 카드를 클릭합니다.

   레코드 유형 페이지가 열립니다.
1. (조건부) 테이블 보기를 만들려면 표 보기의 탭을 클릭하거나 **+ 보기**&#x200B;를 클릭합니다. 마지막으로 액세스할 때 다른 유형의 보기에서 레코드 유형을 보지 않은 경우 테이블 보기는 기본 보기여야 합니다.

   선택한 레코드 유형과 연관된 레코드가 테이블 뷰에 표시됩니다.

1. (선택 사항) 검색 상자를 클릭하고 키워드를 추가하여 편집할 레코드를 찾습니다.

   <!--
    >[!TIP]
    >
    >You can use the following keyboard combination to open the global search box from any Workfront Planning page and search for records:
    >
    >* CTRL+K for Windows
    >* ⌘+K for Mac
    >
    >![Global search box](assets/global-search-box.png)
    -->

   <!--update the screen shot above-->

1. 레코드 행 내부를 클릭하여 인라인 레코드에 대한 정보 편집을 시작합니다.

   ![서식 있는 표 보기로 레코드 단락 필드 편집](assets/edit-record-paragraph-field-with-formatting-table-view.png)

   >[!TIP]
   >
   >  다음 필드는 읽기 전용이고 Workfront에서 자동으로 업데이트하므로 해당 필드에 대한 정보는 편집할 수 없습니다.
   >  
   >  * 레코드 종류 및 추가된 조회 필드를 연결하여 만든 연결 조회 필드입니다. 자세한 내용은 [레코드 종류 연결](/help/quicksilver/planning/architecture/connect-record-types.md)을 참조하세요.
   >  * 생성자, 생성일, 마지막 수정자, 마지막 수정일, 공식 필드 유형의 필드.

1. (선택 사항 및 조건부) 단락 유형 필드를 편집할 때 다음 **서식 있는 텍스트** 서식 옵션을 사용합니다.

   * 굵게
   * 이탤릭체
   * 밑줄
   * 링크 추가
   * 글머리 기호 목록 추가
   * 번호 매기기 목록 추가

   <!--update screen shot at release of new rich test box and move it below the next step-->

   ![단락 필드의 서식 있는 텍스트 도구 모음](assets/rich-text-toolbar-on-paragraph-field.png)

   <!--
    1. <span class="preview">(Optional) Click the **Expand** icon ![Expand icon](assets/expand-icon.png) in the upper-right corner of the rich-text editing box to enlarge it, add your changes, then click **Save**.</span>
    -->

1. (선택 사항) 연결된 레코드 필드를 두 번 클릭하여 연결된 레코드나 개체를 다른 레코드에 추가합니다. 자세한 내용은 [레코드 연결](/help/quicksilver/planning/records/connect-records.md)을 참조하세요.
1. 키보드에서 **Enter**&#x200B;를 누르거나 행 바깥쪽을 클릭하여 변경 내용을 저장합니다. 변경 사항은 자동으로 저장됩니다. 변경 내용이 저장되었음을 나타내기 위해 테이블 보기의 오른쪽 위 모서리에 **저장됨** 표시기가 잠시 표시됩니다.

1. (선택 사항) 한 필드에서 다른 필드로 정보를 복사하여 붙여넣으려면 다음 중 하나를 수행합니다.

   * 한 필드의 기존 값을 하나 또는 여러 개 복사한 다음 다른 레코드의 같은 유형의 필드에 붙여 넣습니다.
   * 열의 열 헤더를 클릭하여 선택하고 복사한 다음 다른 열의 열 헤더를 클릭하고 복사한 열의 내용을 붙여넣습니다. 열에는 유사한 필드 유형이 포함되어야 합니다.
   * Shift 키를 누른 상태에서 을 클릭하여 테이블의 여러 행을 선택하고 선택한 행의 정보를 복사한 다음 다른 행을 클릭하고 선택한 정보를 새 행 및 그 다음 행에 붙여넣습니다. 미리보기 환경에서는 이 작업을 수행할 수 없습니다.
   * 한 셀에서 정보를 복사한 다음 여러 셀을 선택하고 동일한 정보를 여러 셀에 붙여넣습니다. 여러 셀을 선택하고 인접한 행과 열의 여러 셀에 동일한 정보를 붙여 넣을 수 있습니다.
   * 복사할 정보가 들어 있는 기존 셀의 오른쪽 아래 모서리를 선택한 다음 동일한 정보를 붙여넣을 인접한 셀에 끌어서 놓습니다. 모든 셀에는 동일한 유형의 정보가 포함되어야 합니다.

     ![표 보기에서 복사 붙여넣기를 위한 오른쪽 아래 모서리 드래그 가능](assets/dragable-lower-right-corner-for-copy-paste-in-table-view.png)

   * 외부 소스(예: Excel 파일)에서 하나 이상의 셀을 복사한 다음 다음 필드 유형 중 하나에 붙여넣습니다.

     * 사람 필드. 값이 한 개인 필드만 지원됩니다.
     * 텍스트 필드.
     * 필드를 선택합니다.
     * 숫자, 백분율 및 통화 필드.

   외부 소스에서 정보를 복사하여 Workfront 또는 다른 애플리케이션의 연결 필드를 포함한 다른 필드 유형에 붙여넣을 수 없습니다.

   <!--
    * Workfront Planning connection fields.  
        This is not possible in the Preview environment.
    -->


   >[!NOTE]
   >
   >다음 사항을 고려하십시오.
   >
   >* 정보를 복사하고 붙여넣으려면 다음 키보드 단축키를 사용하십시오.
   >   * 복사: CTRL + C(⌘ + C(Mac))
   >   * 붙여넣기: CTRL + V(Mac의 경우 ⌘ + V)
   >
   >* 레코드 세부 정보 페이지에서 필드 값을 복사하여 붙여넣을 수 없습니다. 이 기능은 레코드 종류의 표 보기에서만 지원됩니다.
   >* 다음 필드 유형에 대한 필드 값을 복사하여 붙여넣을 수 없습니다.
   >
   >    * 레코드 종류를 연결할 때 만들어지는 조회 필드입니다. 연결된 레코드 필드를 복사하여 붙여 넣을 수 있습니다. 자세한 내용은 [레코드 종류 연결](/help/quicksilver/planning/architecture/connect-record-types.md)을 참조하세요.
   >    * 생성자, 생성일, 마지막 수정자, 마지막 수정자 유형의 필드
   >* 연결 필드를 복사하여 붙여넣거나 필드 값을 선택할 때 복사하는 값이 먼저 Workfront Planning에 있어야 합니다.

1. (선택 사항) 다음 키보드 단축키를 사용하여 레코드 정보 편집 또는 복사 및 붙여넣기를 실행 취소하거나 재실행할 수 있습니다.

   * 변경 내용을 실행 취소하려면 CTRL + Z(⌘ + Z, Mac)
   * 변경 내용을 다시 실행하려면 CTRL + Shift + Z(⌘ + Shift + Z)

   >[!TIP]
   >
   >키보드 단축키를 한 번에 여러 번 사용하여 여러 변경 내용을 실행 취소할 수 있습니다.

1. (선택 사항) 레코드 이름 오른쪽에 있는 **자세히** 메뉴 ![추가 메뉴](assets/more-menu.png)를 클릭하고 다음 옵션 중에서 선택합니다.

   * **보기** 또는 **새 탭에서 열기**: 레코드 페이지가 열립니다.
   * **링크 복사**: 레코드의 페이지에 링크를 복사하려면
   * **축소판 편집**: 레코드에 축소판을 추가하려면
     자세한 내용은 [레코드에 썸네일 추가](/help/quicksilver/planning/records/add-thumbnails-to-records.md)를 참조하십시오.
   * **복제**: 레코드의 동일한 복제가 만들어집니다.
   * **위에 레코드 삽입/아래에 레코드 삽입**: 새 레코드를 추가할 수 있도록 새 행을 추가합니다. 미리보기 환경에서는 이 작업을 수행할 수 없습니다.
   * **삭제**: 레코드를 삭제합니다. 삭제된 레코드는 최대 30일 동안 [최근에 삭제됨] 상자에 저장됩니다.


### 레코드 유형의 타임라인 보기에서 레코드 편집

<!--add another step about drag and drop here when that is available-->

1. 타임라인 보기에서 레코드 유형 페이지를 엽니다. 자세한 내용은 [타임라인 보기 관리](/help/quicksilver/planning/views/manage-the-timeline-view.md)를 참조하십시오.

1. 레코드 막대의 끝을 마우스로 가리키고, 클릭하여 여백을 다른 날짜로 끌어서 놓습니다. 이렇게 하면 레코드의 시작 또는 종료 날짜가 자동으로 업데이트됩니다.

   ![크기를 조정할 타임라인 보기의 왼쪽 끝 막대](assets/left-end-bar-handle-to-resize-timeline-view.png)

1. 레코드 막대를 클릭하고 누른 채 다른 위치에 끌어다 놓아 타임라인 및 날짜를 업데이트합니다. 레코드의 시작 및 종료 날짜는 자동으로 업데이트됩니다.

   >[!IMPORTANT]
   >
   >레코드 막대의 끝을 끌어서 놓을 수 없으며 레코드에 대해 선택한 시작 날짜와 종료 날짜가 읽기 전용인 경우 레코드를 다른 날짜로 끌어서 놓을 수 없습니다. 예를 들어 레코드의 시작 및 종료 날짜에 대해 조회 또는 공식 필드를 사용할 때는 타임라인 보기에서 레코드의 크기를 조정하거나 위치를 변경할 수 없습니다. <!--this also repeats in Considerations and in editing in the calendar view; also update there, if this changes-->

1. 레코드의 막대를 클릭하여 세부 정보 영역을 열고 모든 필드를 편집합니다.

   자세한 내용은 이 문서의 [보기에서 레코드 미리 보기에서 레코드 편집](#edit-a-record-from-the-records-preview-in-a-view) 섹션을 참조하십시오.

### 레코드 유형의 달력 보기에서 레코드 편집

1. 달력 보기에서 레코드 유형 페이지를 엽니다. 자세한 내용은 [일정 보기 관리](/help/quicksilver/planning/views/manage-the-calendar-view.md)를 참조하세요.
1. (조건부) 달력 보기에서 레코드 막대의 끝을 마우스로 가리킨 다음 그 여백을 클릭하고 다른 날짜로 끌어서 놓습니다. 이렇게 하면 레코드의 시작 또는 종료 날짜가 자동으로 업데이트됩니다.

   ![크기를 조정할 달력 보기의 왼쪽 끝 막대](assets/left-end-bar-handle-to-resize-calendar-monthly-view.png)

1. 레코드 막대를 클릭하고 누른 채 다른 위치에 끌어다 놓아 타임라인 및 날짜를 업데이트합니다. 레코드의 시작 및 종료 날짜는 자동으로 업데이트됩니다.

   >[!IMPORTANT]
   >
   >레코드 막대의 끝을 끌어서 놓을 수 없으며 레코드에 대해 선택한 시작 날짜와 종료 날짜가 읽기 전용인 경우 레코드를 다른 날짜로 끌어서 놓을 수 없습니다. 예를들어 레코드의 시작 및 종료 날짜에 대해 조회 또는 수식 필드를 사용할 때는 달력 보기에서 레코드의 크기를 조정하거나 위치를 변경할 수 없습니다. <!--this also repeats in Considerations and in editing in the timeline view; also update there, if this changes-->

1. 레코드의 막대를 클릭하여 세부 정보 영역을 열고 모든 필드를 편집합니다.

   자세한 내용은 이 문서의 [보기에서 레코드 미리 보기에서 레코드 편집](#edit-a-record-from-the-records-preview-in-a-view) 섹션을 참조하십시오.

### 보기의 레코드 미리 보기에서 레코드 편집

{{step1-to-planning}}

1. 레코드를 편집할 작업 영역을 클릭합니다

   작업공간이 열리고 레코드 유형이 카드로 표시됩니다.

1. 레코드 유형 카드를 클릭합니다.

   레코드 유형 페이지가 열립니다.

1. 모든 유형의 보기에서 레코드를 클릭합니다

   또는

   테이블 보기에서 첫째 열의 테이블 이름 필드에 있는 **세부 정보 열기** 아이콘 ![세부 정보 열기 아이콘](assets/open-details-icon-in-table-name-field.png)을 클릭합니다. 레코드의 미리보기가 보기에서 열립니다.

   ![세부 정보 상자](assets/details-box.png)

1. (선택 사항) 레코드 제목 오른쪽에 있는 **자세히** 메뉴를 클릭한 다음 **이름 바꾸기**&#x200B;를 클릭합니다. 레코드의 제목으로 표시되는 필드가 업데이트됩니다.

   레코드의 제목은 테이블 보기에서 볼 때 레코드의 기본 필드입니다. 자세한 내용은 [기본 필드 개요](/help/quicksilver/planning/fields/primary-field-overview.md)를 참조하세요.

1. 레코드의 미리 보기에서 필드 정보 편집을 시작합니다.

   >[!TIP]
   >
   >  다음 필드는 읽기 전용이고 Workfront에서 자동으로 업데이트하므로 해당 필드에 대한 정보는 편집할 수 없습니다.
   >  
   >  * 레코드 종류를 연결하여 만든 다른 레코드에서 필드를 조회합니다. 자세한 내용은 [레코드 종류 연결](/help/quicksilver/planning/architecture/connect-record-types.md)을 참조하세요.
   >  * 생성자, 생성일, 마지막 수정자, 마지막 수정일, 공식 필드 유형의 필드.

1. (선택 사항) 레코드 색상을 변경하려면 레코드 이름 왼쪽에 있는 색상 원을 클릭합니다.
레코드는 만들 때 자동으로 색상이 할당됩니다. 새 색상을 선택하려면 **견본** 또는 **사용자 지정**&#x200B;을 클릭하세요.

1. (선택 사항) 레코드에 표지 이미지를 추가하려면 **표지 추가**&#x200B;를 클릭합니다. 자세한 내용은 [레코드에 표지 이미지 추가](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md)를 참조하십시오.

1. (선택 사항) 썸네일 아이콘 위로 마우스를 가져간 다음 **자세히** ![추가 메뉴](assets/more-menu.png) > **썸네일 편집**&#x200B;을 클릭하여 썸네일 이미지를 추가합니다. 자세한 내용은 [레코드에 썸네일 추가](/help/quicksilver/planning/records/add-thumbnails-to-records.md)를 참조하십시오.

   Workfront은 변경 사항을 자동으로 저장합니다.

1. (선택 사항) 레코드의 미리 보기 상자 오른쪽 상단에 있는 **실시간 표시기** ![실시간 표시기 아이콘](assets/real-time-indicator-icon.png)을 클릭한 다음 **공동 작업자 표시** 설정을 사용하여 다른 사용자가 편집하고 있는 필드를 실시간으로 강조 표시합니다.

   레코드에 동시에 액세스하는 모든 사용자의 이름과 아바타가 이 영역에 표시됩니다.

   설정을 사용하지 않으면 아바타와 이름이 실시간 표시기 영역에 나열되고 편집 중인 필드는 강조 표시되지 않습니다.

   ![실시간 표시기가 확장된 레코드 미리 보기 상자](assets/real-time-indicator-expanded-record-preview-box.png)

1. (선택 사항) 레코드의 세부 정보를 내보내려면 **내보내기** 메뉴 ![레코드 세부 정보 페이지의 내보내기 아이콘](assets/export-icon-in-record-details-page.png)을 클릭합니다. 자세한 내용은 [레코드 세부 정보 내보내기](/help/quicksilver/planning/records/export-the-record-page.md)를 참조하십시오.

1. (선택 사항) 레코드 미리 보기의 오른쪽 상단에 있는 **새 탭에서 열기** 아이콘 ![새 탭에서 세부 정보 열기](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it-->을 클릭하여 새 탭에서 레코드 페이지를 엽니다. 이 문서의 [레코드 페이지에서 레코드 편집](#edit-a-record-from-the-records-page) 섹션에 설명된 대로 레코드를 계속 편집합니다.

### 레코드 페이지에서 레코드 편집

{{step1-to-planning}}

1. 레코드를 편집할 작업 영역을 클릭합니다

   작업공간이 열리고 레코드 유형이 카드로 표시됩니다.

1. 레코드 유형 카드를 클릭합니다.

   레코드 유형 페이지가 열립니다.

1. 다음 중 하나를 수행하십시오.

   * 모든 보기에서 이 문서의 [보기에서 레코드의 미리 보기 편집](#edit-a-record-from-the-records-preview-in-a-view) 섹션에 설명된 대로 레코드의 미리 보기에 액세스한 다음 레코드 미리 보기의 오른쪽 상단에 있는 **새 탭에서 열기** 아이콘 ![새 탭에서 세부 정보 열기](assets/open-details-in-a-new-tab-icon.png) <!--check the icon; they are changing it-->을 클릭하여 새 탭에서 레코드의 페이지를 엽니다.

   * **테이블** 보기에서 레코드 이름 위로 마우스를 가져간 다음 **자세히** 메뉴 ![추가 메뉴](assets/more-menu.png)를 클릭한 다음 **보기**&#x200B;를 클릭합니다

     ![레코드 행의 상황에 맞는 메뉴](assets/contextual-menu-for-record-row.png)

     레코드 페이지가 열립니다.

     ![세부 정보 페이지](assets/details-page.png)

1. (선택 사항) 레코드 제목 오른쪽에 있는 **자세히** 메뉴를 클릭한 다음 **이름 바꾸기**&#x200B;를 클릭합니다. 레코드의 제목으로 표시되는 필드가 업데이트됩니다.

   레코드의 제목은 테이블 보기에서 볼 때 레코드의 기본 필드입니다. 자세한 내용은 [테이블 보기 관리](/help/quicksilver/planning/views/manage-the-table-view.md)를 참조하십시오.

1. 레코드 페이지에서 편집 가능한 필드를 클릭하여 편집합니다.

   >[!TIP]
   >
   >  다음 필드는 읽기 전용이고 Workfront에서 자동으로 업데이트하므로 해당 필드에 대한 정보는 편집할 수 없습니다.
   >  
   >  * 레코드 종류를 연결하여 만든 연결된 필드. 자세한 내용은 [레코드 종류 연결](/help/quicksilver/planning/architecture/connect-record-types.md)을 참조하세요.
   >  * 생성자, 생성일, 마지막 수정자, 마지막 수정일, 공식 필드 유형의 필드.

1. (선택 사항) 필드에 대한 설명을 보려면 표시되는 필드 오른쪽에 있는 정보 아이콘을 클릭합니다.
1. (선택 사항) 레코드 색상을 변경하려면 레코드 이름 왼쪽에 있는 색상 원을 클릭합니다.
레코드는 만들 때 자동으로 색상이 할당됩니다. 새 색상을 선택하려면 **견본** 또는 **사용자 지정**&#x200B;을 클릭하세요.

   ![레코드 세부 정보 상자에 대한 색 선택 상자](assets/color-picker-box-for-record-color-in-details-page.png)

1. (선택 사항) 레코드에 표지 이미지를 추가하려면 **표지 추가**&#x200B;를 클릭합니다

   또는

   기존 표지 이미지를 마우스로 가리킨 다음 **자세히** 메뉴 ![추가 메뉴](assets/more-menu.png) > **업로드**&#x200B;를 클릭하여 레코드에 대한 새 표지 이미지를 추가합니다.

   자세한 내용은 [레코드에 표지 이미지 추가](/help/quicksilver/planning/records/add-a-cover-image-to-a-record.md)를 참조하십시오.

1. (선택 사항) 기존 썸네일 또는 **썸네일 아이콘** ![세부 정보 페이지의 레코드 썸네일 아이콘](assets/record-thumbnail-icon-on-details-page.png) 위로 마우스를 가져간 다음 **자세히** 메뉴 ![추가 메뉴](assets/more-menu.png) > **썸네일 편집**&#x200B;을 클릭하여 레코드에 대한 썸네일을 추가합니다.

   자세한 내용은 [레코드에 썸네일 추가](/help/quicksilver/planning/records/add-thumbnails-to-records.md)를 참조하십시오.

   Workfront은 변경 사항을 자동으로 저장합니다.

1. (선택 사항) 레코드 페이지의 오른쪽 상단에 있는 **실시간 표시기** ![실시간 표시기 아이콘](assets/real-time-indicator-icon.png)을 클릭한 다음 **공동 작업자 표시** 설정을 사용하여 다른 사용자가 편집하고 있는 필드를 실시간으로 강조 표시합니다.

   레코드에 동시에 액세스하는 모든 사용자의 이름과 아바타가 이 영역에 표시됩니다.

   설정을 사용하지 않으면 아바타와 이름이 실시간 표시기 영역에 나열되고 편집 중인 필드는 강조 표시되지 않습니다.

   ![실시간 표시기가 확장된 레코드 미리 보기 상자](assets/real-time-indicator-expanded-record-preview-box.png)

1. (선택 사항) 레코드의 세부 정보를 내보내려면 **내보내기** 메뉴 ![레코드 세부 정보 페이지의 내보내기 아이콘](assets/export-icon-in-record-details-page.png)을 클릭합니다. 자세한 내용은 [레코드 세부 정보 내보내기](/help/quicksilver/planning/records/export-the-record-page.md)를 참조하십시오.


## 계획 섹션의 Workfront 객체에서 레코드 편집

레코드를 Workfront 오브젝트와 연결한 후 오브젝트의 계획 섹션에서 Workfront의 Workfront Planning 레코드를 편집할 수 있습니다.

자세한 내용은 [Workfront 개체에서 레코드 연결 관리](/help/quicksilver/planning/records/manage-records-in-planning-section.md)를 참조하십시오.

## 값을 업데이트할 때 단일 또는 다중 선택 필드 설정 편집

<!--some of this information is also available in Edit fields article - update both when necessary-->

단일 또는 다중 선택 필드의 정보를 업데이트할 때 필드를 편집하지 않고도 필드에 새로운 선택 사항을 추가할 수 있습니다.

>[!IMPORTANT]
>
>이 섹션에서 설명하는 기능은 표 보기에서만 사용할 수 있습니다. 단일 또는 다중 선택 필드가 표시되는 다른 영역에서는 사용할 수 없습니다.

**예**

Status 라는 단일 선택 필드에 New 및 Closed 라는 선택 사항이 있을 수 있으며 In 진행 중 상태에 대한 선택 사항을 추가할 수 있습니다. 다음 중 하나를 수행하여 선택 사항을 추가할 수 있습니다.

* 필드 편집 중 자세한 내용은 [필드 편집](/help/quicksilver/planning/fields/edit-fields.md)을 참조하세요.
* 아래 설명된 대로 표 보기에서 레코드를 편집하는 동안 새 옵션을 추가합니다.

레코드를 편집할 때 기존 선택 필드에 새 선택을 추가하려면 다음을 수행합니다.

1. 레코드 유형 페이지로 이동하여 테이블 보기를 엽니다.
1. 선택 사항을 추가할 단일 또는 다중 선택 필드를 테이블 보기에 새 열로 추가합니다. 자세한 내용은 [필드 만들기](/help/quicksilver/planning/fields/create-fields.md)를 참조하십시오.
1. 필드의 셀을 두 번 클릭하여 인라인 필드 편집을 시작합니다.
1. 추가할 선택 항목의 이름을 입력한 다음 **선택 항목 추가**&#x200B;를 클릭합니다.

   ![테이블 보기의 단일 선택 필드에 선택 항목 추가](assets/add-choice-in-table-view-for-single-select-field.png)

   새 선택 항목이 단일 선택 필드에 즉시 추가됩니다.

   각 선택 항목에 새 선택 값도 추가됩니다. API 호출 또는 기타 통합에서 선택 값을 사용할 수 있습니다. 자세한 내용은 [필드 만들기](/help/quicksilver/planning/fields/create-fields.md)를 참조하십시오.


