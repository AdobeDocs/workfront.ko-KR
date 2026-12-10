---
title: Adobe Workfront Planning을 위한 사용자 정의 분기 구성
description: 시스템 수준 달력에서 사용자 정의 분기, 주, 이벤트 및 휴일을 구성하여 Planning 타임라인 보기에서 사용할 수 있도록 할 수 있습니다.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
autotag-review: '2026-12-09T17:05:24.237Z'
TQID: 'https://experienceleague.adobe.com/JIJ8wKReXCs81KDTSOSZfxl-9ZR-VH1GWYq4rrG-Pf8'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ea962a3458b52b2bd7f18f5922930b4929dd9440
workflow-type: tm+mt
source-wordcount: '1495'
ht-degree: 2%
---
<!--add to TOC-->
<!--add to miniTOC-->

# Adobe Workfront Planning에 대한 사용자 정의 분기 구성

<!--at Production release - change the title to: Configure Dates and events for Adobe Workfront Planning-->

{{planning-important-intro}}

<span class="preview">이 페이지에서 강조 표시된 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다. 미리보기에 릴리스된 후 빠른 릴리스를 활성화한 고객을 위해 프로덕션 환경에서도 매월 동일한 기능을 사용할 수 있습니다. </span>

<span class="preview">빠른 릴리스에 대한 자세한 내용은 [조직의 빠른 릴리스 사용 또는 사용 안 함](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)을 참조하세요. </span>


Workfront 관리자는 조직의 사용자 정의 분기를 구성할 때 Adobe Workfront Planning에 대한 사용자 정의 이벤트 달력을 만들 수 있습니다.

회사에서 구매한 제품에 따라 Workfront 설정 영역에서 다음 분기 수를 구성할 수 있습니다.

* Workfront만 구입한 고객은 Adobe Workfront 시스템에 대해 최대 8개의 사용자 정의 분기를 구성할 수 있습니다.

* Workfront 및 Workfront Planning을 구매한 고객은 Planning에서도 사용할 수 있는 Workfront 시스템에 대해 최대 100분기를 구성할 수 있습니다.

* Workfront 및 Workfront Planning을 구매한 고객은 각 사용자 정의 분기에 대해 사용자 정의 주를 구성할 수 있습니다. 사용자 정의 주는 Planning 타임라인 보기에 표시됩니다.

사용자 지정 이벤트 달력에 다음을 포함할 수 있습니다.

* 사용자 정의 분기 및 주
* <span class="preview">해당 지역의 공휴일</span>
* <span class="preview">사용자 지정 이벤트</span>

이러한 이벤트가 설정되면 조직의 모든 사용자가 해당 뷰의 설정 영역에서 활성화된 경우 타임라인 보기에서 이러한 이벤트를 보게 됩니다.

자세한 내용은 [타임라인 보기 관리](/help/quicksilver/planning/views/manage-the-timeline-view.md)를 참조하십시오.

이 기능은 Workfront 및 기타 MCP 도구용 Coworker에서도 사용할 수 있습니다.

>[!IMPORTANT]
>
>이 문서에서는 회사에서 워크플로 패키지 외에 Workfront Planning 패키지를 구매할 때 사용자 정의 분기, 주, 날짜 및 이벤트를 구성하는 방법에 대해 설명합니다. 여기에 설명된 기능은 Planning 패키지가 없는 별도의 패키지로 구입한 경우 Workfront에서 사용할 수 없습니다.
>
>조직에서 Planning 패키지를 구매하지 않은 경우 Workfront Planning에 대한 사용자 정의 분기 구성에 대한 자세한 내용은 [사용자 정의 분기 활성화](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)를 참조하십시오.


## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] 패키지</td> 
   <td><p>Any</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] 패키지</td> 
   <td><p>Workfront 패키지 이외의 모든 Planning 패키지 또는 독립형 제품으로 구입할 경우 모든 Planning 패키지</p></td> 
  </tr>
  <tr> 
   <td>[!DNL Adobe Workfront] 라이센스</td> 
   <td><p>워크플로우 패키지를 구입한 경우 [!UICONTROL Workflow Standard]</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront Planning] 라이센스</td> 
   <td><p>[!UICONTROL Planning Standard]</p>
       <p></p></td>
  </tr> 
  <tr> 
   <td>액세스 수준 구성</td> 
   <td>[!UICONTROL 시스템 관리자]</td> 
  </tr> 
 </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## Workfront Planning에 대한 사용자 정의 분기, 날짜 및 이벤트 구성

<!--title might change at production??-->

액세스하는 환경에 따라 사용자 정의 분기, 날짜 및 이벤트를 구성하는 것이 다릅니다.

### 프로덕션 환경에서 Workfront Planning의 사용자 정의 분기 설정

{{step-1-to-setup}}

1. **[!UICONTROL 사용자 지정 분기]**&#x200B;를 클릭합니다.

1. **[!UICONTROL 사용자 정의 영역 사용]**&#x200B;을 선택합니다.

1. 사용자 정의 분기의 이름을 입력합니다. 예를 들어 &quot;2021년 1분기 회계&quot;
1. 사용자 정의 분기의 시작 및 종료 날짜를 선택합니다.

1. (선택 사항) **새 사용자 지정 주 시퀀스 시작** 옵션을 선택합니다.

   이 옵션을 선택하면 이 옵션은 계획 타임라인 보기에서 사용자 정의 분기의 시작을 분기의 첫 번째 사용자 정의 주의 시작으로 설정합니다.
1. (선택 사항) **사용자 지정 주 레이블 형식** 영역에서 사용자 지정 주 레이블에 대한 **형식**&#x200B;을(를) 선택합니다. 다음 선택 사항 중 하나를 선택합니다.

   * **W1, W2, W3 ...** . 기본 형식입니다.
   * **FW1, FW2, FW3...**
   * **주1, 주2, 주3, ...**
   * **사용자 지정**

1. (조건부) **형식** 필드에 대해 **사용자 지정**&#x200B;을(를) 선택한 경우 **사용자 지정 레이블**&#x200B;을(를) 입력하여 사용자 지정 주를 식별하십시오.

   사용자 정의 주가 Planning 타임라인 보기에 표시됩니다.

   >[!TIP]
   >
   >사용자 지정 레이블을 추가할 때 최대 100자를 입력할 수 있습니다.
   >
   >첫 번째 주의 이름을 표시할 수 있으며 다음 주는 같은 레이블을 사용하고 그 뒤에 순차적 번호를 사용합니다.
   >
   >예를 들어 &quot;회계 주&quot;의 **사용자 지정 레이블**&#x200B;은 &quot;회계 주 1, 회계 주 2, 회계 주 3 ...&quot;의 레이블을 추가합니다. 를 시퀀스 내 나머지 주에 연결합니다.

1. (선택 사항) 시스템에 사용자 정의 영역을 추가하려면 **[!UICONTROL 사용자 정의 영역 추가]**&#x200B;를 클릭합니다.

1. (선택 사항 및 조건부) Workfront Planning에서 사용자 정의 분기 및 주를 보려면 레코드 유형 페이지로 이동하여 타임라인 보기를 엽니다. 보기에는 새 사용자 정의 분기 및 주가 표시됩니다.

   >[!TIP]
   >
   >구성만 한 경우 페이지를 새로 고쳐야 할 수 있습니다.


   자세한 내용은 [타임라인 보기 관리](/help/quicksilver/planning/views/manage-the-timeline-view.md)를 참조하십시오.

   >[!IMPORTANT]
   >
   > 분기 간에 간격이 있거나 겹치는 경우 사용자 정의 분기를 저장할 수 없습니다.
   >![겹침 경고가 있는 사용자 지정 분기](assets/custom-quarters-with-overlap-warning-red-outline.png)

   <!--
    1. (Optional and conditional) If your company purchased only [!DNL Workfront], without [!DNL Workfront Planning], create a reporting element that refers to the fiscal quarters.
    **Example:** Create a filter for a [!UICONTROL project] list and include the Planned Completion Date of a project referencing the custom quarters.
    ![Project filter with custom quarters](assets/example-of-project-filter-with-custom-quarters.png)
    The references to "This Quarter", "Next Quarter", and "Last Quarter" are replaced with new references to the custom quarters.
    For information about reporting elements, see [Reporting elements: filters, views, and groupings](../../../reports-and-dashboards/reports/reporting-elements/reporting-elements-filters-views-groupings.md).
    For information about creating filters, see [Create or edit filters in [!DNL Adobe Workfront]](../../../reports-and-dashboards/reports/reporting-elements/create-filters.md).
    -->

1. (선택 사항) 레코드 유형 페이지로 이동하여 타임라인 보기를 엽니다. 보기에 새 사용자 정의 분기가 표시됩니다.

   자세한 내용은 [타임라인 보기 관리](/help/quicksilver/planning/views/manage-the-timeline-view.md)를 참조하십시오.

   Workfront에서 사용자 정의 영역을 보는 방법에 대한 자세한 내용은 [사용자 정의 영역 활성화](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)를 참조하십시오.

<div class="preview">

### 미리보기 환경에서 Workfront Planning에 대한 사용자 정의 분기 설정

사용자 정의 분기 및 주 외에도 사용자 정의 이벤트 및 휴일을 Planning 타임라인 보기에 추가할 수 있습니다.

{{step-1-to-setup}}

1. **[!UICONTROL 날짜 및 이벤트]**&#x200B;를 클릭합니다.
1. 다음 중 하나를 클릭하고 다음 섹션의 단계를 따릅니다.

   * [사용자 정의 분기](#configure-custom-quarters)
   * [지역 공휴일](#configure-regional-holidays)
   * [사용자 정의 이벤트](#configure-custom-events)

#### 사용자 정의 영역 구성

1. 위에서 설명한 대로 **날짜 및 이벤트** 구성을 시작한 다음 **사용자 지정 분기**&#x200B;를 클릭합니다.

   ![Planning용 사용자 정의 분기](assets/custom-quarters-in-setup-dates-and-times-for-planning.png)

1. 사용자 정의 분기의 이름을 입력합니다. 예를 들어 &quot;2021년 1분기 회계&quot;
1. 사용자 정의 분기의 시작 및 종료 날짜를 선택합니다.

1. (선택 사항) **새 사용자 지정 주 시퀀스 시작** 옵션을 선택합니다.

   이 옵션을 선택하면 이 옵션은 계획 타임라인 보기에서 사용자 정의 분기의 시작을 분기의 첫 번째 사용자 정의 주의 시작으로 설정합니다.
1. (선택 사항) **사용자 지정 주 레이블 형식** 영역에서 사용자 지정 주 레이블에 대한 **형식**&#x200B;을(를) 선택합니다. 다음 선택 사항 중 하나를 선택합니다.

   * **W1, W2, W3 ...** . 기본 형식입니다.
   * **FW1, FW2, FW3...**
   * **주1, 주2, 주3, ...**
   * **사용자 지정**

1. (조건부) **형식** 필드에 대해 **사용자 지정**&#x200B;을(를) 선택한 경우 **사용자 지정 레이블**&#x200B;을(를) 입력하여 사용자 지정 주를 식별하십시오.

   사용자 정의 주가 Planning 타임라인 보기에 표시됩니다.

   >[!TIP]
   >
   >사용자 지정 레이블을 추가할 때 최대 100자를 입력할 수 있습니다.
   >
   >첫 번째 주의 이름을 표시할 수 있으며 다음 주는 같은 레이블을 사용하고 그 뒤에 순차적 번호를 사용합니다.
   >
   >예를 들어 &quot;회계 주&quot;의 **사용자 지정 레이블**&#x200B;은 &quot;회계 주 1, 회계 주 2, 회계 주 3 ...&quot;의 레이블을 추가합니다. 를 시퀀스 내 나머지 주에 연결합니다.

1. (선택 사항) 시스템에 사용자 정의 영역을 추가하려면 **[!UICONTROL 사용자 정의 영역 추가]**&#x200B;를 클릭합니다.

   >[!IMPORTANT]
   >
   > 회사에서 [!DNL Workfront Planning]을(를) 구입한 경우 분기 간에 차이가 있거나 중복되는 경우 사용자 정의 분기를 저장할 수 없습니다.
   >![겹침 경고가 있는 사용자 지정 분기](assets/custom-quarters-with-overlap-warning-red-outline.png)
   >[!DNL Workfront]명의 고객에게만 분기 간 간격 및 중복이 허용됩니다.

1. (선택 사항 및 조건부) Workfront Planning에서 사용자 정의 분기 및 주를 보려면 레코드 유형 페이지로 이동하여 타임라인 보기를 엽니다. 보기에는 새 사용자 정의 분기 및 주가 표시됩니다.

   자세한 내용은 [타임라인 보기 관리](/help/quicksilver/planning/views/manage-the-timeline-view.md)를 참조하십시오.

   Workfront에서 사용자 정의 영역을 보는 방법에 대한 자세한 내용은 [사용자 정의 영역 활성화](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)를 참조하십시오.


#### 지역 공휴일 구성

1. 위에서 설명한 대로 **날짜 및 이벤트** 구성을 시작한 다음 **국가별 휴일**&#x200B;을 클릭합니다.

   ![설정의 지역 휴일](assets/regional-holidays-in-setup.png)

1. **선택하지 않은 캘린더** 검색 상자에 국가 이름을 입력한 다음 + 아이콘을 클릭하여 **선택한 캘린더** 목록에 추가하거나 개별 휴일을 선택하여 캘린더에 추가하십시오.

   오른쪽 달력 미리 보기에서 선택한 달력과 연관된 휴일이 표시됩니다.

   Workfront은 사용 가능한 달력을 구성하며 편집할 수 없습니다.
1. (선택 사항) 선택한 달력 중 하나를 확장하고 포함하지 않을 휴일을 선택 취소합니다.

   캘린더가 자동으로 저장됩니다.

1. **기본 메뉴** > **계획** > 작업 공간 > 레코드 유형 > 타임라인 보기로 이동하여 타임라인 보기의 맨 위에서 **휴일 및 이벤트** 섹션을 봅니다. 보기의 **설정**&#x200B;에 이 섹션을 표시하도록 선택해야 합니다.

   자세한 내용은 [타임라인 보기 관리](/help/quicksilver/planning/views/manage-the-timeline-view.md)를 참조하십시오.

#### 사용자 지정 이벤트 구성

1. 위에서 설명한 대로 **날짜 및 이벤트** 구성을 시작한 다음 **사용자 지정 이벤트**&#x200B;를 클릭합니다.

   ![설치 프로그램의 사용자 지정 이벤트](assets/custom-events-in-setup.png)

1. 다음 중 하나를 수행하십시오.

   * 기본 **사용자 지정 이벤트** 일정에서 이벤트 이름을 입력하고 **시작 날짜** 및 **종료 날짜**&#x200B;를 추가하십시오.

     >[!TIP]
     >
     >사용자 지정 이벤트 달력은 기본적으로 사용할 수 있지만, 관리자가 이름을 바꿀 수도 있습니다.
   * **드롭다운 메뉴**&#x200B;에서 다른 일정을 선택하거나 **새 이벤트 일정**&#x200B;을 클릭하여 일정을 만드십시오. **이름**&#x200B;을(를) 추가한 다음 **만들기**&#x200B;를 클릭합니다.
   * 이벤트가 포함된 CSV, Excel 또는 iCalendar(.ics) 파일을 추가하려면 **파일 업로드**&#x200B;를 클릭하십시오.
   * 캘린더에서 하루를 두 번 클릭하여 **새 이벤트** 상자를 열고 사용자 지정 이벤트를 추가하고, **이름**, **이벤트 캘린더**, **색상**, **시작 날짜** 및 **종료 날짜**&#x200B;를 선택하여 저장합니다.

   오른쪽의 달력 미리 보기에서 선택한 달력에서 이벤트가 보이기 시작합니다.

   캘린더가 자동으로 저장됩니다.
1. (선택 사항) 캘린더에서 이벤트를 제거하려면 캘린더 왼쪽의 목록에서 이벤트 이름을 마우스로 가리킨 다음 **자세히** > **삭제**&#x200B;를 클릭합니다. 이벤트는 달력에서 즉시 제거되며 복구할 수 없습니다.

1. **기본 메뉴** > **계획** > 작업 공간 > 레코드 유형 > 타임라인 보기로 이동하여 타임라인 보기의 맨 위에서 **휴일 및 이벤트** 섹션을 봅니다. 보기의 **설정**&#x200B;에 이 섹션을 표시하도록 선택해야 합니다.

   자세한 내용은 [타임라인 보기 관리](/help/quicksilver/planning/views/manage-the-timeline-view.md)를 참조하십시오.

</div>
