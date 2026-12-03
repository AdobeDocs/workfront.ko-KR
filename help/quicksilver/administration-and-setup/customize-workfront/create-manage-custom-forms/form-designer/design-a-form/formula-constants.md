---
title: 수식 상수 만들기 및 사용
user-type: administrator
product-area: system-administration
navigation-topic: create-and-manage-custom-forms
description: 공식 상수는 계산된 필드에서 참조할 수 있는 전역적으로 정의되고 재사용 가능한 표현식입니다.
author: Becky
feature: System Setup and Administration, Custom Forms
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: a4641e0761e653ccc6925b4511336386dfadad64
workflow-type: tm+mt
source-wordcount: '716'
ht-degree: 3%
---
# 수식 상수 만들기 및 사용

{{preview-fast-release-general}}

<!-- BECKY CHECK ME: Confirm the preview/fast-release tag and release timing. -->

공식 상수는 Adobe Workfront의 계산된 필드에서 참조할 수 있는 전역적으로 정의되고 재사용 가능한 표현식입니다.

계산된 필드와 마찬가지로 공식 상수에는 세 가지 구성 요소가 있습니다.

* **이름:** 상수를 만든 후에는 변경할 수 없는 고유 식별자입니다.
* **식:** 올바른 수식입니다.
* **설명:**(선택 사항) 수식 상수의 목적입니다.

특정 사용자 정의 양식 내에 표현식이 정의된 계산된 필드와 달리 수식 상수는 전체적으로 정의됩니다. 계산 논리를 복제하지 않고 여러 사용자 정의 양식에서 동일한 표현식을 재사용할 수 있습니다.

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
  <tr> 
   <td>액세스 수준 구성</td> 
   <td> <p>사용자 정의 양식에 대한 관리 액세스</p> </td> 
  </tr>  
 </tbody> 
</table>

<!-- BECKY CHECK ME: Access requirements copied from the calculated fields article. Confirm they apply to formula constants. -->

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 공식 상수 만들기

{{step-1-to-setup}}

1. 왼쪽 패널에서 **사용자 지정 Forms**&#x200B;을 클릭한 다음 **수식 상수**&#x200B;를 클릭합니다.

   공식 상수 페이지에는 기존 공식 상수의 목록이 표시됩니다.

1. **새 수식 상수**&#x200B;를 클릭합니다.
1. 공식 상수에 대한 고유한 이름을 입력합니다.

   공식 상수를 저장한 후에는 이름을 변경할 수 없습니다.
1. 올바른 표현식을 입력하십시오.
1. (선택 사항) 설명을 입력합니다.
1. **저장**&#x200B;을 클릭합니다.

<!-- BECKY CHECK ME: Confirm the navigation path (Setup > Custom Forms > Formula constants) and the button labels. -->

>[!INFO]
>
>**예:** 다음 수식 상수는 프로젝트의 계획된 시작 날짜와 사용자 지정 릴리스 날짜 사이의 일수를 계산합니다.
>
><table style="table-layout:auto">
>&gt; <col>
>&gt; <col>
>&gt; <tbody>
>&gt;  <tr><td role="rowheader">이름</td><td>DaysUntilRelease</td></tr>
>&gt;  <tr><td role="rowheader">표현식</td><td><code>DATEDIFF({DE:releaseDate}, {plannedStartDate})</code></td></tr>
>&gt;  <tr><td role="rowheader">설명</td><td>계획된 시작 일자와 릴리스 일자 사이의 일수를 계산합니다.</td></tr>
>&gt; </tbody>
>&gt;</table>
>
>이 식은 네이티브 필드(`plannedStartDate`)와 사용자 지정 필드(`releaseDate`)를 결합합니다.

<!-- BECKY CHECK ME: Confirm the DATEDIFF argument order and that the result is the number of days. -->

## 계산된 필드에서 공식 상수 사용

1. 사용자 정의 양식을 엽니다.
1. 계산된 필드를 선택합니다.
1. 계산 편집기를 열려면 **최대화**&#x200B;를 클릭하십시오.
1. 편집기 오른쪽에서 **수식 상수** 섹션을 찾습니다.
1. 공식 상수를 클릭하여 표현식에 삽입하거나 표현식 편집기에서 직접 참조를 입력합니다.

수식 상수 참조에서는 `{DE:fieldName}` 구문을 사용하는 사용자 지정 필드 참조와 유사한 `{CONST:constantName}` 구문을 사용합니다.

<!-- BECKY CHECK ME: Confirm the "Formula constants" section name and its location in the calculation editor. -->

>[!INFO]
>
>**예:** DaysUntilRelease 수식 상수를 참조하려면 `{CONST:DaysUntilRelease}`을(를) 입력하십시오.
>
>수식 상수를 다른 함수, 필드 및 연산자와 결합할 수도 있습니다. 예를 들어 다음 표현식은 릴리스까지 남은 일 수가 30일을 초과하는지 확인합니다.
>
>`IF({CONST:DaysUntilRelease} > 30, "Extended", "Standard")`

계산된 필드에 대한 자세한 내용은 [양식에 계산된 필드 추가](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/add-a-calculated-field.md)를 참조하십시오.

## 수식 상수에서 기본 및 사용자 지정 필드 사용

계산된 필드는 해당 사용자 정의 양식의 오브젝트 유형과 연결되므로 해당 표현식은 해당 오브젝트 유형에서 지원하는 필드만 참조할 수 있습니다. 예를 들어 사용자 정의 양식의 계산된 필드에서 네이티브 필드 `{firstName}`을(를) 사용할 수 있지만 프로젝트 사용자 정의 양식에서는 사용할 수 없습니다.

수식 상수는 특정 개체 유형과 연결되어 있지 않습니다. 필드를 정의할 때 시스템의 모든 네이티브 또는 사용자 지정 필드를 참조할 수 있습니다.

표현식에서 공식 상수를 사용할 때는 객체 유형 제한이 계속 적용됩니다. 예를 들어 FullName이라는 수식 상수에는 다음 식이 있습니다.

`CONCAT({firstName}, " ", {lastName})`

사용자 정의 양식의 계산된 필드에서 이 상수를 사용할 수 있습니다. 프로젝트 개체 유형이 참조된 필드를 지원하지 않으므로 프로젝트 사용자 정의 양식에서 이 필드를 사용할 수 없습니다.

공식 상수를 전체적으로 정의해도 객체 유형 제한이 재정의되지 않습니다.

## 수식 상수 중첩

수식 상수는 다른 수식 상수를 참조할 수 있습니다. 이렇게 하면 복잡한 계산을 더 작고 재사용 가능한 표현식으로 나눌 수 있습니다.

>[!INFO]
>
>**예:** ReleaseDurationInWeeks 수식 상수는 DaysUntilRelease 수식 상수를 참조하여 기간을 주 단위로 계산합니다.
>
>이름: `ReleaseDurationInWeeks`
>
>식: `{CONST:DaysUntilRelease} / 7`

## 공식 상수 편집

공식 상수를 생성한 후에는 공식 상수의 이름을 변경할 수 없습니다. 표현식을 업데이트할 수 있습니다.

공식 상수를 편집하면 편집 대화 상자에 계산된 필드 표현식에서 이 상수를 참조하는 사용자 정의 양식이 나열됩니다.

변경 내용을 저장할 때 **기존 계산에 적용** 확인란은 기존 계산된 필드 값이 업데이트된 식으로 다시 계산되는지 여부를 제어합니다.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">선택됨</td> 
   <td>저장한 후 영향을 받는 사용자 정의 양식이 첨부된 모든 기존 오브젝트에 대한 계산이 다시 계산됩니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">선택되지 않음</td> 
   <td>저장할 때 기존의 계산된 필드 값은 변경되지 않습니다. 후속 계산에서는 업데이트된 표현식을 사용합니다.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether formula constants can be deleted, and whether recalculation on many objects is delayed. -->

## 공식 상수 제한 사항

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">이름 고유성</td> 
   <td>각 공식 상수는 고유한 이름을 가져야 합니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">이름 수정</td> 
   <td>상수를 생성한 후에는 이름을 변경할 수 없습니다.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">계산된 표현식당 상수</td> 
   <td>최대 100개.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">중첩 상수 깊이</td> 
   <td>최대 10개 수준.</td> 
  </tr> 
  <tr> 
   <td role="rowheader">오브젝트 유형 호환성</td> 
   <td>참조된 모든 필드는 상수를 사용하는 개체 유형에 의해 지원되어야 합니다.</td> 
  </tr> 
 </tbody> 
</table>

<!-- BECKY CHECK ME: Confirm whether the 100-constant maximum counts nested constants. -->
