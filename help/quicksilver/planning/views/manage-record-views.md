---
title: 레코드 보기 관리
description: Adobe Workfront Planning을 사용할 때 표, 타임라인 또는 달력 보기에 레코드를 표시할 수 있습니다. 이 문서에서는 보기를 만들고 기존 보기를 편집하는 방법에 대해 설명합니다.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: 77342724-0182-4134-903b-4428d54cdceb
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Uq0-7VfCb4nKr2xCXKmtJgwh0q-0iwTfu8mP2DgVBSU'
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
source-git-commit: 1add3649a83f64ef1063cba437d9a7cfc3c4657d
workflow-type: tm+mt
source-wordcount: '1394'
ht-degree: 2%
---
# 레코드 보기 관리

<!--

<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>

-->

{{planning-important-intro}}

Adobe Workfront Planning 영역에서 레코드 유형을 선택한 후 해당 유형의 모든 레코드를 다양한 방법으로 표시할 수 있습니다.

자신에게 가장 적합한 방식으로 정보를 탐색하고 이해할 수 있는 유연성을 제공하는 여러 형식의 보기에서 레코드를 볼 수 있습니다. 구조화된 개요, 연대순 스토리, 날짜 기반 레이아웃 또는 간단한 스크롤 가능한 목록을 원하는 경우 각 보기는 고유한 관점을 제공합니다.

다음 보기에서 레코드를 볼 수 있습니다.

* 테이블

  자세한 내용은 [테이블 보기 관리](/help/quicksilver/planning/views/manage-the-table-view.md)를 참조하십시오.

* 타임라인

  자세한 내용은 [타임라인 보기 관리](/help/quicksilver/planning/views/manage-the-timeline-view.md)를 참조하십시오.

* 캘린더

  자세한 내용은 [일정 보기 관리](/help/quicksilver/planning/views/manage-the-calendar-view.md)를 참조하세요.

* 목록

  연결된 레코드 페이지의 레코드를 목록 보기로 볼 수 있습니다.

  >[!IMPORTANT]
  >
  >레코드 유형 페이지의 레코드 목록에는 목록 보기를 적용할 수 없습니다. 레코드의 연결된 레코드 페이지의 목록 보기만 연결된 프로젝트 목록에 적용할 수 있습니다. <!--this will change-->

  자세한 내용은 다음 문서를 참조하십시오.

  * [레코드에 연결된 레코드 페이지 추가](/help/quicksilver/planning/records/add-a-connected-records-page-to-a-record.md)
  * [목록 보기 관리](/help/quicksilver/planning/views/manage-the-list-view.md)

이 문서에서는 레코드 보기에 대한 다음 정보를 설명합니다.

* [보기 만들기 및 편집](#create-or-edit-record-views)
* [보기에서 실시간 현재 상태 표시기를 사용합니다.](#enable-the-real-time-presence-indicator-in-a-view)
  <!--* [Add a view as a favorite](#add-a-view-as-a-favorite) - not possible yet-->

Workfront Planning 레코드 보기 관리에 대한 자세한 내용은 다음 문서를 참조하십시오.

* [레코드 보기 삭제](/help/quicksilver/planning/views/delete-record-views.md)
* [중복 레코드 보기](/help/quicksilver/planning/views/duplicate-record-views.md)
* [보기 공유](/help/quicksilver/planning/access/share-views.md)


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
   </td> </tr>

<tr> 
   <td role="rowheader"><p>Adobe Workfront 라이선스</p></td> 
   <td><p>워크플로 라이트 이상</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Planning 라이선스</p></td> 
   <td><p> 보기를 만들고 삭제하는 Planning Standard</p>
   <p>뷰 요소를 업데이트할 계획 기여자 이상</p>
   <p><b>메모</b><p>
   <p>모든 고객에게 Planning Contributor 라이센스가 있는 것은 아닙니다.</p>
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>액세스 수준 구성</p></td> 
   <td> <p>워크플로우와 Planning 패키지가 모두 있는 경우 액세스 레벨에 워크플로우와 Planning 라이선스 유형을 모두 추가해야 합니다.</p>   
</td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>개체 권한</p></td> 
   <td>   <p>보기에 대한 권한 관리</p>  
   <p>보기에 대한 권한을 보고 일시적으로 보기 설정을 변경하거나 복제합니다.</p> </td> 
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
   <td><p> Standard to create and delete views</p>
   <p>Contributor or higher to update view elements</p>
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
   <td>   <p>Manage permissions to a view</p>  
   <p>View permissions to a view to temporarily change the view settings or to duplicate it</p> </td> 
  </tr> 
<tr>
   <td role="rowheader"><p>Layout template</p></td>
   <td> Users with a Light or Contributor license must be assigned a layout template that includes Planning.
   <p>Standard users and System Administrators have the Planning areas enabled by default.</p></div></li></ul>
</td>
  </tr>
</tbody> 
</table>
-->

## 레코드 보기 작업 시 고려 사항

* Workfront Planning 보기는 레코드 유형별로 다릅니다. 동일한 보기를 두 개의 다른 레코드 유형에 적용할 수 없습니다.
* 만든 보기는 사용자와 보기를 공유하는 사용자만 볼 수 있습니다.
* 보기를 수정하거나 삭제하면 보기에 대한 권한이 있는 모든 사용자에 대해 수정 및 삭제됩니다.
* 각 사용자는 최대 100개의 보기를 만들 수 있습니다. 레코드 유형에 대해 100개 이상의 보기를 표시할 수 있지만 한 사용자가 100개의 보기만 만들 수 있습니다.
* 일부 보기 요소는 동일한 레코드에 대한 여러 보기에 적용할 수 있지만 각 레코드 보기에 대해 고유합니다.

  * 필터
  * 정렬(표 보기)
  * 행 색상(표 보기용)
  * 필드(테이블 보기용)
  * 분류 (타임라인 보기의 경우)
  * 그룹화(테이블 및 타임라인 보기)
  * 막대 모양(타임라인 및 달력 보기의 경우)
  * 행 높이(표 및 월별 달력 보기의 경우)

  예를 들어, 테이블 보기에서 필터를 만들 때 선택한 보기(테이블 보기)에서만 필터 결과가 표시되고 레코드 유형과 연관된 모든 보기에서는 표시되지 않습니다.

  >[!TIP]
  >
  >일부 보기 요소는 모든 보기에서 사용할 수 없습니다.

<!--    
<div class="preview">

* Record views are organized in the following sections, by default: 

    * **My views**: Views you created. 
    * **Shared views**: Views shared with you by others. 
    * **System views**: Views created by the system. System views are available only for list views. 

    You cannot rename of modify default view sections. 

* You can create custom sections for your views and move your views or the views shared with you to the custom sections. You cannot move system views to a custom view. 

</div>
-->

<!--above - check for casing, right now it shows capital "V" for these sections-->

## 레코드 보기 간의 유사성 및 차이점

다음 표는 표, 타임라인 및 달력 보기 간의 유사점과 차이점을 보여 줍니다.

<!--some of these are NOT available right now; if you make this public, comment out the ones not there-->

| 기능 | 테이블 보기 | 타임라인 보기 | 캘린더 보기 | 목록 보기 |
|-----------------------------------------------------------------------|------------|---------------|--------------|---------|
| 표 형식으로 레코드 표시 | ✓ |              | | ✓ |
| 모든 필드를 표나 목록에 열로 표시 | ✓ |              |    | ✓ |
| 필드(또는 열) 숨기기 또는 표시 | ✓ |               |    | ✓ |
| 각 레코드의 필드 값 편집 | ✓ |               |             | ✓ |
| 보기에 새 행으로 레코드 추가 | ✓ |               |        | ✓ |
| 보기에 필드를 새 열로 추가 | ✓ |               |         | ✓ |
| 외부 목록에서 행을 복사하여 표에 붙여넣기 | ✓ |               |          | ✓ |
| 타임라인에 레코드 표시 |            | ✓ |             |  |
| 레코드 필터링 | ✓ | ✓ | ✓ | ✓ |
| 달력에 레코드 표시 |           |              | ✓ |  |
| 그룹 레코드 | ✓ | ✓ |  |  |
| 레코드 정렬 | ✓ |              |  | ✓ |
| 색상 코드 레코드 | ✓ | ✓ | ✓ |  |
| 색상 코드 그룹화 |           | ✓ |  |  |
| 특정 레코드 검색 | ✓ | ✓ |  | ✓ |
| 다른 사용자와 보기 공유 | ✓ | ✓ | ✓ | ✓ |
| 보기에서 레코드의 페이지를 엽니다. | ✓ | ✓ |    | ✓ |
| 연도 및 분기별 레코드 표시 |           | ✓ |    |  |
| 월별 레코드 표시 |           | ✓ | ✓ |  |
| 주별 레코드 표시 |           |               | ✓ |  |
| 보기에서 정보 내보내기 | ✓ |               |    |  |
| 전체 화면으로 표시 | ✓ | ✓ | ✓ |  |
| 보기에서 레코드 만들기 | ✓ | ✓ | ✓ | ✓ |
| 연결별로 레코드 분류 |          | ✓ |    |  |

## 보기 만들기 또는 편집 {#create-or-edit-views}

이 섹션의 정보는 다음 보기 유형에 적용됩니다.

* 테이블
* 타임라인
* 캘린더

목록 보기에 대한 자세한 내용은 [목록 보기 관리](/help/quicksilver/planning/views/manage-the-list-view.md)를 참조하십시오.

{{step1-to-planning}}


1. 작업 영역의 카드를 클릭합니다.

   작업공간이 열리고 레코드 유형이 카드로 표시됩니다.

1. 레코드 유형 카드를 클릭합니다.

   레코드 유형 페이지가 열립니다.

   기본적으로 선택한 유형의 모든 레코드가 테이블 뷰에 표시됩니다.

1. 현재 보기 이름 옆에 있는 드롭다운 아이콘 ![드롭다운 아이콘](assets/drop-down-icon.png)을 클릭한 다음 **+새 보기**&#x200B;를 클릭합니다.

1. 다음 유형의 뷰 중에서 선택합니다.

   * 테이블
   * 타임라인
   * 캘린더

1. 보기 유형을 선택한 다음 **만들기**&#x200B;를 클릭합니다. 새 보기가 드롭다운 메뉴 <!--<span class="preview">in the **My views** section</span>-->에 추가됩니다.

   <!--<span class="preview">Shared views are listed under the **Shared views** section. </span>-->

   >[!TIP]
   >
   >레코드 유형을 만들면 기본적으로 테이블 뷰도 만들어집니다.
   >
   >타임라인 또는 달력 보기를 만들려면 보기를 만드는 레코드 종류에는 최소 두 개 이상의 날짜 필드가 있어야 합니다.
   >
   >그렇지 않으면 [타임라인] 및 [달력] 옵션이 흐리게 표시됩니다.
   >  

   ![보기 상자 만들기](assets/create-view-box.png)

   <!--
    1. <span class="preview">(Optional) From a view you created or that is shared with you, hover over the name of the view, then click the **More** menu ![More menu](assets/more-menu.png) > **Move to section** > choose a section to move the view to another section</span>
        <span class="preview">Or</span>
        <span class="preview">Click **New section** to create a section.</span>
        <span class="preview">The **New section** box opens.</span>
    1. <span class="preview">(Conditional) In the **New section** box, add a name for the section, then click **Create**.</span>
        <span class="preview">![New section box for views](assets/new-section-box-with-create-button.png)</span>
        <span class="preview">The view you selected is placed under the new section. You can move views between sections any time.</span>
        <span class="preview">Sections you create are visible only to you. Other users can create their own sections.</span>
    1. <span class="preview">(Optional) Hover over the name of a section, click the **More** menu ![More menu](assets/more-menu.png), then click **Rename** to rename a section.</span>
    -->
1. (선택 사항) 기존 보기를 편집하려면 현재 보기 이름 오른쪽에 있는 드롭다운 메뉴를 클릭한 다음 **검색** 필드에 보기 이름을 입력하고 키보드에서 Enter 키를 누릅니다.

   >[!TIP]
   >
   >다음 키보드 조합을 사용하여 Workfront Planning 페이지에서 글로벌 검색 상자를 열고 보기를 검색할 수 있습니다.
   >
   >* Windows의 경우 CTRL+K
   >* Mac의 경우 ⌘+K
   >
   >![글로벌 검색 상자](assets/global-search-box.png)

1. (선택 사항) 보기 드롭다운 메뉴에서 원하는 순서로 보기를 드래그하여 놓습니다.

   ![레코드 형식 목록의 보기 형식 드롭다운](assets/view-types-drop-down-from-record-type-list.png)

1. (조건부) 타임라인 또는 달력 보기를 만들 때 **다음**&#x200B;을 클릭합니다.

   기본적으로 Workfront은 보기에 다음 이름 중 하나를 제공합니다.

   * `Table < number >`
   * `Timeline < number >`
   * `Calendar < number >`

   이 숫자는 자동으로 생성된 증가값입니다.

1. (조건부) 타임라인 또는 달력 보기에 표시할 레코드에 대한 **시작** 및 **종료 날짜**&#x200B;를 선택합니다.

   >[!NOTE]
   >
   >    레코드 날짜 필드에서 선택하거나 연결된 레코드 또는 개체 유형에서 날짜 필드를 조회할 수 있습니다.
   >
   >레코드 유형을 연결할 때 조회 필드를 선택할 때에는 날짜 필드(MAX 또는 MIN)에 집계자를 사용해야 합니다. 집계자만 추가하면 연결의 날짜를 타임라인 및 달력 보기의 시작 및 종료 날짜로 사용할 수 있습니다.
   >
   >자세한 내용은 [레코드 종류 연결](/help/quicksilver/planning/architecture/connect-record-types.md)을 참조하세요.

1. Click **Create**.

   보기가 새 탭으로 표시됩니다. 보기가 만들어지거나 사용자와 공유될 때부터 시간 순서대로 표시됩니다.
1. (선택 사항) 선택한 레코드 종류에 대한 모든 보기를 표시하려면 마지막 보기 옆의 **자세히** 메뉴 ![추가 삽입 아래쪽 아이콘 보기](assets/more-caret-down-icon-views.png)를 클릭합니다.

   마지막 보기 탭 뒤에 **자세히** 메뉴 아래에 추가 보기가 표시됩니다. **자세히** 메뉴 옆의 숫자는 추가 보기 수를 표시합니다.
1. (선택 사항) 보기가 만들어진 후 보기의 이름을 바꾸려면 보기 드롭다운 메뉴를 클릭한 다음 **자세히** 메뉴 ![추가 메뉴](assets/more-menu.png) > **이름 바꾸기**&#x200B;를 클릭하여 보기 이름을 업데이트합니다

   또는

   보기 이름을 두 번 클릭하고 새 이름을 입력하십시오.  <!--ensure there is not another saving step here?!-->

1. (선택 사항) **전체 화면** 아이콘 ![전체 화면 열기 아이콘](assets/open-full-screen-icon.png)을 클릭하여 전체 화면에서 보기를 연 다음 **전체 화면 종료** 아이콘 ![전체 화면 종료 아이콘](assets/exit-full-screen-icon.png) 또는 키보드에서 Esc 키를 눌러 전체 화면을 종료합니다.

1. (선택 사항) 특정 유형의 보기를 관리하려면 다음 문서를 참조하십시오.

   * [표 보기 관리](/help/quicksilver/planning/views/manage-the-table-view.md)
   * [타임라인 보기 관리](/help/quicksilver/planning/views/manage-the-timeline-view.md)
   * [달력 보기 관리](/help/quicksilver/planning/views/manage-the-calendar-view.md)

## 보기에서 실시간 현재 상태 표시기 활성화

보기의 실시간 상태 표시기를 따라 다른 사용자가 사용자와 동시에 레코드를 편집하고 있는지 확인할 수 있습니다.

>[!NOTE]
>
>목록 보기에서 실시간 현재 상태 표시기를 볼 수 없습니다.

기본적으로 모든 레코드 보기의 오른쪽 위 모서리에 표시함과 동시에 레코드 정보를 편집하는 다른 사용자의 아바타입니다.

표 보기를 표시할 때 레코드를 볼 때 다른 사용자가 편집하고 있는 필드를 볼 수도 있습니다.

자세한 내용은 [테이블 보기 관리](/help/quicksilver/planning/views/manage-the-table-view.md)를 참조하십시오.



<!--## Add a view as a favorite - this is not possible yet-->
