---
product-area: requests
navigation-topic: create-requests
title: 요청 생성 및 제출
description: 계획된 작업은 Adobe Workfront에서 프로젝트 및 작업으로 표시됩니다. 그러나 무작위 요청의 형태로 계획되지 않은 작업이 언제든지 들어올 수 있는 환경에서 작업할 수 있습니다. Workfront은 요청 대기열 을 사용하여 이러한 유형의 환경을 수용하는 워크플로를 제공합니다.
author: Alina
feature: Work Management
exl-id: 8b023a3d-326d-4d63-9e1e-8171553a9e23
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/6meiGiiAKIASHWC5a8p7WnQ9W1JY0xL71LsUqbAAukY
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
  - id: d87de1f9-8e24-4c4d-aa4c-a403075091a1
    internal-label: Custom forms
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0fb59b076246dd328033f7e30c33249676749018
workflow-type: tm+mt
source-wordcount: '2953'
ht-degree: 1%
---
# 요청 만들기 및 제출

<!--Audited: 03/2026-->

<!--
<p>(NOTE: Linked to the UI - do not change/ remove; THIS IS NOW SPLIT IN THREE ARTICLES>> MAKE SURE THE TRANSITION TO THE OTHER TWO IS CLEAR SINCE THIS IS LINKED TO UI)</p>
<p>(NOTE: this article is linked from Submitting Workfront Requests from Salesforce) </p>
-->

<span class="preview">이 페이지에서 강조 표시된 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다. 미리보기에 릴리스된 후 빠른 릴리스를 활성화한 고객을 위해 프로덕션 환경에서도 매월 동일한 기능을 사용할 수 있습니다. </span>

<span class="preview">빠른 릴리스에 대한 자세한 내용은 [조직의 빠른 릴리스 사용 또는 사용 안 함](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)을 참조하세요. </span>

계획된 작업은 Adobe Workfront에서 프로젝트 및 작업으로 표시됩니다. 그러나 요청 형태로 계획되지 않은 작업이 언제든지 들어올 수 있는 환경에서 작업할 수 있습니다. Workfront은 요청 대기열 을 사용하여 이러한 유형의 환경을 수용하는 워크플로를 제공합니다.

요청 대기열에서 요청을 만든 후 완료할 요청을 할당하거나 작업 또는 프로젝트로 전환할 수 있습니다.\
문제를 작업 또는 프로젝트로 전환하는 방법에 대한 자세한 내용은 문서 [Adobe Workfront의 문제 전환 개요](../../../manage-work/issues/convert-issues/convert-issues.md)를 참조하십시오.

다음과 같은 방법으로 Workfront 요청을 만들 수 있습니다.

* 이 문서에 설명된 대로 처음부터.
* 초안에서. 자세한 내용은 [초안에서 요청 만들기](../../../manage-work/requests/create-requests/create-requests-from-drafts.md)를 참조하십시오.
* 기존 요청에서 복사본을 복사하고 제출합니다. 자세한 내용은 [요청 복사 및 제출](../../../manage-work/requests/create-requests/copy-and-submit-requests.md)을 참조하십시오.

회사에서 Adobe Workfront Planning을 구입한 경우 다음과 같은 방법으로 처음부터 Workfront Planning 요청을 만들 수도 있습니다.

* Workfront Planning 요청 양식에 대한 링크에서

* Workfront의 요청 영역에 있는 Workfront Planning 요청 양식에서 가져올 수 있습니다.

Planning 요청은 Workfront Planning에서 레코드를 생성합니다.

자세한 내용은 이 문서의 [Workfront Planning 요청 양식을 사용하여 요청 만들기](#create-requests-using-a-workfront-planning-request-form) 섹션을 참조하십시오.

이 문서에서는 Workfront 요청 대기열을 사용하여 Workfront 요청을 만들고 제출하는 방법에 대해 설명합니다.

## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 패키지</td> 
   <td> <p>모든 Workfront 또는 워크플로우 패키지</p>
   <p>Planning 요청을 생성하려면 Adobe Workfront Planning 패키지가 있어야 합니다.</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront 라이선스</td> 
   <td> <p>Workfront 기여자 이상</p>
   <p>Workfront 요청 이상</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">액세스 수준 구성</td> 
   <td> <p>문제에 대한 액세스 편집</p>  </td> 
  </tr>  
 </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 요청 대기열 사용을 위한 사전 요구 사항

이 섹션의 정보는 Workfront 요청 대기열을 참조합니다. Planning 요청 양식에 대한 자세한 내용은 [Adobe Workfront Planning에서 요청 양식 만들기 및 관리](/help/quicksilver/planning/requests/create-request-form.md)를 참조하십시오.

Workfront 관리자는 이 기능을 사용하려면 먼저 요청 대기열을 만들어 사용자가 사용할 수 있도록 해야 합니다. 플래너 라이선스를 가지고 있고 프로젝트에 대한 편집 액세스 권한 및 특정 프로젝트에 대한 관리 권한을 가진 사용자는 요청 대기열을 만들 수도 있습니다.

요청 대기열을 만드는 방법에 대한 자세한 내용은 문서 [요청 대기열 만들기](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md)를 참조하십시오.

Workfront 관리자는 요청 대기열의 다음 구성 요소를 만들어야 합니다.

* 도움말 요청 대기열로 게시된 현재 상태의 프로젝트.
* 대기열 주제.\
  자세한 내용은 문서 [대기열 주제 만들기](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md)를 참조하십시오.

* 라우팅 규칙.\
  자세한 내용은 문서 [라우팅 규칙 만들기](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md)를 참조하십시오.

* (선택 사항) 주제 그룹.\
  자세한 내용은 문서 [주제 그룹 만들기](../../../manage-work/requests/create-and-manage-request-queues/create-topic-groups.md)를 참조하십시오.

* (선택 사항) 사용자 정의 양식을 요청합니다.\
  자세한 내용은 문서 [사용자 정의 양식 만들기](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)를 참조하십시오.

* (선택 사항) 승인 프로세스를 요청합니다.\
  자세한 내용은 문서 [작업 항목에 대한 승인 프로세스 만들기](../../../administration-and-setup/customize-workfront/configure-approval-milestone-processes/create-approval-processes.md)를 참조하십시오.

## Workfront 웹 앱에서 요청 만들기 및 초안 생성

Workfront 웹 앱에서 요청을 만들면 Workfront은 요청을 제출하기 전에 초안으로 저장합니다. Workfront은 요청 대기열을 선택하고 해당 정보를 입력하는 즉시 초안을 만듭니다.

요청을 계속 제출하거나, 가능한 한 많은 정보를 작성하고 다른 곳으로 이동하여 나중에 완료할 수 있습니다. Workfront은 사용자가 시작한 초안 요청을 저장합니다.

다음 요청 경험의 다음 영역에서 초안 요청을 찾을 수 있습니다.

* 새 요청 경험: 요청 목록입니다. 초안은 초안 상태의 요청입니다.
* 레거시 요청 경험: 요청 목록의 임시 폴더.

>[!IMPORTANT]
>
>초안으로 작업할 때 다음 사항을 고려하십시오.
>
>* Workfront은 서드파티 애플리케이션에서 요청을 제출할 때 초안 요청을 생성하지 않습니다(예: Workfront으로 이메일 전송 또는 다른 애플리케이션을 사용하여 요청 생성). Workfront 웹 앱 외부에서 요청을 제출하면 요청이 제출됨 섹션에 저장됩니다.
>* 요청 대기열의 구조가 변경되면 더 이상 기존 초안에 액세스할 수 없습니다. 예를 들어 대기열 주제를 제거하거나 주제 그룹을 추가하는 경우 저장된 초안에 더 이상 액세스할 수 없습니다.
>
>* 초안은 삭제되지 않습니다. 제출 후 제출된 요청이 되거나 삭제될 때까지 Workfront에 보관됩니다.

기존 초안에서 요청을 만드는 방법에 대한 자세한 내용은 [초안에서 요청 만들기](../../../manage-work/requests/create-requests/create-requests-from-drafts.md)를 참조하십시오. 요청 초안 삭제에 대한 자세한 내용은 [제출된 요청 또는 요청 초안 삭제](../../../manage-work/requests/create-requests/delete-request-draft.md)도 참조하십시오.

Workfront 웹 앱에서 요청을 만들려면 다음 작업을 수행하십시오.

{{step1-to-requests}}

1. (선택 사항 및 조건부) 화면 오른쪽 상단의 **새 경험으로 전환** 설정을 선택합니다.

1. (조건부) 기존 요청 경험을 사용하는 경우 페이지의 오른쪽 상단에 있는 **새 요청**&#x200B;을 클릭합니다.

   >[!TIP]
   >
   >* 요청 영역의 섹션에서 새 요청 옵션에 액세스할 수 있습니다.
   >* 문제를 만들 수 있는 액세스 권한이 없는 경우 새 요청 옵션이 흐리게 표시됩니다.

   **새 요청** 상자가 열립니다.

1. (조건부) 새 경험으로 전환한 경우 다음 중 하나를 수행합니다.

   * Workfront 요청 대기열 경로 또는 양식 중 하나를 선택합니다
   * 페이지 상단의 대화 상자를 클릭합니다
   * <span class="preview">미리 보기 환경에서 대화 상자에서 **요청**&#x200B;을 클릭합니다.</span>

     대화 상자를 클릭하면 가장 최근에 사용된 큐 및 양식을 먼저 표시하는 드롭다운이 나타납니다. 목록에서 하나를 선택하거나 입력을 시작하고 대기열 또는 양식이 나타나면 선택합니다.

     >[!TIP]
     >
     >이 목록에는 Workfront 요청 대기열과 Workfront Planning 요청 양식이 모두 포함되어 있습니다.

1. (조건부) 새 경험으로 전환한 경우 주제 그룹 및 대기열 주제를 선택하고 양식을 계속 업데이트합니다.

   기존 경험에서 **요청 유형** 필드 내부를 클릭하고 다음 중 하나를 수행합니다.

   * **최근 경로** 섹션에서 요청 대기열을 여는 데 최근에 사용한 경로를 선택합니다. 경로에는 요청 대기열, 주제 그룹 및 최근에 제출한 대기열 주제가 포함됩니다. 기본적으로 마지막 세 개의 경로가 표시됩니다.

     >[!NOTE]
     >
     >Workfront은 사용자가 실제로 요청을 제출한 경우에만 경로를 저장합니다. 초안 요청에 대한 경로는 생성되지 않습니다.

     ![새 요청을 입력할 때 최근 경로 및 요청 큐 목록](assets/list-of-recent-paths-and-request-queues-when-entering-new-request-nwe-350x295.png)

   * **요청 큐** 섹션에서 요청 큐를 선택하십시오.
   * 이전에 액세스한 경로에 속하는 키워드를 입력하여 요청 대기열을 검색합니다.

     예를 들어 &quot;Location&quot;이라는 주제 그룹과 &quot;Remote&quot;라는 대기열 주제가 있는 &quot;Help Desk&quot;라는 요청 대기열이 있는 경우 &quot;remote&quot;를 입력하면 경로의 모든 요소에 &quot;remote&quot;가 포함된 모든 요청 대기열이 표시됩니다.

     >[!TIP]
     >
     >특수 문자가 포함된 이름을 입력하면 문자를 입력하지 않아도 요청 대기열, 대기열 주제 또는 주제 그룹이 표시됩니다.

     ![강조 표시된 결과가 있는 요청 큐 검색 결과](assets/request-queue-search-findings-with-highlighted-results-350x210.png)

     사용 가능한 요청 대기열 및 최근 경로 목록은 결과에 강조 표시된 키워드가 포함된 경로만 포함하도록 동적으로 업데이트됩니다.

     검색 결과가 다음 영역 아래에 표시됩니다.

     <table style="table-layout:auto"> 
      <col> 
      <col> 
      <tbody> 
       <tr> 
        <td role="rowheader">요청 대기열</td> 
        <td>이름에 키워드가 포함된 요청 큐</td> 
       </tr> 
       <tr> 
        <td role="rowheader">경로 요청</td> 
        <td> <p>요소 이름에 키워드가 포함된 경로(요청 대기열, 주제 그룹, 대기열 주제 포함)</p> </td> 
       </tr> 
      </tbody> 
     </table>

   >[!TIP]
   >
   >* 처음 200개의 요청 대기열은 기본적으로 알파벳 순서로 표시됩니다.
   >* 요청 대기열의 이름은 도움말 요청 대기열로 게시된 프로젝트의 이름입니다.
   >* 선택한 요청 대기열로 구성된 프로젝트에 대한 설명이 요청 대기열 이름의 오른쪽에 표시됩니다.
   >   
   >프로젝트를 도움말 요청 대기열로 게시하는 방법에 대한 자세한 내용은 문서 [요청 대기열 만들기](../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md)를 참조하십시오.

1. (조건부) 새 요청 경험에서 요청을 제출하고 조직에서 AI에서 제공하는 **양식 채우기**&#x200B;를 허용하는 경우 문서, 전자 메일 또는 다른 개체(프로젝트, 작업 또는 문제)에 대한 링크를 프롬프트로 업로드할 수 있습니다. AI는 이러한 항목을 사용하여 양식을 채우며 요청을 제출하기 전에 AI 제안을 수락하거나 거부할 수 있습니다.


   지침은 [AI에서 제공하는 양식 채우기를 사용하여 프롬프트 또는 문서를 사용하여 요청을 채우는 방법](/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md)을 참조하십시오.

1. **새 요청** 양식에서 다음 중 하나를 수행합니다.

   * (조건부) 요청 유형 필드 아래에 표시되는 통지 메시지에서 사용 가능한 초안을 선택합니다.

     이 영역은 초안을 제출하지 않고 이전에 저장한 경우에만 표시됩니다.

     기본적으로 세 개의 다른 대기열 주제의 최신 초안이 표시됩니다.

     ![새 요청 영역이 제거된 후 새 초안](assets/new-drafts-after-new-request-area-was-removed-350x162.png)

   * 선택한 큐에 새 요청 입력을 시작합니다.

     새 요청에 대한 정보를 입력하고 요청 이름을 제목 필드에 지정한 후 새 초안이 **초안** 섹션에 자동으로 저장됩니다.

1. (선택 사항) 요청 대기열에 주제 그룹이 포함된 경우 첫 번째 드롭다운 필드에서 주제 그룹의 이름을 선택합니다. 그렇지 않으면 대기열 주제를 선택합니다.

   >[!TIP]
   >
   >주제 그룹 또는 대기열 주제 위로 마우스를 가져가면 오른쪽에 설명 필드가 표시됩니다. 여기에는 주제 그룹 또는 대기열 주제에 대한 추가 정보가 포함되어 있습니다.
   >
   >
   >![요청을 제출할 때 대기열 주제에 대한 설명 표시](assets/show-description-on-queue-topic-when-submitting-request-nwe-350x81.png)
   >

   요청 대기열에 최대 10개의 주제 그룹 계층을 구축할 수 있습니다.\
   주제 그룹을 만드는 방법에 대한 자세한 내용은 문서 [주제 그룹 만들기](../../../manage-work/requests/create-and-manage-request-queues/create-topic-groups.md)를 참조하십시오. 대기열 주제 만들기에 대한 자세한 내용은 문서 [대기열 주제 만들기](../../../manage-work/requests/create-and-manage-request-queues/create-queue-topics.md)를 참조하십시오.

   >[!TIP]
   >
   >초안 또는 이전 경로를 선택한 경우 주제 그룹 및 대기열 주제가 이미 선택되어 있습니다. 필요한 경우 다른 항목을 선택할 수 있습니다.

1. Workfront 관리자가 프로젝트의 **큐 세부 정보** 하위 탭의 **새 문제 필드** 섹션에서 활성화한 필드에 따라 새 요청을 제출할 때 다음 필드 중 하나를 찾을 수 있습니다.

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader"><strong>제목</strong> </td> 
      <td>요청의 이름을 지정합니다. 필수 필드입니다.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>설명</strong> </td> 
      <td>요청에 대한 설명을 지정합니다.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>URL</strong> </td> 
      <td> <p>요청과 관련될 수 있는 URL을 지정하십시오.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>우선 순위</strong> </td> 
      <td> <p>요청에 대한 우선 순위를 지정합니다. 우선 순위는 이 요청이 얼마나 빨리 해결되어야 한다고 생각하는지를 정의해야 합니다. 기본 옵션은 다음과 같습니다. </p> 
       <ul> 
        <li>없음</li> 
        <li>낮음 </li> 
        <li>일반</li> 
        <li>높음</li> 
        <li>긴급</li> 
       </ul> <p>시스템 관리자는 우선 순위 이름을 수정할 수 있습니다.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>심각도</strong> </td> 
      <td> <p>요청에 대한 심각도를 지정하십시오. 심각도는 이 요청이 제시간에 해결되지 않을 경우 작업에 미치는 영향을 정의해야 합니다. 기본 옵션은 다음과 같습니다.</p> 
       <ul> 
        <li>표시용</li> 
        <li>혼란 야기</li> 
        <li>해결 방법이 있는 버그</li> 
        <li>해결 방법이 없는 버그</li> 
        <li>치명적인 오류</li> 
       </ul> <p>시스템 관리자는 심각도 이름을 수정할 수 있습니다.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>기본 연락처</strong> </td> 
      <td>사용자가 요청과 관련된 모든 질문을 처리할 수 있으므로 요청의 기본 연락처는 기본적으로 귀하에게 제공됩니다. 그러나 다른 Workfront 사용자로 변경할 수 있습니다.</td> 
     </tr> 
     <tr data-mc-conditions="QuicksilverOrClassic.Quicksilver"> 
      <td role="rowheader"><strong>할당</strong> </td> 
      <td> <p><span>요청을 할당할 활성 사용자, 작업 역할 또는 팀의 이름을 지정하십시오.</span> </p> <p>한 팀만 지정할 수 있습니다.</p>

   <p> 요청 대기열이 설정된 방법에 따라 세 가지 리소스 모두 대신 하나 또는 두 가지 유형의 리소스만 요청에 할당할 수 있습니다(예: 사용자에게 요청을 할당할 수 있을 수도 있음).</p>

   <p>라우팅 규칙도 요청 대기열에 연결되어 있으며 자동으로 요청을 다른 유형의 리소스(예: 팀)로 라우팅하는 경우 요청을 제출할 때 수동으로 지정하는 엔티티(사용자)와 라우팅 규칙에 지정된 리소스(팀) 모두에 요청이 할당됩니다. </p>

   <p> 자세한 내용은 다음 문서를 참조하십시오.</p> 
      <ul> 
      <li> <p><a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">요청 큐 만들기</a> </p> </li> 
      <li> <p><a href="../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md" class="MCXref xref">라우팅 규칙 만들기</a> <br> </p> </li> 
      </ul> </p>

   <p><span>요청 대기열을 자동으로 적절한 리소스로 라우팅할 수 있도록 라우팅 규칙을 사용하는 것이 좋습니다.</span> </p> </td> 
     </tr>

   <tr> 
      <td role="rowheader"><strong>계획된 시간</strong> </td> 
      <td> <p>이 요청을 완료하는 데 걸리는 시간을 예상합니다.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>계획된 시작 일자</strong> </td> 
      <td> <p>이 요청에 대한 작업을 시작해야 하는 날짜를 지정합니다.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>계획된 완료 일자</strong> </td> 
      <td>이 요청을 해결할 날짜를 지정합니다.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>상태</strong> </td> 
      <td>새 요청의 기본 상태는 "신규"입니다. 시스템 관리자가 이 상태의 이름을 변경했을 수 있습니다. 이 드롭다운 메뉴에서 상태를 다른 것으로 변경할 수도 있습니다.</td> 
     </tr> 
     <tr> 
      <td role="rowheader"><strong>문서</strong> </td> 
      <td> <p>요청에 문서를 추가합니다. </p> <p> 요청 대기열을 설정한 방법에 따라 문서 섹션이 사용자 정의 필드의 앞 또는 뒤에 표시될 수 있습니다. </p> <p>Workfront에 업로드하는 문서는 초안 요청에서 24시간 동안 저장됩니다. 그 후에는 초안을 편집하고 제출하기 위해 돌아갈 때 다시 첨부해야 합니다. 외부 드라이브에서 연결된 문서는 초안에 영구적으로 저장됩니다. </p> 
      <p>Workfront 관리자가 환경에 대해 선택한 문서 스토리지 유형에 따라 요청에 첨부된 문서가 다음에 추가됩니다.</p>
      <ul><li>Workfront 저장소를 사용하는 요청의 경우 문서가 새로 생성된 요청의 문서 섹션에 추가됩니다.</li>
      <li>Adobe 클라우드 스토리지를 사용하는 요청의 경우 문서가 요청과 동일한 이름으로 새로 생성된 폴더에 추가되고 제출 프로세스 중에 요청에 자동으로 추가됩니다. </li></ul>
      <p>Workfront 인스턴스에 두 가지 유형의 문서 저장소가 모두 없을 수 있습니다.</p>
      <p>문제 및 요청 스토리지 유형이 프로젝트에서 상속되었습니다. </p>
      <p>자세한 내용은 <a href="/help/quicksilver/manage-work/projects/manage-projects/manage-documents-on-projects.md">프로젝트 및 관련 개체에 대한 문서 관리 개요</a>를 참조하십시오.</p> 
      </td> 
     </tr> 
    </tbody> 
   </table>

1. (선택 사항) Workfront 관리자가 사용자 정의 양식을 요청 대기열 또는 대기열 주제와 연결한 경우 사용자 정의 양식 내에 필드를 지정합니다.

   사용자 정의 양식은 모든 Workfront 인스턴스에 대해 다릅니다.

1. (선택 사항 및 조건부) 자동으로 만들어진 초안을 삭제하려면 요청을 입력하는 동안 언제든지 [!UICONTROL **초안 삭제**]&#x200B;를 클릭합니다. 이렇게 하면 복구할 수 없는 초안이 삭제됩니다. 초안을 삭제하고 있음을 확인하는 확인 메시지가 표시됩니다.

1. (선택 사항) 작업을 되돌리고 초안을 유지하려면 확인 메시지에서 [!UICONTROL **실행 취소**]&#x200B;를 클릭합니다.

1. 다음 중 하나를 수행하십시오.

   * 요청을 제출할 준비가 되면 **제출**&#x200B;을 클릭합니다. 요청이 제출됨 섹션에 저장됩니다. 요청 대기열의 라우팅 규칙에 따라 이 요청은 요청 대기열로 지정된 프로젝트가 아닌 다른 프로젝트로 라우팅될 수 있습니다. 라우팅 규칙에 대한 자세한 내용은 [라우팅 규칙 만들기](../../../manage-work/requests/create-and-manage-request-queues/create-routing-rules.md)를 참조하세요.

     또는

     아직 제출할 준비가 되지 않았으며 나중에 다시 돌아와서 완료할 수 있는 경우 **닫기**&#x200B;를 클릭합니다. 요청이 초안 섹션에 저장되었으며, 다음에 이 요청 대기열에 대한 요청을 제출할 때 사용할 수 있습니다.

     ![새 요청에 대한 초안 제출, 닫기, 삭제 단추](assets/nwe-submit-close-discard-draft-buttons-on-new-request-350x340.png)

   요청을 제출하면 초안이 자동으로 삭제되고 복원할 수 없습니다.

   기존 경험을 사용할 때 제출된 요청은 요청 영역의 **제출됨** 섹션에 나열됩니다. 새 경험을 사용하는 경우 Workfront 제출 요청이 요청 목록에 표시됩니다.

   >[!NOTE]
   >
   >새 요청 경험의 요청 목록과 관련하여 다음 사항을 고려하십시오.
   >
   >* 객체 유형별로 목록을 필터링할 수 있습니다.
   >
   >* 초안은 제출된 요청과 동일한 목록에서 찾을 수 있습니다.

   수신 요청 처리에 대한 자세한 내용은 [작업 및 팀 요청 관리](../../../people-teams-and-groups/work-with-team-requests/manage-work-and-team-requests.md) 문서를 참조하십시오.

   제출된 요청 또는 초안 요청을 찾는 방법에 대한 자세한 내용은 [제출된 요청 보기](../../../manage-work/requests/create-requests/locate-submitted-requests.md)를 참조하십시오.

## Workfront 외부에서 요청 만들기

새 요청을 제출할 때 요청 대기열에 대한 직접 링크를 공유하고 다른 애플리케이션에 포함할 수 있습니다. 웹 또는 다른 애플리케이션에서 이 링크에 액세스하는 사용자는 활성 Workfront 계정으로 로그인하여 이 큐에 액세스하고 요청을 제출해야 합니다.

자세한 내용은 [요청 대기열에 대한 링크 공유](../../../manage-work/requests/create-requests/share-link-to-request-queue.md)를 참조하십시오.

## Workfront으로 이메일로 요청 만들기

요청 대기열이 이메일을 통해 요청을 수신하도록 설정된 경우 요청을 요청 대기열과 연관된 이메일 주소로 직접 이메일로 보낼 수 있습니다.

이메일의 본문이 요청 설명으로 추가됩니다.

>[!NOTE]
>
>요청이 Workfront을 입력하면 HTML 서식이 제거되지만 서명 및 기존 회신 스레드 컨텐츠는 제거되지 않고 요청 설명에 표시됩니다.

요청 대기열에서 전자 메일을 통해 요청을 받는 방법에 대한 자세한 내용은 [사용자가 문제를 요청 대기열 프로젝트에 전자 메일로 보낼 수 있도록 설정](../../../manage-work/requests/create-requests/enable-email-issues-into-projects.md)을 참조하십시오.

## Workfront 모바일 앱을 사용하여 요청 만들기

스마트폰에서 모바일 앱을 이용하여 요청을 제출할 수 있습니다. 새 요청을 만들어 웹 애플리케이션에서 볼 수 있는 액세스 권한이 있는 요청 대기열로 제출할 수 있습니다.

모바일 앱을 통해 요청을 제출하는 방법에 대한 자세한 내용은 다음 문서의 요청 섹션을 참조하십시오.

* [Android용 Adobe Workfront](../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/workfront-for-android.md#requests)
* [iOS용 Adobe Workfront](../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/workfront-for-ios.md#requests)

## 다른 응용 프로그램에서 요청 만들기

Workfront과 통합된 애플리케이션을 사용하여 요청을 제출할 수 있습니다.

* Workfront과 다른 애플리케이션 간에 사용자 정의 통합을 구축하여 다른 애플리케이션에서 Workfront에 요청을 제출할 수 있습니다.\
  사용자 지정 Workfront 통합에 대한 자세한 내용은 문서 [Adobe Workfront 통합](../../../administration-and-setup/configure-integrations/workfront-integrations-1.md)을 참조하십시오.

## Workfront Planning 요청 양식을 사용하여 요청 생성

Planning 요청 양식을 사용하여 Workfront Planning 요청을 추가할 수 있습니다. 요청 양식이 승인되거나 승인이 필요하지 않은 경우 Workfront Planning 요청을 추가하면 Planning 레코드가 생성될 수 있습니다.

Planning 요청을 제출하려면 조직에서 Workfront Planning 패키지를 구매해야 합니다.

자세한 내용은 다음 문서를 참조하십시오.

* [Adobe Workfront Planning에서 요청 양식 만들기 및 관리](/help/quicksilver/planning/requests/create-request-form.md).
* [레코드를 만들 수 있도록 Adobe Workfront Planning 요청을 제출](/help/quicksilver/planning/requests/submit-requests.md).

## 제출된 요청 찾기

제출된 요청 또는 초안 요청을 찾는 방법에 대한 자세한 내용은 [제출된 요청 보기](../../../manage-work/requests/create-requests/locate-submitted-requests.md)를 참조하십시오.
