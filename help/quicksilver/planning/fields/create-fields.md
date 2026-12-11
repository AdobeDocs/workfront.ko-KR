---
title: 필드 만들기
description: Adobe Workfront Planning에서 각 레코드 유형에 대한 사용자 정의 필드를 만들 수 있습니다. 그런 다음 필드를 Workfront Planning 레코드와 연결할 수 있습니다.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: 7e2bb0ee-5f25-4307-9fec-876590c0ae1a
last-update: '2026-04-01T18:23:03.000Z'
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
TQID: 'https://experienceleague.adobe.com/S5Cb-wdfeCKuogJgIlfVZ-J3rUn0ca0NG1-SSD2SPJA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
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
source-wordcount: '6351'
ht-degree: 1%
---
<!--
Should the structure of this article be like this other one: https://experienceleague.adobe.com/docs/workfront/using/administration-and-setup/customize/custom-forms/custom-form-builder/use-the-custom-form-builder/add-a-custom-field-to-a-custom-form.html?lang=en ??
-->

<!--
will they add a way to create fields elsewhere than in a table?! - how will that change the structure of this article? 
-->

<!--
Do we need this for FORMULAS: when we release permissions to RECORDS and we release referring lookup fields in a formula field, update considerations to say that lookup fields from linked records depends on the permissions to the record; if they have no permissions to view a linked record, they won't be able to use that records's lookup fields in a formula - not sure is needed??
-->

# 필드 만들기


<span class="preview">이 페이지에서 강조 표시된 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다. 미리보기에 릴리스된 후 빠른 릴리스를 활성화한 고객을 위해 프로덕션 환경에서도 매월 동일한 기능을 사용할 수 있습니다. </span>

<span class="preview">빠른 릴리스에 대한 자세한 내용은 [조직의 빠른 릴리스 사용 또는 사용 안 함](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)을 참조하세요. </span>


{{planning-important-intro}}

Adobe Workfront Planning에서 레코드 유형에 대한 사용자 정의 필드를 만들 수 있습니다. 그런 다음 필드를 Workfront Planning 레코드와 연결하여 레코드 정보를 개선할 수 있습니다.

레코드 유형과 연결할 필드를 만들려면 먼저 레코드 유형을 만들어야 합니다. 자세한 내용은 [레코드 종류 만들기](/help/quicksilver/planning/architecture/create-record-types.md)를 참조하세요.

Workfront Planning에서 다음과 같은 방법으로 필드를 생성할 수 있습니다.

* [처음부터](#create-fields-from-scratch)
* [레코드 유형 연결](#create-fields-by-connecting-record-types)
* [레코드 유형 만들기](#create-fields-by-creating-a-record-type)
* [템플릿으로 작업 공간 만들기](#create-fields-by-creating-a-workspace-from-a-template)
* [Excel 또는 CSV 파일을 사용하여 레코드 유형 가져오기](#create-fields-when-importing-record-types-from-a-csv-or-excel-file)
* [기존 Workfront 필드의 사본 가져오기](#create-fields-by-importing-them-from-workfront)

Workfront Planning 필드에 대한 자세한 내용은 [Workfront Planning 필드 개요](/help/quicksilver/planning/fields/fields-overview.md)를 참조하십시오.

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
   <td><p> Standard </p>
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
   <td>   <p>Manage permissions to a workspace and record type</a> </p>  
   <p>System Administrators have permissions to all workspaces, including the ones they did not create.</p> </td> 
  </tr> 
</tbody> 
</table>
-->


## 레코드 필드에 대한 고려 사항

* 테이블 보기에서만 필드를 만들 수 있습니다.
* 프로덕션 환경에서는 새로 추가된 필드가 추가되고 모든 테이블 보기에서 볼 수 있습니다.

  <span class="preview">미리 보기 환경에서 새로 추가된 필드가 포함된 모든 테이블 보기에서 숨겨진 필드로 추가됩니다. 새 필드를 추가하는 데 사용하는 보기에 새 필드가 표시됩니다. </span>
* 레코드 필드에 대한 전체 고려 사항 목록을 보려면 [Workfront Planning 필드 개요](/help/quicksilver/planning/fields/fields-overview.md)를 참조하십시오.

## 레코드 유형을 연결하여 필드 만들기

두 레코드 형식 또는 다른 응용 프로그램의 레코드 형식과 개체 형식 간에 새 연결을 추가할 때 연결된 레코드 필드를 만들 수 있습니다.

Workfront Planning 레코드 종류 연결에 대한 자세한 내용은 [레코드 종류 연결](/help/quicksilver/planning/architecture/connect-record-types.md)을 참조하십시오.

<!--

## Create fields by importing record types using an Excel or CSV file
For more information, see [Create record types](/help/quicksilver/planning/architecture/create-record-types.md).
-->

## 레코드 유형을 만들어 필드 만들기

레코드 유형을 만들 때 새 레코드 유형과 연관된 여러 필드도 기본적으로 만들어집니다. 자세한 내용은 [레코드 종류 만들기](/help/quicksilver/planning/architecture/create-record-types.md)를 참조하세요.

## 템플릿으로 작업 공간을 만들어 필드 만들기

템플릿에서 작업 영역을 만들 때 Adobe Workfront Planning은 레코드 유형에 대한 필드를 만듭니다.

자세한 내용은 [작업 영역 만들기](/help/quicksilver/planning/architecture/create-workspaces.md)를 참조하십시오.



## CSV 또는 Excel 파일에서 레코드 유형을 가져올 때 필드 만들기

CSV 또는 Excel 파일을 사용하여 레코드 유형을 가져올 때 필드를 가져올 수 있습니다.

자세한 내용은 [레코드 종류 만들기](/help/quicksilver/planning/architecture/create-record-types.md)를 참조하세요.

## Workfront에서 필드를 가져와 필드 만들기

>[!IMPORTANT]
>
>Planning을 독립형 제품으로 구입한 고객은 Workfront에서 가져와 필드를 생성할 수 없습니다.

기존 Workfront 필드의 복사본을 가져올 수 있습니다.

Workfront에서 필드를 가져오면 Workfront Planning 레코드 유형에 대한 각 필드의 사본이 만들어집니다.

필드를 복사한 후 필드는 서로 독립적이며 정보를 교환하지 않습니다.

자세한 내용은 [Workfront에서 필드 가져오기](/help/quicksilver/planning/fields/import-fields-from-workfront.md)를 참조하십시오.


## 처음부터 필드 만들기 {#create-fields-from-scratch}

<!--in a table (not sure if this can be done elsewhere?!-->

<!--the first 3 steps are the same as in Import fields from Workfront-->

{{step1-to-planning}}

1. 필드를 만들 레코드가 있는 작업 영역을 클릭합니다.

   작업공간이 열리고 레코드 유형이 표시됩니다.

   >[!TIP]
   >
   >프로덕션 환경의 보조 작업 영역에서는 글로벌 레코드 유형에 대한 필드를 만들 수 없습니다.
   >
   ><span class="preview">미리 보기 환경의 보조 작업 영역에서 글로벌 레코드 형식에 대한 필드를 만들 수 있습니다. 보조 작업 영역에 대해 로컬인 필드는 해당 작업 영역에서만 볼 수 있습니다. </span>


1. 기록 유형의 카드를 클릭합니다.

   레코드 유형과 연관된 모든 기존 레코드는 테이블 뷰의 행에 표시됩니다.

   >[!TIP]
   >
   >    레코드가 표시되지 않으면 아직 레코드가 없거나 화면에 표시되는 내용을 제한하는 필터가 적용될 수 있습니다.

   레코드 유형과 연관된 모든 기존 필드가 테이블 뷰의 열에 표시됩니다.

   >[!TIP]
   >
   >    일부 필드가 숨겨져 있을 수 있습니다. 필드를 클릭하고 테이블 보기에서 열로 보려는 필드의 토글을 활성화합니다.

1. 테이블 보기의 오른쪽 위 모서리에 있는 **+** 아이콘을 클릭합니다

   또는

   열 머리글 위로 마우스를 가져간 후 필드 이름 뒤에 있는 아래쪽 화살표를 클릭한 다음 **왼쪽 삽입** 또는 **오른쪽 삽입**&#x200B;을 클릭하여 새 필드를 추가합니다.
1. **새 필드** 탭에서 **필드 형식** 상자에서 필드 형식을 검색하거나 다음 필드 형식 중에서 선택하십시오.

   **새 필드** 탭에서 관련 키워드를 사용하여 **필드 형식** 상자에서 필드 형식을 검색하거나 아래에 나열된 필드 형식 중에서 선택하십시오.

   >[!TIP]
   >
   >    &quot;Budget&quot;을 입력하면 숫자 및 통화의 필드 유형이 간단한 목록으로 표시됩니다.



   * [한 줄 텍스트](#single-line-text)
   * [단락](#paragraph)
   * [다중 선택](#multi-select)
   * [단일 선택](#single-select)
   * [일자](#date)
   * [숫자](#number)
   * [백분율](#percentage)
   * [통화](#currency)
   * [확인란](#checkbox)
   * [공식](#formula)
   * [사람](#people)
   * [생성한 사람](#created-by)
   * [생성 일자](#created-date)
   * [마지막 수정자](#last-modified-by)
   * [마지막 수정일](#last-modified-date)
   * [레코드 ID](#record-id)
   <!--
    * [Approved date](#approved-date)
    * [Approved by](#approved-by)
    -->
   <!--
    * [Object](#object-field-type)
    
    <div class="preview">

    * [Document](#document)

    </div>
    -->

   >[!IMPORTANT]
   >
   >* 필드 이름은 레코드 유형별로 고유해야 합니다.
   >
   ><!--* <span class="preview">Field names cannot contain brackets, parentheses, colons, braces, or formula expressions.</span>-->
   >
   >* 필드를 저장한 후에는 필드의 필드 유형을 변경할 수 없습니다.
   >
   >* 필드 유형 이름과 관련될 수 있는 모든 키워드를 사용할 수 있습니다. 예를 들어 &quot;예산&quot;을 검색하면 숫자 또는 통화 필드 유형이 표시됩니다.

1. 아래 섹션에 설명된 대로 각 필드를 계속 추가합니다.
1. (선택 사항 및 조건부) 필드를 추가한 후 테이블 보기 열 헤더의 필드 이름 위로 마우스를 가져간 후 **자세히** 드롭다운 메뉴를 클릭한 다음 **필드 편집**&#x200B;을 클릭하여 필드를 편집합니다.

   자세한 내용은 [필드 편집](/help/quicksilver/planning/fields/edit-fields.md)을 참조하세요.
1. (선택 사항 및 조건부) 필드를 추가한 후 테이블 보기 열 헤더의 필드 이름 위로 마우스를 가져간 후 **자세히** 드롭다운 메뉴를 클릭한 다음 **삭제**&#x200B;를 클릭하여 필드를 삭제합니다.

   자세한 내용은 [필드 삭제](/help/quicksilver/planning/fields/delete-fields.md)를 참조하십시오.

1. (선택 사항 및 조건부) 필드를 추가한 후 테이블 보기 열 헤더의 필드 이름 위로 마우스를 가져간 후 **자세히** 드롭다운 메뉴를 클릭한 다음 **필드 공유**&#x200B;를 클릭하여 필드를 공유합니다.

   자세한 내용은 [필드 공유](/help/quicksilver/planning/access/share-fields.md)를 참조하십시오.

### 한 줄 텍스트 {#single-line-text}

한 줄 텍스트 필드는 제한된 영숫자 정보를 캡처합니다. 예를 들어 소유자, 관련자, 팀 또는 조직 단위 정보를 한 줄 텍스트 필드에 캡처할 수 있습니다. 한 줄 텍스트 필드의 내용은 최대 1,000자까지 사용할 수 있습니다. <!-- used to be 250 but just tested with 1000 and it allowed this as a maximum. -->

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **한 줄 텍스트** 필드 형식을 선택합니다.

   ![한 줄 텍스트 필드 형식](assets/single-line-text-field-type.png)

1. **새 필드** 탭에 다음 정보를 추가하십시오.
   * **이름**: 테이블이나 레코드의 세부 정보 페이지에 표시되는 필드의 이름입니다. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **설명**: 필드에 대한 추가 정보입니다. 테이블에 있는 필드의 열 헤더 위로 마우스를 가져갈 때 또는 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭할 때 필드에 대한 설명이 표시됩니다.

   * <span class="preview">**모든 레코드에 대해 이 필드의 값을 고유하게 설정**: 이 형식의 모든 레코드에 대한 필드 값을 고유하게 설정하려면 이 설정을 활성화하십시오. 예를 들어 이 필드에 일련 코드와 같은 고유한 텍스트 식별자가 저장되어 있으면 각 레코드에 대해 코드가 고유해야 합니다. 필드를 글로벌 레코드 유형의 보조 레코드 공간에 가져오는 경우 필드 제한은 보조 작업 영역에도 적용됩니다. 하지만 동일한 작업 영역에 속하는 레코드에 대해서만 값이 제한됩니다. 레코드를 만들거나 편집할 때 중복 값은 경고와 함께 강조 표시됩니다. 이 경고는 레코드를 만들거나 편집하는 방법(수동으로, 가져오기, 요청 양식 사용 또는 Workfront MCP 서버 사용)에 관계없이 모든 레코드에 적용됩니다. </span>

   * **필드 액세스**: 이 필드에 다른 사용자가 사용할 수 있는 권한을 나타냅니다.
1. Click **Create**.

   새 한 줄 필드가 레코드 유형에 열로 추가되고 해당 값을 레코드와 연결할 수 있습니다.


### 단락 {#paragraph}

단락 필드는 설명 필드와 마찬가지로 레코드에 대한 추가 영숫자 정보를 캡처합니다.

>[!TIP]
>
>* 하나의 레코드 유형에 최대 20개의 단락 필드를 사용할 수 있습니다.
>
>* 단락 필드의 컨텐츠는 최대 10,000자까지 사용할 수 있습니다.
>* 서식 있는 텍스트 서식을 사용하면 단락 필드가 표 보기 또는 레코드의 세부 정보 페이지에 표시될 때 단락 필드의 내용을 향상시킬 수 있습니다. 자세한 내용은 [레코드 편집](/help/quicksilver/planning/records/edit-records.md)을 참조하세요.
>


1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **단락** 필드 형식을 선택합니다.

   ![단락 필드 형식](assets/paragraph-field-type.png)


1. **새 필드** 탭에 다음 정보를 추가하십시오.
   * **이름**: 테이블이나 레코드의 세부 정보 페이지에 표시되는 필드의 이름입니다. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.
   * **필드 액세스**: 이 필드에 다른 사용자가 사용할 수 있는 권한을 나타냅니다.
1. Click **Create**.

   새 단락 필드가 레코드 종류에 열로 추가되고 해당 값을 레코드와 연결할 수 있습니다.


### 다중 선택 {#multi-select}

다중 선택 필드를 사용하여 드롭다운 메뉴에서 두 개 이상의 옵션을 선택하여 모든 형식의 추가 정보를 캡처할 수 있습니다.

>[!NOTE]
>
>이 섹션에서 설명하는 기능 외에도 테이블 보기에서 레코드의 다중 선택 필드 값 인라인을 편집할 때 새 선택 사항을 추가할 수 있습니다. 자세한 내용은 문서 [레코드 편집](/help/quicksilver/planning/records/edit-records.md)의 &quot;단일 또는 다중 선택 필드에 대한 정보 편집&quot; 섹션을 참조하십시오.
>

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **다중 선택** 필드 형식을 선택합니다.

   ![다중 선택 필드 형식](assets/multi-select-field-type.png)


1. **새 필드** 탭에 다음 정보를 추가하십시오.
   * **이름**: 테이블이나 레코드의 세부 정보 페이지에 표시되는 필드의 이름입니다. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.
   * **선택 항목**: 이 필드를 업데이트할 때 사용자가 선택할 수 있는 옵션입니다. 각 선택 항목의 이름에 숫자와 문자를 모두 사용할 수 있습니다.
1. 선택 항목을 추가하려면 **선택 항목 추가**&#x200B;를 클릭하십시오. 다중 선택 필드에 추가할 수 있는 선택 항목 수에는 제한이 없습니다.
1. (선택 사항) 원하는 순서로 각 선택 사항을 수동으로 끌어다 놓거나
   선택 항목을 알파벳순으로 자동으로 나열하려면 선택 항목 정렬 A-Z **옵션을 선택합니다. <!--Add this if they added this functionality: You cannot edit this option after you save the field.-->**
1. (선택 사항) 선택 사항을 제거하려면 그 오른쪽에 있는 **x** 아이콘을 클릭합니다.
1. 선택 항목의 왼쪽에 있는 색상 견본을 클릭하여 색상 선택기를 확장하고 각 옵션의 색상을 사용자 지정합니다.

1. 미리 정의된 색을 선택하려면 **색상 견본**&#x200B;을 클릭하세요.

   또는

   색 선택기나 16진수 코드를 사용하여 사용자 지정 색을 선택하려면 **사용자 지정**&#x200B;을 클릭하세요.
1. 색상 상자 외부를 클릭하여 닫습니다.

1. **기본 선택 항목** 필드에서 기본적으로 이 필드에 표시할 선택 항목을 선택합니다. 두 개 이상의 선택을 할 수 있습니다. 사용자는 이 필드를 업데이트할 때 기본 선택 사항을 제거할 수 있습니다.

1. Click **Create**.

   새 다중 선택 필드가 레코드 유형에 열로 추가되고 해당 값을 레코드와 연결할 수 있습니다.

1. (선택 사항) 테이블 보기의 필드 이름 위에 마우스를 놓고 필드 이름 오른쪽에 있는 드롭다운 메뉴를 클릭한 다음 **필드 편집**&#x200B;을 클릭합니다.
1. **값 표시** 설정을 켜서 각 선택 항목에 대한 값을 표시합니다. 값은 Workfront 데이터베이스에 나타나는 각 선택 항목의 이름입니다.

   >[!NOTE]
   >
   >* Workfront은 각 선택 항목에 고유한 값을 할당합니다.
   >
   >* 값은 소문자 형식의 선택 이름과 일치합니다. 여러 단어는 밑줄로 구분됩니다.
   >
   >* 값은 여러 필드 간에 반복될 수 있지만 한 필드에 대해 고유해야 합니다.
   >
   > ![값 표시 전환](assets/show-values-toggle-and-choices-with-values.png)

1. (선택 사항) API 호출 및 기타 통합에서 선택 값을 사용합니다.
1. **필드 액세스** 필드를 업데이트하여 다른 사용자에게 이 필드에 대한 사용 권한을 지정하십시오.

### 단일 선택 {#single-select}

필드를 한 번 선택하면 드롭다운 메뉴에서 옵션 하나를 선택하여 원하는 형식으로 추가 정보를 캡처할 수 있습니다.

>[!NOTE]
>
>이 섹션에 설명된 기능 외에도 테이블 보기에서 레코드의 단일 선택 필드 값을 인라인으로 편집할 때 새 선택 사항을 추가할 수 있습니다. 자세한 내용은 문서 [레코드 편집](/help/quicksilver/planning/records/edit-records.md)의 &quot;단일 또는 다중 선택 필드에 대한 정보 편집&quot; 섹션을 참조하십시오.
>

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **Single-select** 필드 형식을 선택합니다.

   ![단일 선택 필드 형식](assets/single-select-field-type.png)

1. **새 필드** 탭에 다음 정보를 추가하십시오.
   * **이름**: 테이블이나 레코드의 세부 정보 페이지에 표시되는 필드의 이름입니다. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.
   * **선택 항목**: 필드가 저장된 후 드롭다운 메뉴에서 선택할 수 있는 옵션입니다. 각 선택 항목의 이름에 숫자와 문자를 모두 사용할 수 있습니다.

1. 선택 항목을 추가하려면 **선택 항목 추가**&#x200B;를 클릭하십시오. 단일 선택 필드에 추가할 수 있는 선택 항목 수에는 제한이 없습니다.
1. (선택 사항) 각 선택 사항을 원하는 순서로 수동으로 끌어다 놓거나, 선택 사항을 알파벳 순서로 자동으로 나열하려면 **선택 사항 정렬 A-Z** 옵션을 선택합니다. <!--Add this if they added this functionality: You cannot edit this option after you save the field.-->
1. (선택 사항) 선택 사항을 제거하려면 그 오른쪽에 있는 **x** 아이콘을 클릭합니다.
1. 선택 항목의 왼쪽에 있는 색상 견본을 클릭하여 색상 선택기를 확장하고 각 옵션의 색상을 사용자 지정합니다.
1. 미리 정의된 색을 선택하려면 **색상 견본**&#x200B;을 클릭하세요.

   또는

   색 선택기나 16진수 코드를 사용하여 사용자 지정 색을 선택하려면 **사용자 지정**&#x200B;을 클릭하세요.

1. **기본 선택** 필드에서 기본적으로 이 필드에 표시할 선택을 선택합니다. 한 가지 선택만 할 수 있습니다. 사용자는 이 필드를 업데이트할 때 기본 선택을 제거할 수 있습니다.

1. 색상 상자 외부를 클릭하여 닫습니다.
1. Click **Create**.

   새 단일 선택 필드가 레코드 유형에 열로 추가되고 해당 값을 레코드와 연결할 수 있습니다.

1. (선택 사항) 테이블 보기의 필드 이름 위에 마우스를 놓고 필드 이름 오른쪽에 있는 드롭다운 메뉴를 클릭한 다음 **필드 편집**&#x200B;을 클릭합니다.
1. **값 표시** 설정을 켜서 각 선택 항목에 대한 값을 표시합니다. 값은 Workfront 데이터베이스에 나타나는 각 선택 항목의 이름입니다.

   >[!NOTE]
   >
   >* Workfront은 각 선택 항목에 고유한 값을 할당합니다.
   >
   >* 값은 소문자 형식의 선택 이름과 일치합니다. 여러 단어는 밑줄로 구분됩니다.
   >
   >* 값은 여러 필드 간에 반복될 수 있지만 한 필드에 대해 고유해야 합니다.
   >
   > ![값 표시 전환](assets/show-values-toggle-and-choices-with-values.png)

1. (선택 사항) API 호출 및 기타 통합에서 선택 값을 사용합니다.
1. **필드 액세스**&#x200B;를 업데이트하여 이 필드에 다른 사용자가 사용할 수 있는 권한을 나타냅니다.

### 일자 {#date}

날짜 필드를 사용하여 날짜 및 시간 형식으로 추가 정보를 캡처할 수 있습니다.

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **날짜** 필드 형식을 선택합니다.

   ![날짜 필드 형식](assets/date-field-type.png)


1. **새 필드** 탭에 다음 정보를 추가하십시오.

   * **이름**: 테이블이나 레코드 페이지에 표시되는 필드의 이름입니다. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.
   * **날짜 형식**: 이 필드에 표시할 날짜 형식의 형식입니다. <!--update this casing - submitted bug for it-->
   * 다음 형식 중에서 선택합니다.
     * **짧음**: 26/6/9
     * **Medium**: 2026년 6월 9일
     * **길이** 2026년 6월 9일
     * **시간 포함**: 타임스탬프를 포함하려면 이 옵션을 선택하십시오. 이 옵션은 기본적으로 선택되지 않습니다. 필드를 저장한 후에는 시간을 포함할 수 없습니다.

   * 다음 옵션 중에서 선택합니다.

     * **24시간**: 예: 18:00
     * **12시간**: 예: 오후 6:00
     * **모든 사용자에게 동일한 시간대 표시**, **표준 시간대 선택**: 사용자의 표준 시간대와 상관없이 필드를 보는 모든 사람에게 동일한 타임스탬프를 표시하려면 이 옵션을 선택하십시오. 선택한 시간대가 이 필드의 열 헤더에 추가됩니다.
   * **필드 액세스**: 이 필드에 다른 사용자가 사용할 수 있는 권한을 나타냅니다.

1. Click **Create**.

   새 날짜 필드는 레코드 유형에 열로 추가되고 해당 값은 레코드와 연결될 수 있습니다.

### 숫자 {#number}

숫자 필드 유형은 숫자 형식으로 정보를 캡처합니다.

>[!TIP]
>
>숫자 필드는 요청 양식 빌더에 한 줄 텍스트 필드 유형으로 표시됩니다.
>
>그러나 필드 형식은 유지되고 이러한 필드의 값은 요청이 제출된 후 레코드 유형 및 요청 세부 정보 페이지에서 숫자로 표시됩니다.
>자세한 내용은 [Adobe Workfront Planning에서 요청 양식 만들기 및 관리](/help/quicksilver/planning/requests/create-request-form.md)를 참조하십시오.


1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **숫자** 필드 형식을 선택합니다.

   ![숫자 필드 형식](assets/number-field-type.png)
1. **새 필드** 탭에 다음 정보를 추가하십시오.

   * **이름**: 테이블이나 레코드 페이지에 표시되는 필드의 이름입니다.
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.

   * <span class="preview">**모든 레코드에 대해 이 필드의 값을 고유하게 설정**: 이 형식의 모든 레코드에 대한 필드 값을 고유하게 설정하려면 이 설정을 활성화하십시오. 예를 들어 이 필드에 일련 번호와 같은 고유한 번호 식별자가 저장되어 있으면 이 번호는 각 레코드에 대해 고유해야 합니다. 필드를 글로벌 레코드 유형의 보조 레코드 공간에 가져오는 경우 필드 제한은 보조 작업 영역에도 적용됩니다. 하지만 동일한 작업 영역에 속하는 레코드에 대해서만 값이 제한됩니다. 레코드를 만들거나 편집할 때 중복 값은 경고와 함께 강조 표시됩니다. 이 경고는 레코드를 만들거나 편집하는 방법(수동으로, 가져오기, 요청 양식 사용 또는 Workfront MCP 서버 사용)에 관계없이 모든 레코드에 적용됩니다. </span>

   * **전체 자릿수**: 필드에 기록할 소수 자릿수입니다. 최대 6개의 소수 자리를 표시할 수 있습니다.
   * **음수 허용**: 이 필드에 음수를 허용하려면 이 옵션을 선택하십시오. 이 옵션은 기본적으로 선택되지 않습니다.
   * **필드 액세스**: 이 필드에 다른 사용자가 사용할 수 있는 권한을 나타냅니다.

   >[!NOTE]
   >
   >    음수 허용을 선택하고 음수 값이 필드가 첨부된 레코드에 저장되는 경우 향후 설정을 더 이상 선택 해제할 수 없습니다.

1. Click **Create**.

   새 숫자 필드는 레코드 종류에 열로 추가되며 해당 값을 레코드와 연결할 수 있습니다.

### 백분율 {#percentage}

백분율 필드 유형은 숫자 형식 다음에 백분율 기호가 있는 정보를 캡처합니다.

>[!TIP]
>
>백분율 필드는 요청 양식 빌더에 한 줄 텍스트 필드 유형으로 표시됩니다.
>
>그러나 필드 형식은 유지되고 이러한 필드의 값은 요청이 제출된 후 레코드 유형 및 요청 세부 정보 페이지에서 백분율로 표시됩니다.
>자세한 내용은 [Adobe Workfront Planning에서 요청 양식 만들기 및 관리](/help/quicksilver/planning/requests/create-request-form.md)를 참조하십시오.


1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **백분율** 필드 형식을 선택합니다.

   ![백분율 필드 형식](assets/percentage-field-type.png)

1. **새 필드** 탭에 다음 정보를 추가하십시오.
   * **이름**: 테이블이나 레코드 페이지에 표시되는 필드의 이름입니다.
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.
   * **전체 자릿수**: 필드에 기록할 소수 자릿수입니다. 최대 6개의 소수 자리를 표시할 수 있습니다.
   * **음수 허용**: 이 필드에 음수 백분율 값을 허용하려면 이 옵션을 선택하십시오. 이 옵션은 기본적으로 선택되지 않습니다.

     >[!NOTE]
     >
     >음수 허용을 선택하고 음수 값이 필드가 첨부된 레코드에 저장되는 경우 향후 설정을 더 이상 선택 해제할 수 없습니다.

   * **다음으로 표시**: 드롭다운 메뉴에서 백분율 값을 테이블 보기에 표시할 방법을 선택합니다. 다음 옵션 중에서 선택합니다.
     * **숫자**: 백분율 값이 숫자와 백분율 기호로 표시됩니다.
     * **막대**: 백분율 값이 백분율 숫자 옆에 막대로 표시됩니다. 막대의 채우기 색상은 백분율 값을 나타냅니다. 이것이 기본 선택입니다.
     * **원**: 백분율 값이 백분율 숫자 옆에 원의 윤곽선으로 표시됩니다. 원 윤곽선의 채우기 색상은 백분율 값을 나타냅니다.
   * **필드 액세스**: 이 필드에 다른 사용자가 사용할 수 있는 권한을 나타냅니다.

   >[!NOTE]
   >
   >* 다음으로 표시 필드에서 선택한 사항은 테이블 뷰에 표시되는 백분율 값에만 적용됩니다. 필드의 퍼센트 값은 숫자로 표시되고 그 뒤에 Workfront Planning의 다른 모든 곳에서 퍼센트 기호가 표시됩니다. 이는 다른 레코드의 테이블 보기에서 조회 필드로 표시되는 경우 백분율 유형 필드에도 적용됩니다.
   >* 나중에 필드를 편집할 때 선택 항목으로 표시를 변경할 수 있습니다.

1. Click **Create**.

   새 백분율 필드가 레코드 유형에 열로 추가되고 해당 값을 레코드와 연결할 수 있습니다.

### 통화 {#currency}

통화 필드 유형은 앞에 통화 기호가 있는 숫자 형식으로 정보를 캡처합니다.

>[!TIP]
>
>통화 필드는 요청 양식 빌더에 한 줄 텍스트 필드 유형으로 표시됩니다.
>
>그러나 필드 형식은 유지되고 이러한 필드의 값은 요청이 제출된 후 레코드 유형 및 요청 세부 정보 페이지에서 통화로 표시됩니다.
>자세한 내용은 [Adobe Workfront Planning에서 요청 양식 만들기 및 관리](/help/quicksilver/planning/requests/create-request-form.md)를 참조하십시오.

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **통화** 필드 형식을 선택합니다.

   ![통화 필드 형식](assets/currency-field-type.png)

1. **새 필드** 탭에 다음 정보를 추가하십시오.
   * **이름**: 테이블이나 레코드 페이지에 표시되는 필드의 이름입니다. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.
   * **통화**: 이 필드에 표시할 통화 유형입니다. ISO(International Organization of Standardization)에 따른 통화 목록입니다.
   * **전체 자릿수**: 필드에 기록할 소수 자릿수입니다. 최대 6개의 소수를 표시할 수 있습니다.

   <div class="preview">

   * **재무 데이터 액세스 형식**: 사용자가 이 필드를 보거나 편집하려면 액세스 수준에 있어야 하는 재무 데이터 액세스 형식에 대한 옵션을 선택하십시오. 다음 옵션 중에서 선택합니다.

     * **권한이 필요하지 않습니다**: 이 필드에 액세스하려면 재무 데이터에 액세스하지 않아도 됩니다.
     * **일반**: **일반 재무 보기**&#x200B;가 있으면 필드를 볼 수 있고 **일반 재무 편집**&#x200B;이 있으면 필드 값을 편집할 수 있습니다.
     * **청구**: **청구 요금 보기**&#x200B;가 있으면 필드를 볼 수 있고 **청구 요금 편집**&#x200B;이 있으면 필드 값을 편집할 수 있습니다.
     * **비용**: **비용 비율 보기**&#x200B;가 있으면 필드를 볼 수 있고 **비용 비율 편집**&#x200B;이 있으면 필드 값을 편집할 수 있습니다.

   </div>

   >[!NOTE]
   >
   ><span class="preview">통화 유형 필드에만 재무 데이터에 대한 권한이 필요합니다. 자세한 내용은 [재무 데이터에 대한 액세스 권한 부여](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-financial.md).</span>를 참조하십시오.


   * **음수 허용**: 이 필드에 음수 통화 값을 허용하려면 이 옵션을 선택하십시오. 이 옵션은 기본적으로 선택되지 않습니다.
   * **필드 액세스**: 이 필드에 다른 사용자가 사용할 수 있는 권한을 나타냅니다.

   >[!NOTE]
   >
   >    음수 허용을 선택하고 음수 값이 필드가 첨부된 레코드에 저장되는 경우 향후 설정을 더 이상 선택 해제할 수 없습니다.

1. Click **Create**.

   새 통화 필드가 레코드 유형에 열로 추가되고 해당 값을 레코드와 연결할 수 있습니다.

### 확인란

확인란 필드 유형을 사용하여 레코드에 단일 확인란 옵션을 추가할 수 있습니다. 이 필드를 사용하여 특정 레코드에 대한 특정 속성이나 상태를 표시할 수 있습니다. 예를 들어 각 레코드의 완료, 승인 또는 기타 모든 이진 속성을 추적하기 위한 플래그로 사용할 수 있습니다.

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **확인란** 필드 형식을 선택합니다.

   ![확인란 필드 유형](assets/checkbox-field-type.png)

1. **새 필드** 탭에 다음 정보를 추가하십시오.
   * **이름**: 테이블이나 레코드 페이지에 표시되는 필드의 이름입니다. <!--ensure they updated this; and update the screen shot: it used to be "Label"-->
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.
   * **필드 액세스**: 이 필드에 다른 사용자가 사용할 수 있는 권한을 나타냅니다.
1. Click **Create**.

   새 확인란 필드가 레코드 유형에 열로 추가되고 해당 값을 레코드와 연결할 수 있습니다.

### 공식

공식 필드는 레코드 유형의 다른 필드에 있는 기존 값과 기존 값을 계산하는 방법을 나타내는 함수를 사용하여 새 값을 생성합니다.

자세한 내용은 [수식 필드 개요](/help/quicksilver/planning/fields/formula-fields.md)를 참조하세요.

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **수식** 필드 형식을 선택합니다.

   ![식 목록이 있는 새 수식 필드](assets/new-formula-field-with-list-of-expressions.png)

1. **새 필드** 탭에 다음 정보를 추가하십시오.

   * **이름**: 새 필드의 이름을 입력하십시오.
   * **설명**: 새 필드에 대한 정보를 추가합니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.
   * **수식**: 식에 액세스하기 위해 문자를 하나 이상 입력한 다음 목록에 표시되면 선택합니다.
   * **필드 액세스**: 이 필드에 다른 사용자가 사용할 수 있는 권한을 나타냅니다.

1. 선택한 표현식을 클릭하여 정의를 표시하고 형식을 확인합니다.

   ![수식 설명](assets/description-of-formula-expression.png)

   지원되는 식에 대한 자세한 내용은 [수식 필드 개요](/help/quicksilver/planning/fields/formula-fields.md)를 참조하세요.


   >[!TIP]
   >
   >수식 필드를 편집하거나 만들 때 자체 또는 공유 필드에 순환 참조를 발생시킬 수 있는 경고 메시지가 표시됩니다. 자체 또는 해당 계산에서 참조되는 항목을 참조하는 공식 필드는 저장할 수 없습니다.


1. 필드 이름이 수식에서 참조되도록 Workfront Planning에 표시되는 대로 필드 이름을 추가합니다.

   >[!NOTE]
   >
   >* 수식에 다중 선택 유형 필드를 추가할 수 없습니다.
   >
   >
   >* Workfront Planning에서 볼 수 있듯이 수식에 포함하는 필드의 철자를 입력해야 합니다. Workfront 텍스트 모드 구문 및 와일드카드는 Workfront Planning 공식에서 지원되지 않습니다.
   >
   >* 현재 레코드 유형에서 최대 4개의 필드(및 개체)가 떨어진 필드를 참조할 수 있습니다. 예를 들어, 활동 레코드 유형(1)에 대한 공식 필드를 생성하고 활동이 Workfront 프로젝트(3)에 연결된 캠페인 레코드 유형(2)에 연결된 경우, 활동 레코드 유형에 대해 생성 중인 공식에서 프로젝트의 예산 필드(4)를 참조할 수 있습니다.
   >
   >![공식 예제 프로젝트 예산 4개 필드 제거됨 &#x200B;](assets/formula-example-project-budget-four-fields-removed.png)
   >

1. (선택 사항) **최대화**&#x200B;를 클릭하여 더 넓은 영역에서 수식 상자를 엽니다.

   수식 상자가 더 큰 창에서 열립니다.
1. (선택 사항 및 조건부) 더 큰 영역에서 수식 상자를 연 경우 **최소화**&#x200B;를 클릭하여 원래 수식 필드 상자로 돌아갑니다.

1. **형식** 필드에서 수식 유형 필드에 표시되는 결과의 형식을 식별하려면 다음 선택 항목 중에서 선택합니다.

   * **텍스트**: 수식 필드의 결과가 일반 텍스트로 표시됩니다.
   * **숫자**: 수식 필드의 결과가 숫자로 표시됩니다.
   * **백분율**: 수식 필드의 결과는 숫자와 백분율 기호로 표시됩니다.
   * **통화**: 수식 필드의 결과는 앞에 또는 뒤에 통화 기호가 있는 숫자로 표시됩니다.
   * **태그**: 수식 필드의 결과가 개체 이름이 있는 태그로 표시됩니다.

     >[!TIP]
     >
     >배열을 표시하는 필드에는 태그를 사용하는 것이 좋습니다. 이 경우 각 배열 멤버는 별도의 태그로 표시됩니다.

     ![선택한 태그가 강조 표시된 수식 필드 형식 목록](assets/formula-field-formats-list-with-tag-selected-highlighted.png)

   * **날짜**: 수식 필드의 결과가 날짜로 표시됩니다.

     결과의 표시 형식 미리 보기가 **형식** 필드 아래에 표시됩니다.

     >[!WARNING]
     >
     >공식의 결과가 선택한 형식과 일치하지 않으면 필드에 오류 메시지가 표시됩니다.

1. &#x200B;
   * **필드 액세스** 필드를 업데이트하여 이 필드에 다른 사용자가 사용할 수 있는 권한을 지정하십시오.

1. Click **Create**.

   새 수식 필드가 레코드 종류에 열로 추가되고 해당 값은 레코드와 연결될 수 있습니다.

### 사람

사람 필드 유형을 사용하여 레코드에 사용자를 추가할 수 있습니다. 이는 자동 완성 필드이며 Workfront 인스턴스에 이미 존재하는 사용자 <!--, roles, or teams-->만 추가할 수 있습니다.

>[!TIP]
>
>* 사람 필드에 사용자 이름을 추가하면 해당 사용자의 기본 작업 역할과 이메일도 필드에 표시됩니다. 사용자 이메일을 보려면 액세스 수준의 사용자 개체에 대해 연락처 정보 보기 설정을 활성화해야 합니다.
>
>* Adobe Admin Console에 추가된 사용자만 사람 필드에 표시됩니다. Workfront 사용자는 사람 필드에 추가하려고 할 때 표시되지 않습니다.
>
>* 사람 필드는 요청 양식 빌더에 참조(또는 연결) 필드 유형으로 표시됩니다.
>
>자세한 내용은 [Adobe Workfront Planning에서 요청 양식 만들기 및 관리](/help/quicksilver/planning/requests/create-request-form.md)를 참조하십시오.

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **사람** 필드 형식을 선택합니다.

   ![사람 필드 형식](assets/people-field-type.png)

1. **새 필드** 탭에 다음 정보를 추가하십시오.
   * **이름**: 테이블이나 레코드 페이지에 표시되는 필드의 이름입니다.
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.
   * **여러 값 허용**: 사용자가 이 필드에 두 명 이상의 사용자를 추가할 수 있도록 하려면 이 옵션을 선택하십시오. 이 옵션은 기본적으로 선택되지 않습니다.

   >[!NOTE]
   >
   >    여러 값 허용을 선택하고 필드가 첨부된 레코드에 여러 사용자가 저장되는 경우 이 필드를 편집할 때 나중에 설정을 선택 해제할 수 없습니다.

1. **기본 사용자** 또는 **기본 사용자** 필드에서 기본적으로 이 필드에 표시할 사용자를 선택합니다.

   **여러 값 허용** 설정도 선택한 경우 두 명 이상의 사용자를 선택할 수 있습니다.

   사용자는 이 필드를 업데이트할 때 기본 사용자를 제거할 수 있습니다.

   >[!TIP]
   >
   >이 설정에서 기본 사용자로 선택된 사용자를 비활성화하면 사용자의 이름이 기본값으로 유지됩니다. 비활성화된 사용자는 필드 값에서 제거되지 않으며 다른 사용자에게는 비활성화된 사용자가 표시되지 않습니다.

1. **필드 액세스** 필드를 업데이트하여 이 필드에 다른 사용자가 사용할 수 있는 권한을 지정하십시오.

1. Click **Create**.

   새 사람 유형 필드가 레코드 유형에 열로 추가되고 해당 값이 레코드와 연결될 수 있습니다.

### 생성한 사람

작성자 필드 유형을 사용하여 레코드를 만든 사용자를 레코드에 추가할 수 있습니다. 이 필드는 읽기 전용이며 레코드를 만들 때 로그인한 사용자의 이름으로 자동으로 채워집니다.

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **작성자** 필드 형식을 선택합니다.

   ![필드 유형별로 생성됨](assets/created-by-field-type.png)

1. **새 필드** 탭에 다음 정보를 추가하십시오.

   * **이름**: 테이블이나 레코드 페이지에 표시되는 필드의 이름입니다. <!--this might change and they might prepopulate it with "Created by"-->
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.

1. Click **Create**.

   새 작성자 유형 필드가 레코드 유형에 열로 추가되고 해당 값은 각 레코드를 만든 사용자의 이름으로 미리 채워집니다.


### 생성 일자

만든 날짜 필드 유형을 사용하여 레코드를 만든 날짜를 레코드에 추가할 수 있습니다. 이 필드는 읽기 전용이며 레코드를 만들 때 자동으로 날짜(및 시간 선택 사항)로 채워집니다.

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **만든 날짜** 필드 형식을 선택합니다.

   ![만든 날짜 필드 형식](assets/created-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. **새 필드** 탭에 다음 정보를 추가하십시오.

   * **이름**: 테이블이나 레코드 페이지에 표시되는 필드의 이름입니다. <!--this might change and they might prepopulate it with "Created date"-->
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.
   * **날짜 형식**: 다음 형식 중에서 선택하십시오.

     * **로케일**: 브라우저의 로케일과 일치합니다.
     * **표준**: 2023년 5월 16일
     * **길이**: 2023년 5월 16일
     * **유럽어**: 2023/16/05
     * **ISO**: 2023-05-16
   * **시간 포함**: 타임스탬프를 포함하려면 이 옵션을 선택하십시오. 이 옵션은 기본적으로 선택되지 않습니다. 필드를 저장한 후에는 시간을 포함할 수 없습니다.

     다음 옵션 중에서 선택합니다.

     * **24시간**: 예: 18:00
     * **12시간**: 예: 오후 6:00

1. Click **Create**.

   새로 만든 날짜 유형 필드가 레코드 유형에 열로 추가되고 해당 값은 레코드가 생성된 날짜(또는 날짜 및 시간)로 미리 채워집니다.

### 마지막 수정자

마지막 수정자 필드 유형을 사용하여 레코드를 마지막으로 수정한 사용자를 레코드에 추가할 수 있습니다. 이 필드는 읽기 전용이며 레코드를 마지막으로 업데이트할 때 로그인한 사용자의 이름으로 자동으로 채워집니다.

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **마지막으로 수정한 사람** 필드 형식을 선택합니다.

   ![마지막으로 수정한 사람 필드 형식](assets/last-modified-by-field-type.png)

1. **새 필드** 탭에 다음 정보를 추가하십시오.

   * **이름**: 테이블이나 레코드 페이지에 표시되는 필드의 이름입니다. <!--this might change and they might prepopulate it with "Created by"-->
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.

1. Click **Create**.

   새 마지막 수정 기준 유형 필드가 레코드 유형에 열로 추가되고 해당 값은 각 레코드를 마지막으로 수정한 사용자의 이름으로 미리 채워집니다.

### 마지막 수정일

마지막으로 수정한 날짜 필드 유형을 사용하여 레코드를 마지막으로 수정한 날짜를 레코드에 추가할 수 있습니다. 이 필드는 읽기 전용이며 레코드를 마지막으로 수정한 날짜(및 시간 선택 사항)로 자동으로 채워집니다.

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **만든 날짜** 필드 형식을 선택합니다.

   ![마지막으로 수정한 날짜 필드 형식](assets/last-modified-date-field-type.png)

   <!--check the image above - added bug fix for UI text changes-->

1. **새 필드** 탭에 다음 정보를 추가하십시오.

   * **이름**: 테이블이나 레코드 페이지에 표시되는 필드의 이름입니다. <!--this might change and they might prepopulate it with "Created date"-->
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.
   * **날짜 형식**: 다음 형식 중에서 선택하십시오.

     * **로케일**: 브라우저의 로케일과 일치합니다.
     * **표준**: 2023년 5월 16일
     * **길이**: 2023년 5월 16일
     * **유럽어**: 2023/16/05
     * **ISO**: 2023-05-16
   * **시간 포함**: 타임스탬프를 포함하려면 이 옵션을 선택하십시오. 이 옵션은 기본적으로 선택되지 않습니다. 필드를 저장한 후에는 시간을 포함할 수 없습니다.

     다음 옵션 중에서 선택합니다.

     * **24시간**: 예: 18:00
     * **12시간**: 예: 오후 6:00

1. Click **Create**.

   새 마지막 수정 날짜 유형 필드가 레코드 유형에 열로 추가되고 해당 값은 레코드가 마지막으로 수정된 날짜(또는 날짜 및 시간)로 미리 채워집니다.
<!--

### Approved date

You can use the Approved date field type to add the date when a request was approved and it resulted in the creation of the record. This is a read-only field, and it automatically populates with the date (and optionally with the time) when the request was approved by the last approver. In this case, the approval date should coincide with the date the record was created. 

>[!TIP]
>
>The Approved date field populates with information only for records that were created by submitting a request form associated with approvers. 
>
>If the form is associated with more than one approver, only the date of the last approval decision is recorded in the Approved date field.

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.
 
   ![Approved date field type](assets/approved-date-field-type.png)

   1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Date Format**: Select from the following formats:

        * **Locale**: Matches the locale of your browser.
        * **Standard**: 05/16/2023
        * **Long**: May 16, 2023
        * **European**: 16/05/2023
        * **ISO**: 2023-05-16
     
     * **Include time**: Select this option if you want to include a time stamp. This is unselected by default. You cannot include a time after you save the field.  
    
        Select from the following options:
        
        * **24hr**: For example: 18:00
        * **12hr**: For example: 6:00 PM 
    
1. Click **Create**.

    The new Approved date-type field is added as a column to the record type and its values are prefilled with the date (or date and time) when the record request was approved, if the record was created by submitting a request associated with approvers. 

### Approved by

You can use the Approved by field type to add the user who last approved the request to create a record. This is a read-only field, and it automatically populates with the name of the user who approved the request to create the record.

>[!TIP]
>
>The Approved by field populates with information only for records that were created by submitting a request form associated with approvers.
>
>If the form is associated with more than one approver, the name of all approvers are recorded in the Approved date field, separated by commas.
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Approved by** field type.
 
   ![Approved by field type](assets/approved-by-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
    
1. Click **Create**.

    The new Approved by-type field is added as a column to the record type and its values are prefilled with the name of the user who last modified each record.  

-->

## 레코드 ID

레코드 ID 필드 유형을 사용하여 각 레코드에 대한 시스템에서 생성한 읽기 전용 식별자를 표시할 수 있습니다.

레코드 ID 필드가 만들어지면 영숫자 값으로 자동 채워집니다. 공식 필드 및 API 통합에서 사용하여 각 레코드를 고유하게 식별할 수 있습니다.

레코드 ID 필드의 값은 수동으로 수정할 수 없습니다.

1. 이 문서의 [처음부터 필드 만들기](#create-fields-from-scratch) 섹션에 설명된 대로 필드 만들기를 시작한 다음 **레코드 ID** 필드 형식을 선택합니다.

   ![레코드 ID 필드 형식](assets/record-id-field-type.png)

1. **새 필드** 탭에 다음 정보를 추가하십시오.

   * **이름**: 테이블이나 레코드 페이지에 표시되는 필드의 이름입니다.
   * **설명**: 필드에 대한 추가 정보입니다. 테이블의 필드 열을 마우스로 가리키거나 레코드의 세부 정보 페이지에서 필드 이름 옆에 있는 정보 아이콘을 클릭하면 필드에 대한 설명이 표시됩니다.

1. Click **Create**.

   새 레코드 ID 유형 필드가 레코드 유형에 열로 추가되고 해당 값은 영숫자 값으로 미리 채워집니다.

<!--
<div class="preview">

## Document

You can use the Document field type to store and attach documents to records. 

(************add something about the limits - how many documents, what kind/ format are allowed*************)
 
1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Document** field type.
 
(************add screen shot************ )

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. 
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.
     * **Field access**: Indicate the permissions you want other users to have to this field.
    
1. Click **Create**.

    The new Record ID-type field is added as a column to the record type and its values are prefilled with an alpha-numeric value. 

</div>
-->
<!--

## Object field type

You can use the Object field type when you need to store several fields that might include several pieces of information. For example, you can store the source, code, error message, or details of an object in one field. In this case, instead of having several separate single-line text fields for that, you can use an Object field to store all information in one place. 

For example, when using an Object-type field, you can store the following type of information: 

```
"{
""source"": ""string"",
""code"": ""string"",
""subCode"": ""string"",
""message"": ""string"",
""details"": ""string""
}"

```

You can also store an array of values in one field and you would rather rely on user input for each element of the array, instead of using a multi-select field type for the same purpose. For example, you can store information in the following format: 

`["EMEA", "APAC"] `

Consider the following when using Object-type fields:

* In addition to strings and arrays, you can store other value formats like HTML.
* There is no format validation for this field. 
* Object-type fields have a limit of 10,000 characters.

Create an Object field: 

1. Start creating a field as described in the section [Create fields from scratch](#create-fields-from-scratch) in this article, then select the **Created date** field type.

    ![Object field type](assets/object-field-type.png)

1. Add the following information in the **New field** tab:

     * **Name**: The name of the field, as it will appear in a table or the record page. (***********this might change and they might prepopulate it with "Created date"********)
     * **Description**: Additional information about the field. The description of a field displays when you hover over the field's column in a table, or when you click the information icon next to the field name in the record's details page.

1. Click **Create**.

    The new Object-type field is added as a column to the record type.

-->




