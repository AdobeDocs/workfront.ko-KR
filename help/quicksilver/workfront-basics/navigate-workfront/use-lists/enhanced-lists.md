---
navigation-topic: get-started-with-workfront
title: 향상된 목록 사용
description: 고급 목록은 목록 항목을 표시하기 위해 표 형식을 사용하며 표준 목록과는 다른 모양과 느낌을 가집니다.
author: Lisa
feature: Get Started with Workfront
exl-id: 4c25ed54-b147-4fd3-8d00-6f1ba61bbd38
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/2h2QsF799S3w-QTA1sswerywOQvdO9uWZppf5Y-tZvk'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: d8cb4b6666f9b113ebe1b085e0045fd1090f6b8d
workflow-type: tm+mt
source-wordcount: '3716'
ht-degree: 1%
---
# 향상된 목록 사용

{{preview-fast-release-general}}

고급 목록은 Adobe Workfront의 일부 영역에서 사용할 수 있습니다. 이러한 목록은 목록 항목을 표시하기 위해 표 형식을 사용하며 표준 목록과는 다른 모양과 느낌을 가집니다. 필터링, 그룹화, 열 관리 및 검색을 포함한 보기 관리도 향상되었습니다.

표준 목록에 대한 자세한 내용은 [Adobe Workfront 목록 시작](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/view-items-in-a-list.md)을 참조하세요.

>[!NOTE]
>
>필요한 데이터를 표시하는 데 도움이 되도록 각 고급 목록을 다르게 구성할 수 있습니다. 모든 목록에는 이 문서에 설명된 모든 기능이 사용되지 않으며 일부 목록에는 해당 목록에만 적용되는 특수 기능이 있을 수 있습니다.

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
   <td>
   <p>기여자 이상</p>
   <p>요청 이상</p></td>
  </tr>
 </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 고급 목록을 사용하는 개체

다음은 향상된 목록 형식을 사용하는 일부 유형의 Workfront 개체 목록과 개체를 볼 수 있는 권한이 있을 때 기본적으로 표시되는 일부 영역입니다.

>[!NOTE]
>
>이 목록은 포괄적이지 않습니다. 이러한 각 객체 목록은 보고서나 대시보드에도 표시될 수 있습니다. 예를 들어, 요청 보고서나 요청 보고서를 포함하는 대시보드에는 요청 목록도 표시됩니다.

| Workfront 목록 | 개체 목록의 위치 |
| --- | --- |
| 우선순위 | <ul><li>홈 > 왼쪽 메뉴에서 우선 순위 아이콘 선택</li><li>메인 메뉴 > 우선 순위</li></ul> |
| 요청 목록 | <ul><li>메인 메뉴 > 요청(새 경험만 해당)</li><li>홈의 내 요청 위젯</li></ul> |
| 설정 상태, 우선 순위, 심각도, 조건 및 환율 목록 | <ul><li>설정 > 프로젝트 환경 설정 > 상태</li><li>설정 > 프로젝트 환경 설정 > 우선 순위</li><li>설정 > 프로젝트 환경 설정 > 심각도</li><li>설정 > 프로젝트 환경 설정 > 조건</li><li>설정 > 프로젝트 환경 설정 > 환율</li></ul> |
| 업데이트 피드의 작업 및 추적 필드 목록 | <ul><li>설정 > 인터페이스 > 피드 업데이트 > 추적된 필드 탭</li> <li>설정 > 인터페이스 > 피드 업데이트 > 작업 탭</li></ul> |
| 스코어카드 목록 | 설정 > 스코어카드 |
| 위험 유형 목록 | 설정 > 위험 유형 |
| 비율 카드의 작업 역할 및 비율 목록 | 설정 > 비율 카드 > 비율 카드 선택 > 작업 역할 및 비율 |
| 위치 목록 | 설정 > 위치 |
| 번역 목록 | 설정 > 로컬라이제이션 |
| 통합 목록 | <ul><li>설정 > 문서 > SharePoint 통합</li><li>설정 > 문서 > 사용자 정의 통합</li><li>설정 > 문서 > Experience Manager Assets</li></ul> |
| <span class="preview">레이아웃 템플릿 목록</span> | <span class="preview">설정 > 인터페이스 > 레이아웃 템플릿</span> |
| <span class="preview">이벤트 알림 목록</span> | <ul><li><span class="preview">설정 > 전자 메일 > 알림 > 이벤트 알림</span></li><li><span class="preview">그룹 세부 정보 페이지 > 이벤트 알림</span></li></ul> |
| 보고서 목록 | 메인 메뉴 > 보고서(**공유 가능한 폴더 사용**&#x200B;을 설정해야 함) |
| 대기열 주제, 주제 그룹 및 라우팅 규칙 목록 | <ul><li>프로젝트 또는 템플릿 > 대기열 주제</li><li>프로젝트 또는 템플릿 > 주제 그룹</li><li>프로젝트 또는 템플릿 > 라우팅 규칙</li></ul> |
| 스냅샷 목록 | 프로젝트 > 스냅샷 |
| 청구 리소스 목록 | 프로젝트 > 청구용 리소스 |
| 전임 작업 목록 | 설정 > 작업 또는 템플릿 작업 > 전임 작업 |
| 작업에 대한 새 고급 할당 | 작업 > 지정 > 고급 |
| 문서의 모든 버전 보기 | 프로젝트 > 문서 > 문서 세부 정보 > 모든 버전 |
| 게시판 관리자 보기 | 게시판 > 관리자 보기 |
| Adobe 클라우드 스토리지에 대한 문서 | 프로젝트, 작업, 문제, 포트폴리오, 프로그램, 템플릿, 템플릿 작업 > 문서 |
| 시나리오 계획 목록 <!--and initiatives--> | 메인 메뉴 > 시나리오 |
| 목표 및 진행 표시기 목록 | <ul><li>메인 메뉴 > 목표</li><li>메인 메뉴 > 목표 > 진행 표시기</li></ul> |
<!--
| <span class="preview">List of iterations</span> | <span class="preview">Team > Iterations</span> |
| <span class="preview">List of risks on a project</span> | <span class="preview">Project > Risks</span> |
| <span class="preview">List of schedules</span> | <span class="preview">Setup > Schedules</span> |
| <span class="preview">List of group schedules</span> | <span class="preview">Setup > Groups > Group > Schedules</span> |
| <span class="preview">List of access levels</span> | <span class="preview">Setup > Access Levels</span> |
| <span class="preview">List of Email Templates</span> | <span class="preview">Setup > Email > Notifications > Email Templates</span> |
| <span class="preview">List of Reminder Notifications</span> | <span class="preview">Setup > Email > Notifications > Reminder Notifications</span> |
| <span class="preview">List of Expense Types</span> | <span class="preview">Setup > Expense Types</span> |
| <span class="preview">List of Billing records for a project</span> | <span class="preview">Project > Billing records</span> |
| <span class="preview">List of Milestone Paths</span> | <span class="preview">Setup > Processes > Milestone Paths</span> |
-->
<!--
| List of expense types | Setup > Expense Types |
| List of rate cards | Setup > Rate Cards |
-->


<!--

| <span class="preview">List of layout templates</span> | <ul><li><span class="preview">Setup > Interface > Layout Templates</span></li><li><span class="preview">Group Detail page > Layout Templates</span></li></ul> |

Under Locations?
| <span class="preview">Lists of timesheet profiles and hour types</span> | <span class="preview"><ul><li>Setup > Timesheets and Hours > Timesheet Profiles</li><li>Setup > Timesheets and Hours > Hour Types</li></ul></span> |

Last, under Scenario Planner
| <span class="preview">Lists of goals and progress indicators</span> | <ul><li><span class="preview">Main Menu > Goals</span></li><li><span class="preview">Main Menu > Goals > Progress Indicators</span></li></ul> |

-->

## 향상된 목록에 항목 추가

>[!NOTE]
>
>모든 고급 목록에 이 섹션에 설명된 모든 요소가 있는 것은 아닙니다.

보고 있는 향상된 목록에 따라 다음 중 하나를 수행하십시오.

1. 목록의 오른쪽 상단에 있는 **새로 만들기** 또는 **추가** 파란색 단추를 클릭합니다. 이 옵션을 선택하면 정보를 입력할 수 있는 대화 상자가 열립니다. 데이터는 표에 새 행으로 저장됩니다.

   또는

1. 목록 맨 아래에 있는 **새 행**&#x200B;을 클릭합니다. 이 옵션은 테이블에 새 행을 추가합니다. 셀을 두 번 클릭하여 정보를 입력합니다. 각 셀은 목록 항목에 대한 필드를 나타냅니다. 필드가 있어야 목록에 표시됩니다.

   고급 목록은 다음 필드 유형을 지원합니다.

   * 한 줄 텍스트: 제한된 영숫자 정보를 입력할 수 있습니다.
   * 숫자: 숫자 형식으로 정보를 입력해야 합니다.
   * 통화: 앞에 통화 기호가 있는 숫자 형식으로 정보를 입력해야 합니다.
   * 날짜: 달력을 사용하여 날짜를 선택합니다.
   * 날짜 및 시간: 달력을 사용하여 날짜 및 시간을 선택합니다.
   * 단일 또는 다중 선택 드롭다운: 드롭다운 메뉴에서 하나 이상의 옵션을 선택합니다. 목록에서 지원되는 경우 결과를 찾을 수 없을 때 드롭다운에서 직접 새 옵션을 만들 수 있습니다.
   * 자동 완성: 기존 개체의 이름(예: 그룹 또는 프로젝트 이름)을 입력하고 제안 목록에서 이름을 선택합니다.
   * 단락: 영숫자 정보를 여러 줄 입력할 수 있습니다.
   * 할당자(하나 또는 여러 사용자): 목록 항목의 할당자로 한 명 이상의 사용자를 선택합니다.
   * 색상 선택기: 선택기에서 색상을 선택하거나 Hex 또는 RGB과 같은 코드를 입력합니다.

   할당자, 단일 선택 드롭다운 및 다중 선택 드롭다운 필드는 다음 키보드 명령을 지원합니다.

   * 키보드의 위쪽 및 아래쪽 화살표를 사용하여 항목 목록을 이동합니다.
   * 스페이스 바를 눌러 항목을 선택합니다.
   * Delete 키를 눌러 선택한 항목을 제거합니다.

   >[!NOTE]
   >
   >각 필드 유형에는 자체 편집 옵션이 있습니다. 일부 필드는 읽기 전용일 수 있습니다.
   >
   >모든 목록이 모든 필드 유형을 지원하는 것은 아닙니다.

![향상된 목록 예](assets/glist-exchange-rates.png)

## 인라인 항목 편집

일부 향상된 목록을 사용하면 개체 인라인을 편집할 수 있습니다. 목록에 표시된 객체에 대한 정보를 편집하면 객체가 즉시 업데이트됩니다.

목록에서:

1. 편집할 항목을 찾은 다음 목록의 필드 내부를 클릭합니다.
1. 이 셀 내의 정보를 편집한 다음 Enter 키를 누릅니다.
1. 편집 가능한 다음 셀로 이동하려면 Tab 키를 누릅니다.
1. 모든 셀 수정을 마친 후 Enter 키를 눌러 변경 사항을 저장합니다.

![고급 목록 인라인 편집](assets/edit-enhanced-list-inline.png)

## 작업 표시줄을 사용하여 항목 편집

향상된 목록의 작업 표시줄을 사용하여 목록의 항목을 편집할 수 있습니다. 모든 작업 표시줄에 동일한 옵션이 포함되는 것은 아닙니다. 또한 일부 목록에서는 항목을 선택할 수 없으며 작업 표시줄을 사용할 수 없습니다.

1. 고급 목록의 항목 옆에 있는 확인란을 선택합니다.

   화면 하단에 작업 표시줄이 나타납니다.

   >[!NOTE]
   >
   >편집하는 목록에 따라 작업 표시줄을 사용할 항목을 하나 또는 여러 개 선택할 수 있습니다.

1. 항목을 편집하려면 바에서 작업을 클릭하십시오. 선택할 수 있는 작업의 예는 다음과 같습니다.

   * 보기
   * 편집
   * 삭제
   * 복사
   * 폴더로 이동
   * 공유

   선택한 항목에 사용할 수 있는 작업이 없으면 작업 표시줄에 &quot;사용할 수 있는 작업이 없습니다.&quot;라는 메시지가 표시됩니다.

   ![작업 표시줄 예](assets/glist-action-bar-statuses.png)

1. 목록 항목의 기본 필드 위로 마우스를 가져간 다음 **추가** 메뉴 ![추가 메뉴 아이콘](assets/more-icon.png)을 클릭하여 추가 작업을 확인합니다. 일부 작업은 해당 목록에만 해당될 수 있습니다.

   >[!TIP]
   >
   >기본 필드는 목록의 첫 번째 열에 표시됩니다.

   ![기타 메뉴 예](assets/glist-more-menu-priorities.png)

## 열 사용자 지정

향상된 목록에서 보고 있는 개체에 따라 목록에서 열을 숨기거나 표시하거나 순서를 변경할 수 있습니다.

1. 목록 위에 있는 **열**&#x200B;을 클릭합니다.

   ![열 표시 예](assets/display-columns-090126.png)

1. 토글을 사용하여 목록에 열을 표시하거나 숨깁니다.

   검색 상자에서 열을 검색할 수 있습니다.

1. 열 순서를 바꾸려면 **끌기** 아이콘 ![끌기 아이콘](assets/drag-icon.png)을 클릭하고 열을 원하는 위치로 이동합니다. 열을 이동하면 목록이 자동으로 변경됩니다.

   >[!NOTE]
   >
   >기본 필드는 목록의 첫 번째 열입니다. 첫 번째 위치에서 고정되어 있으며 열을 변경할 수 없습니다. 열의 수가 많으면 기본 필드가 왼쪽으로 동결되고 가로로 스크롤하면 항상 표시됩니다.
   >
   >필드 이름 옆의 아이콘에는 텍스트 또는 날짜 필드와 같은 필드 유형이 표시됩니다.

   열을 숨길 때 **열** 단추에 표시기가 나타납니다. 열 순서를 변경할 때 표시기가 나타나지 않습니다.

   ![숨겨진 열에 대한 표시기](assets/glist-columns-hidden-indicator.png)

   일부 목록을 사용하면 열 자체를 기본 설정 순서로 끌어서 놓을 수도 있습니다.

### 열 이름 바꾸기

일부 열에서는 열 제목에 대해 사용자 정의된 이름을 저장할 수 있습니다.

1. 열 위로 마우스를 가져간 다음 아래쪽 화살표를 클릭하고 **이름 바꾸기**&#x200B;를 선택합니다.

   ![열에서 이름 바꾸기 선택](assets/glist-rename-or-sort-column.png)

1. **이름 바꾸기** 대화 상자에서 **사용자 지정 레이블** 필드에 열 이름을 입력하고 **저장**&#x200B;을 클릭합니다.

   새 열 이름이 목록에 나타납니다.

### 열 관리자를 사용하여 열 추가 및 제거

일부 향상된 목록에서 **열 관리자**&#x200B;를 사용하면 목록에서 열을 쉽게 추가하거나 제거할 수 있습니다. Workfront에 열로 이미 존재하는 시스템 및 사용자 정의 필드를 향상된 목록에 추가하거나 제거할 수 있습니다.

열을 추가 및 제거하려면 다음 작업을 수행하십시오.

1. 표의 오른쪽 위 모서리에 있는 + 아이콘을 클릭하여 **열 관리자** 상자를 엽니다.
1. **사용 가능** 열에서 기존 개체 필드를 검색한 다음 필드 이름의 오른쪽에 있는 +를 클릭하여 **선택됨** 열에 추가합니다.
1. 목록에서 제거하려면 **선택됨** 열의 필드 오른쪽에 있는 - 을 클릭합니다.

   >[!NOTE]
   >
   >일부 필드는 수정될 수 있으며 제거할 수 없습니다.

   <!-- Add info about Properties and KPIs when something gets released with those options -->

1. (선택 사항) 열의 순서를 바꾸려면 **선택됨** 섹션의 열 이름을 마우스로 가리킨 다음 **드래그** 아이콘 ![드래그 아이콘](assets/drag-icon.png)을 클릭합니다. 열을 세로로 이동하여 순서대로 배치합니다.
1. **저장**&#x200B;을 클릭합니다.

   ![열 관리자](assets/glist-column-manager.png)

   이 목록은 선택한 항목에 따라 열을 업데이트합니다.

## 행 사용자 지정

>[!NOTE]
>
>모든 고급 목록에 이 섹션에 설명된 모든 요소가 있는 것은 아닙니다.

목록의 총 항목 수를 보려면 다음 중 하나를 수행합니다.

* 프로덕션 환경에서:

  1. 향상된 목록을 엽니다.
  1. 목록의 맨 아래로 스크롤합니다.

     적용된 필터를 고려한 총 항목 수가 목록의 오른쪽 아래 모서리에 표시됩니다.

<div class="preview">

* 미리보기 환경에서:

  1. 향상된 목록을 엽니다.
  1. 사용 가능한 경우 목록의 오른쪽 상단 모서리에서 빠른 검색 상자 왼쪽에 있는 총 항목 수를 봅니다.
  1. (조건부) 기본적으로 화면에 표시되지 않는 항목이 있는 경우 페이지를 스크롤하여 더 많이 표시합니다.

</div>

뷰에서 행 높이를 변경하려면 다음을 수행합니다.

1. 향상된 목록에서 **행 높이** 아이콘 ![행 높이 아이콘](assets/row-height-icon.png)을 클릭합니다.

   행의 세로 길이가 업데이트됩니다. 다음 선택 사항 중 하나를 선택합니다.
   * 짧음
   * 표준. 이것이 기본 선택입니다.
   * 보통
   * 높음

행 순서를 변경하려면 다음을 수행합니다.

1. 행을 원하는 순서로 끌어다 놓습니다.

   >[!NOTE]
   >
   >정렬을 적용한 경우에는 행 순서를 수동으로 변경할 수 없습니다.

## 향상된 목록 요소 업데이트

다음 요소는 향상된 목록의 구성 요소입니다.

* **보기**: 사전 설정 설정으로 목록의 열, 필터 및 그룹화를 정의합니다.
* **필터**: 목록에 표시되는 정보의 양을 제한합니다.
* **그룹화**: 공통 필드에 따라 목록 항목을 구성합니다.
* **정렬**: 특정 필드에 대해 식별한 순서에 따라 항목을 목록에 정렬합니다.
* **검색**: 검색 키워드를 사용하여 항목을 빠르게 찾습니다.

### 보기 적용 및 만들기

>[!NOTE]
>
>모든 고급 목록에 이 섹션에 설명된 모든 요소가 있는 것은 아닙니다.

뷰를 적용하거나 생성하려면 다음을 수행합니다.

1. **보기** 드롭다운을 클릭하고 목록에 적용할 기존 보기를 선택하십시오.

   또는

   새 보기를 만들려면 **새 보기**&#x200B;를 클릭합니다.

1. (조건부) 새 보기를 추가하려면 보기 이름을 입력한 다음 **만들기**&#x200B;를 클릭합니다.
1. (선택 사항) 열을 숨기거나 표시하거나 다시 정렬합니다. 자세한 내용은 [향상된 목록의 열 사용자 지정](#customize-columns-in-an-enhanced-list)을 참조하십시오.
1. (선택 사항) 목록을 필터링합니다. 자세한 내용은 [향상된 목록의 항목 필터링](#filter-items-in-an-enhanced-list)을 참조하십시오.
1. (선택 사항) 목록의 항목을 그룹화합니다. 자세한 내용은 이 문서에서 [향상된 목록의 항목 그룹화](#group-items-in-an-enhanced-list) 섹션을 참조하십시오.

   보기에 대한 변경 사항은 자동으로 저장됩니다. 다음에 이 보기를 적용하면 열 및 필터 설정이 설정된 방식으로 유지됩니다.

### 보기 공유

>[!NOTE]
>
>모든 고급 목록에 이 섹션에 설명된 모든 요소가 있는 것은 아닙니다.

**보기** 드롭다운에서 다음 세 섹션으로 구성된 보기를 볼 수 있습니다.

* **시스템 보기**: 시스템 관리자가 사용자에게 할당한 보기. 시스템 보기는 공유할 수 없습니다.
* **공유 보기**: 다른 사용자가 귀하와 공유한 보기입니다.
* **내 보기**: 사용자가 만들어 다른 사람과 공유할 수 있는 보기입니다. 다른 사용자, 팀 또는 그룹과 보기를 공유할 수 있습니다.

보기를 공유할 때는 모든 보기 요소(열, 필터 및 그룹화)가 포함됩니다.

사용자 정의 섹션을 만들 수도 있습니다. 자세한 내용은 이 문서에서 [보기에 대한 사용자 지정 섹션 만들기](#create-custom-sections-for-views) 섹션을 참조하십시오.

보기를 공유하려면:

1. **보기** 드롭다운에서 공유할 **내 보기**&#x200B;의 보기 위로 마우스를 가져간 후 **자세히** 메뉴 ![추가 메뉴](assets/more-icon.png)를 클릭하고 **공유**&#x200B;를 클릭합니다.
1. 공유 대화 상자에서 보기를 공유할 사용자, 팀, 그룹, 회사 또는 작업 역할의 이름을 입력한 다음 표시될 때 목록에서 선택합니다.

   수신자에게 다음 권한을 부여할 수 있습니다.

   * **보기**: 사용자는 목록에 보기를 적용할 수 있지만 공유할 수는 없습니다.

     보기 액세스 사용자가 보기를 업데이트하면 해당 변경 사항이 사용자의 개인 환경 설정에 저장됩니다. 사용자의 **공유 보기**&#x200B;에서 보기 이름에 파란색 점이 있으면 개인 업데이트가 보기에 적용되었음을 알 수 있습니다.

   * **관리**: 사용자는 보기의 이름을 바꾸거나, 공유하거나, 삭제하고, 보기의 요소를 편집할 수 있습니다.

     액세스 관리 사용자가 보기를 변경하면 보기가 공유된 모든 사용자는 보기가 목록에 적용되면 해당 업데이트를 보게 됩니다.

1. **저장**&#x200B;을 클릭합니다.

   사용자와 보기를 공유한 다음 해당 액세스 권한을 제거하면 사용자의 **공유 보기**&#x200B;에서 보기가 제거됩니다. 액세스 권한이 제거될 때 목록에 공유 보기가 적용된 경우 시스템 기본 보기가 적용됩니다.

### 보기 복사

>[!NOTE]
>
>모든 고급 목록에 이 섹션에 설명된 모든 요소가 있는 것은 아닙니다.

편집 권한이 없는 보기가 공유되면 보기를 복사하고 새 이름으로 저장할 수 있습니다. 보기를 복사하려면 먼저 보기를 변경해야 합니다.

1. 보기 드롭다운에서 설정을 수정하고 복사하려는 **공유 보기**&#x200B;의 보기 위로 마우스를 가져간 후 **자세히** 메뉴 ![추가 메뉴](assets/more-icon.png)를 클릭하고 **기본 설정으로 복사**&#x200B;를 클릭합니다.

   새 보기가 자동으로 만들어집니다. 복사된 보기의 이름이 `Original view name (copy)` 패턴을 따르며 보기의 **내 보기** 섹션에 표시됩니다.

   이 보기의 소유자이며 이름을 바꾸고, 편집하고, 공유하거나 삭제할 수 있습니다. 원본 뷰의 소유자가 해당 뷰에 대한 공유 액세스를 제거하면 공유 원본을 복사하여 만든 뷰에 대한 액세스 권한이 계속 유지됩니다.

   >[!NOTE]
   >
   >**기본 설정으로 복사** 옵션은 사용자와 공유된 보기를 변경한 경우에만 사용할 수 있습니다.

<!--
At release, replace "Copy a view" section above with this:

### Copy a view

Depending on which environment you use to copy a view, do one of the following actions, described in the next two sections. 

#### Copy a view in the Production environment

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

When a view is shared with you to which you do not have permission to edit, you can copy the view and save it with a new name. You must first make changes to the view before you can copy it.

1. In the Views dropdown, hover over the view in **Shared Views** that you modified the settings of and want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with preferences**.

   A new view is created automatically. The name of the copied view follows the pattern `Original view name (copy)`, and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the shared original.

   >[!NOTE]
   >
   >The **Copy with preferences** option is only available when you have made changes to a view that was shared with you.

<div class="preview">

#### Copy a view in the Preview environment

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

There are two ways to copy a view:

* Copy a view with its original settings. This copy option is available for views that you manage, in the **My Views** section, as well as views that you do not have permission to edit, such as system views and views that were shared with you.

   This option removes any settings that you changed in the view and copies the original settings.

* Copy a view that you have modified. This copy option is available for views that you do not have permission to edit, such as system views and views that were shared with you.

   This option copies all modifications that you have made to the view settings.

To copy a view with its original settings:

1. In the Views dropdown, hover over the view in **System Views**, **Shared Views**, or **My Views** that you want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy**.

   A new view is created automatically. The name of the copied view follows the pattern `Original view name (copy)`, and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the original view was shared with you and its owner removes your shared access to that view, you still have access to the view that you created by copying the original.

   >[!NOTE]
   >
   >The **Copy** option is available on all views.

To copy a view with your modifications:

1. In the Views dropdown, hover over the view in **System Views** or **Shared Views** that you modified the settings of and want to copy, click the **More** menu ![More menu](assets/more-icon.png), and click **Copy with my changes**.

   A new view is created automatically. The name of the copied view follows the pattern `Original view name (copy)`, and it displays in the **My Views** section of views.
   
   You are the owner of this view, and you can rename, edit, share, or delete it. If the owner of the original view removes your shared access to that view, you still have access to the view that you created by copying the original.

   >[!NOTE]
   >
   >The **Copy with my changes** option is only available when you have made changes to a system view or a view that was shared with you.

</div>

-->

### 보기 재설정

>[!NOTE]
>
>모든 고급 목록에 이 섹션에 설명된 모든 요소가 있는 것은 아닙니다.

편집 권한이 없는 보기를 공유하고 해당 보기를 업데이트하면 원래 보기로 다시 설정할 수 있습니다.

1. **보기** 드롭다운에서 재설정할 **공유 보기**&#x200B;의 보기 위로 마우스를 가져간 후 **자세히** 메뉴 ![추가 메뉴](assets/more-icon.png)를 클릭하고 **기본값으로 재설정**&#x200B;을 클릭합니다.

   보기 요소(열, 필터 및 그룹화)는 사용자와 공유된 원래 설정으로 재설정됩니다.

   >[!NOTE]
   >
   >**기본값으로 재설정** 옵션은 나와 공유된 보기를 변경한 경우에만 사용할 수 있습니다.

   ![보기 옵션 복사 및 재설정](assets/glist-copy-view-shared-with-you.png)

### 보기에서 조건부 서식 적용

>[!NOTE]
>
>모든 고급 목록에 이 섹션에 설명된 모든 요소가 있는 것은 아닙니다.

조건부 서식은 일반적인 기준에 따라 보기에서 중요한 정보를 강조 표시하는 데 도움이 됩니다.

1. **셀 서식 지정** 아이콘 ![셀 서식 지정 아이콘](assets/format-cells-icon.png)을 클릭합니다. **서식** 상자가 열립니다.

1. **조건 추가**&#x200B;를 클릭합니다.
1. **If** 줄에서 필드를 선택하고 필드 값을 선택한 다음 수정자를 추가합니다. 수정자는 선택한 필드 유형에 따라 변경됩니다.

   >[!TIP]
   >
   >고급 목록에 표시되는 필드만 조건부 서식에 사용할 수 있습니다.

1. (선택 사항) 필드 값을 추가하는 대신 **다른 필드와 비교** 아이콘 ![다른 필드와 비교](assets/compare-to-another-field-icon.png)를 클릭하고 선택한 필드의 값과 비교할 필드를 선택합니다. 예를 들어 요청 항목에 대한 제목 및 설명 필드를 비교할 수 있습니다.

   >[!TIP]
   >
   >목록 보기에 표시되는 필드만 조건부 서식에 사용할 수 있습니다. 비교하는 필드의 형식은 동일해야 합니다.

1. (선택 사항) **If** 줄에서 **조건 추가**&#x200B;를 클릭하여 동일한 규칙에 조건을 더 추가합니다.

   >[!TIP]
   >
   >조정 규칙에서 최대 10개의 조건을 추가할 수 있으며 필드에 대해 최대 20개의 규칙을 가질 수 있습니다.

1. 조건 사이에 있는 **Or** 커넥터를 클릭하여 **And**(으)로 변경하고 여러 조건을 동시에 충족해야 함을 나타냅니다. **또는**&#x200B;이(가) 기본 커넥터입니다.
1. **서식** 줄에서 서식을 지정할 열을 나타내는 필드를 선택합니다.
1. (선택 사항) 선택한 필드 옆에 있는 **색상 원** 아이콘 ![색상 형식 아이콘](assets/color-format-icon.png)을 클릭하여 확장하고 **셀 채우기** 영역에서 다른 색상을 선택하여 셀의 배경색을 변경하거나 **텍스트 색상** 영역에서 색상을 선택하여 셀의 텍스트 색상을 변경합니다.
1. **텍스트 형식** 아이콘 ![텍스트 형식 아이콘](assets/text-format-icon.png)을 클릭하고 다음 옵션 중에서 선택하여 셀의 텍스트 형식을 지정합니다.
   * 굵게
   * 이탤릭체

1. 조건을 충족하는 필드의 전체 행에 서식을 적용하려면 **행에 적용** 설정을 켭니다.

1. (선택 사항) **형식** 상자에서 **조건 추가**&#x200B;를 클릭하여 다른 필드에 다른 규칙을 추가하고 위의 단계를 반복합니다.
1. (선택 사항) 모든 서식을 제거하려면 **모두 지우기**&#x200B;를 클릭합니다.
1. **서식** 상자 바깥쪽을 클릭하여 닫습니다.

   이렇게 하면 목록 보기로 돌아갑니다.
   서식은 목록 보기에 즉시 적용됩니다.
   **셀 서식 지정** 아이콘 옆에 특수 서식이 적용되었음을 나타내는 파란색 점이 있습니다.

### 향상된 목록의 항목 필터링

>[!NOTE]
>
>모든 고급 목록에 이 섹션에 설명된 모든 요소가 있는 것은 아닙니다.

필터는 목록에 표시되는 정보의 양을 줄이는 데 도움이 됩니다.

1. 목록 위에 있는 **필터**&#x200B;를 클릭합니다.
1. 필터 상자에서 **조건 추가**&#x200B;를 클릭합니다.
1. 필터링 기준으로 사용할 필드를 선택합니다.
1. &quot;다음 중 1개 이상의 항목 포함&quot;, &quot;다음 중 1개 없음&quot;, &quot;다음 이전&quot;또는 &quot;다음 이후&quot;와 같은 필터 수정자를 선택합니다. 수정자 옵션은 필터링 기준으로 사용하는 필드 유형에 따라 다릅니다.

   <!--

   >[!TIP]
   >
   >   <span class="preview">When you filter by date, you can apply relative dates to make the filter more flexible. The results update every time the view loads without having to modify the filter. Choose from the following relative dates: </span>
   >
   >    <div class="preview">
   >
   >   * **Is today**
   >   * **Is yesterday**
   >   * **Is tomorrow**
   >   * **Is this month**
   >   * **Is last month**
   >   * **Is next month**
   >
   >  </div>

   -->

1. 필드 값 또는 값을 선택합니다. 필터링 기준으로 사용하는 필드 유형에 따라 목록에서 항목을 선택하거나 검색하거나 달력을 사용하여 날짜 범위를 선택하라는 메시지가 표시될 수 있습니다.

   ![고급 목록에서 필터링](assets/glist-filter-with-options.png)

   필터가 목록에 자동으로 적용됩니다.

   >[!TIP]
   >
   >개인화된 필터를 적용하려면 필드 값에 대해 다음 옵션 중 하나를 선택합니다.
   >
   >* **내(로그인한 사용자)**&#x200B;가 사용자를 참조하는 필드에 로그인한 사용자를 참조합니다.
   >
   >* **내 팀** 또는 **내 홈 팀**&#x200B;에서 팀을 참조하는 필드에 있는 팀을 참조합니다.
   >
   >* **내 그룹** 또는 **내 홈 그룹**&#x200B;에서 그룹을 참조하는 필드에 있는 그룹을 참조합니다.
   >
   >* **내 회사**&#x200B;에서 회사를 참조하는 필드에 회사를 참조합니다.
   > 
   >* **내 역할** 또는 **내 기본 역할**&#x200B;을(를) 참조하여 필드에서 작업 역할을 참조합니다.

1. 필터에 다른 조건을 추가하려면 **조건 추가**&#x200B;를 클릭하십시오.

   AND 또는 OR 커넥터로 여러 필터를 연결할 수 있습니다.

1. 필터가 적용되면 **필터** 옵션을 다시 열어 필터 옵션을 변경하거나 모든 필터를 지울 수 있습니다.

   목록에 필터를 적용하면 **필터** 단추에 표시기가 나타납니다.

   ![적용된 표시기 필터링](assets/glist-filter-applied-indicator.png)

### 향상된 목록의 항목 그룹화

>[!NOTE]
>
>모든 고급 목록에 이 섹션에 설명된 모든 요소가 있는 것은 아닙니다.

그룹화는 특정 기준에 따라 목록의 객체를 영역으로 구분합니다.

Workfront은 사전 정의된 그룹화를 제한적으로 제공하며 사용자는 이를 수정할 수 없습니다.

1. 목록 위에 있는 **그룹화**&#x200B;을 클릭합니다.
1. 목록을 구성할 그룹화를 선택하십시오.

   ![그룹화 선택](assets/glist-grouping-choose-a-group-by.png)

1. 모든 그룹화가 축소된 목록을 표시하려면 **모두 축소**&#x200B;를 클릭합니다. 기본 옵션은 모든 그룹화가 확장된 목록을 표시하는 것입니다.<!--Delete this line at January release-->
1. 그룹화가 적용되면 그룹화 옵션을 다시 열어 한 번에 모든 그룹화를 축소하거나 확장하고, 그룹화를 다른 필드로 그룹화하거나, 모든 그룹화를 지울 수 있습니다.

   ![고급 목록의 그룹화](assets/glist-group-by-due-date-priorities.png)<!--Swap this out at January release to not show the collapse all button-->

   목록에 그룹화를 적용하면 **그룹화** 단추에 표시기가 나타납니다.

   ![그룹화 적용 표시기](assets/glist-grouping-applied-indicator.png)

   <span class="preview">목록의 모든 그룹화를 축소하거나 확장하려면 첫 번째 열 제목 옆에 있는 화살표를 클릭합니다.</span>

   <span class="preview">![모든 그룹화 축소](assets/collapse-expand-all-groupings.png)</span>

### 향상된 목록에서 정렬

>[!NOTE]
>
>모든 고급 목록에 이 섹션에 설명된 모든 요소가 있는 것은 아닙니다.

개별 열을 정렬하려면 다음을 수행합니다.

1. 열 위로 마우스를 가져간 다음 아래쪽 화살표를 클릭하고 **정렬**&#x200B;을 선택합니다.

   열 이름 옆에 있는 아이콘은 해당 열의 값과 정렬 방향을 기준으로 목록이 정렬되었음을 나타냅니다.

   >[!NOTE]
   >
   >일부 열은 목록에 따라 정렬 불가능할 수 있습니다.

   ![열을 기준으로 정렬](assets/glist-sort-by-column.png)

1. (선택 사항) 그룹화 내에서 작업을 정렬하려면 **그룹화**&#x200B;을 클릭하고 적용된 그룹화의 줄로 이동한 후 정렬 드롭다운을 클릭하고 오름차순 또는 내림차순을 선택합니다.

   ![그룹화에서 정렬](assets/sort-in-groups.png)

   >[!TIP]
   >
   >정렬 순서는 정렬하는 필드 유형에 따라 다릅니다.

## 향상된 목록에서 검색

>[!NOTE]
>
>모든 고급 목록에 이 섹션에 설명된 모든 요소가 있는 것은 아닙니다.

1. 목록의 오른쪽 상단에 있는 **검색** 상자에 검색할 키워드를 입력하십시오.

   프로덕션 환경에서는 입력하는 대로 목록에 결과가 강조 표시됩니다.

   <span class="preview">미리 보기 환경에서 검색 조건과 일치하는 항목만 표시하도록 목록을 필터링합니다. 빠른 검색 상자 왼쪽에 있는 총 레코드 수가 검색된 항목 수로 대체됩니다.</span>

   ![강조 표시된 검색어](assets/glist-search-highlighted.png)

   >[!NOTE]
   >
   >모든 목록 항목의 모든 열을 검색합니다. 목록이 길면 검색에는 스크롤하여 확인해야 하는 항목이 포함됩니다. 목록이 필터링되면 검색은 현재 표시된 것만 봅니다.

## 향상된 목록 내보내기

>[!NOTE]
>
>모든 고급 목록에 이 섹션에 설명된 모든 요소가 있는 것은 아닙니다.

향상된 목록의 일부 정보를 .CSV 또는 Excel 파일로 내보낼 수 있습니다.

1. 향상된 목록에서 페이지의 오른쪽 상단에 있는 **내보내기**&#x200B;를 클릭합니다.
1. 다음 옵션 중 하나를 선택합니다.

   * CSV로 내보내기
   * XLSX
1. 파일을 저장할 위치를 찾은 다음 저장합니다.

<!--

<div class="preview">

## Create custom sections for views

>[!NOTE]
>
>Not all enhanced lists have all the elements described in this section.

In addition to the default sections that list views are organized by, you can add custom sections.

1. (Optional) From a view you created or that is shared with you, hover over the name of the view, then click the **More** menu ![More menu](assets/more-icon.png) > **Move to section** > choose a section to move the view to another section

   Or

   Click **New section** to create a section.

   The **New section** box opens.
1. (Conditional) In the **New section** box, add a name for the section, then click **Create**.


   The view you selected is placed under the new section. You can move views between sections any time.
   Sections you create are visible only to you. Other users can create their own sections.

1. (Optional) Hover over the name of a section, click the **More** menu ![More menu](assets/more-icon.png), then click **Rename** to rename a section.

</div>
-->


