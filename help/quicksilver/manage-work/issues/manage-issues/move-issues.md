---
product-area: projects
navigation-topic: manage-issues
title: 문제 이동
description: 프로젝트와 작업 간에 문제를 이동할 수 있습니다.
author: Alina
feature: Work Management
exl-id: 8ab9be3e-0412-43d9-ad1e-75c43613fa82
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: https://experienceleague.adobe.com/lGDC7Da-QD5o3ItkgZ96T2el-yLo-j1hzzzMz0cj5mw
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: b91c0848-76c4-4da4-8b81-3aade0518dd0
    internal-label: Tasks
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fed1ff5e6a3993384f8c2e72b5b84865af83f955
workflow-type: tm+mt
source-wordcount: '1054'
ht-degree: 2%
---
# 문제 이동

<!--Audited: 12/2024-->

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

다음 개체 간에 문제를 이동할 수 있습니다.

* 프로젝트에서 다른 프로젝트로
* 동일한 프로젝트 또는 다른 프로젝트의 작업에서 다른 작업으로
* 작업에서 프로젝트 또는 다른 프로젝트로
* 프로젝트에서 동일한 프로젝트의 작업 또는 다른 프로젝트의 작업으로

## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오. 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 패키지</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront 라이선스</td> 
   <td> 
   <ul><li>기여자 이상</li>
   <li>프로젝트의 문제 섹션에서 문제를 이동하려면 가볍게 이상을 사용하십시오</li></ul>
   또는:
   <ul>   <li><p>요청 이상</p></li>
   <li><p>프로젝트의 문제 섹션에서 문제를 이동하려면 라이선스 이상을 검토하십시오.</p></li></ul>   
     </td> 
  </tr> 
  <tr> 
   <td role="rowheader">액세스 수준 구성</td> 
   <td> <p>문제에 대한 액세스 편집</p> <p>프로젝트 및 작업에 대한 보기 또는 상위 액세스 권한</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">개체 권한</td> 
   <td> <p>문제에 대한 권한 관리</p> <p>문제를 추가할 수 있는 권한과 함께 문제를 이동할 항목에 권한을 부여합니다.</td> 
  </tr> 
 </tbody> 
</table>

*자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

<!--
Old:

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan</td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license*</td> 
   <td> <p>New:</p> 
   <ul><li>Contributor or higher</li>
   <li>Light or higher to move issues in the Issues section of a project</li></ul>
   <p>Current:</p>
   <ul>
   <li><p>Request or higher</p></li>
   <li><p>Review or higher license to move issues in the Issues section of a project.</p></li></ul>   
     </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Access level configurations</td> 
   <td> <p>Edit access to Issues</p> <p>View or higher access to Projects and Tasks</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Object permissions</td> 
   <td> <p>Manage permissions to the issue</p> <p>Contribute permissions to the item where you are moving the issue with the ability to Add Issues.</td> 
  </tr> 
 </tbody> 
</table>
-->

## 문제 이동에 대한 고려 사항

문서가 포함되어 있거나 요청 대기열과 연관된 문제를 이동할 때 다음 사항을 고려하십시오.

* 시스템 또는 그룹 관리자는 설정 영역에서 사용자가 작업 및 기록된 시간 문제를 이동할 수 있도록 허용 기본 설정을 구성하는 방법에 따라 기록된 시간이 있는 문제를 이동하지 못하도록 할 수 있습니다. 자세한 내용은 [시스템 전체 작업 및 문제 환경 설정 구성](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/set-task-issue-preferences.md)을 참조하십시오.

* **문제가 요청 대기열과 연결되어 있는 경우:** 문제를 다른 개체로 이동했을 때 문제가 요청 대기열과 연결되어 있으면 이동된 문제는 첫 번째 문제가 발생한 원래 대기열과 더 이상 연결되지 않습니다.
* **문서가 문제에 첨부되어 있을 때:** 문제를 다른 개체로 옮기면 문제에 문서가 첨부되어 있을 때 문서, 해당 버전 및 증명도 새 문제로 이동합니다. 문서와 연결된 모든 승인이 이동되지 않습니다.
* **문제가 문서 또는 폴더에 연결되어 있는 경우:** 문서 또는 폴더가 Google Drive와 같은 서드파티 서비스에 연결되어 있는 문제를 이동하면 문서에 대한 링크가 문제와 함께 이동합니다.
* **저장소 형식이 다른 프로젝트 간 문제를 이동할 때**: 기존 Workfront 저장소 프로젝트에서 Adobe 클라우드 저장소 프로젝트로 문제를 이동할 수 있습니다. Adobe 클라우드 스토리지 프로젝트에서 레거시 Workfront 스토리지 프로젝트로 문제를 이동할 수 없습니다. Workfront 인스턴스에 두 가지 유형의 문서 저장소가 모두 없을 수 있습니다.

  자세한 내용은 [Adobe 클라우드 스토리지의 차이점](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)에서 [개체 이식성](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-portability)을 참조하십시오.

* **문제를 기존 Workfront 저장소 프로젝트에서 Adobe 클라우드 저장소 프로젝트로 이동할 때**:

  * 주석, 사용자 정의 필드 및 할당은 문제와 함께 이동합니다.
  * 문서, 파일 폴더, 증명 및 승인 워크플로는 원래 프로젝트에 유지됩니다.
  * 작업 승인 및 해결 중 오브젝트 링크가 제거됩니다.
  * 댓글에 대한 문서 첨부 파일은 제거됩니다.

  Workfront은 해당 이름이 Adobe 클라우드 스토리지 이름 지정 규칙을 따르지 않는 경우 문제의 이름을 자동으로 바꿉니다.

  자세한 내용은 [Adobe 클라우드 스토리지의 차이점](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md)에서 [개체 이름 지정 규칙](/help/quicksilver/review-and-approve-work/adobe-cloud-storage-whats-different.md#object-naming-rules)을 참조하십시오.

## 목록에서 문제 이동

문제 목록 또는 문제 보고서에서 하나 이상의 문제를 이동할 수 있습니다.

1. 이동할 문제가 포함된 프로젝트로 이동합니다.

   또는

   문제 보고서로 이동합니다.

1. 프로젝트로 이동하기로 선택한 경우 왼쪽 패널에서 **문제**&#x200B;를 클릭합니다.
1. 이동할 문제를 선택하고 문제 목록의 맨 위에서 **추가 메뉴**&#x200B;를 클릭한 다음 **이동**&#x200B;을 클릭합니다.

   ![링크로 복사 및 이동](assets/copy-and-move-to-links-for-issue-in-a-list-nwe-350x119.png)

1. 2단계부터 [단일 문제 이동](#move-a-single-issue) 섹션에 설명된 대로 문제를 계속 이동합니다.

## 단일 문제 이동 {#move-a-single-issue}

문제를 볼 때 한 가지 문제를 이동할 수 있습니다.

### 단일 문제 이동

1. 이동할 문제로 이동하여 문제 이름 오른쪽에 있는 **기타** 메뉴 ![기타 메뉴](assets/more-icon.png)를 클릭한 다음 **이동**&#x200B;을 클릭합니다.

   ![문제 수준에서 이동](assets/nwe-move-at-issue-level-highlighted-350x579.png)

   **문제 이동** 상자가 표시됩니다.

   ![문제 상자 이동](assets/move-issue-box-nwe-350x280.png)

1. **대상 프로젝트 선택** 섹션에서 문제를 이동할 프로젝트의 이름을 지정합니다. 현재 프로젝트의 이름이 기본적으로 표시됩니다.

   >[!TIP]
   >
   >100개의 프로젝트만 목록에 표시됩니다.

1. (조건부) 프로젝트로 문제를 이동할 수 있는 액세스 권한이 없는 경우 **액세스 요청**&#x200B;을 클릭합니다.
1. (조건부) 대상 프로젝트의 작업 중 하나에 문제를 추가할 수 있는 액세스 권한이 있는 경우 액세스 요청 없이 선택한 대상 프로젝트에서 문제를 계속 이동합니다.

   ![문제 이동 및 액세스 요청](assets/move-issue-request-access-from-project-nwe-350x118.png)

   >[!TIP]
   >
   >Workfront 관리자가 이러한 프로젝트에 문제를 추가할 수 없도록 방지하면 선택한 프로젝트가 승인 보류 중, 완료 또는 정지된 경우에도 유사한 메시지가 표시됩니다. 자세한 내용은 [시스템 전체 프로젝트 환경 설정 구성](../../../administration-and-setup/set-up-workfront/configure-system-defaults/set-project-preferences.md)을 참조하십시오.

1. (선택 사항) **옵션** 섹션에서 아래 표에 나열된 항목 중 하나를 선택 해제하여 이동된 문제에서 해당 항목을 제거합니다. 기본적으로 모든 옵션이 선택되어 있습니다.

   >[!IMPORTANT]
   >
   >옵션 목록에서 항목을 선택 해제하면 데이터가 손실됩니다. 기존 문제의 정보는 제거되며 복구할 수 없습니다.

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">모두 선택</td> 
      <td>새 위치로 이동할 때 문제에서 모든 정보를 제거하려면 이 옵션을 선택 취소합니다. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">할당</td> 
      <td>문제에 할당된 사용자, 작업 역할 또는 팀을 제거합니다.</td> 
     </tr> 
     <tr> 
      <td role="rowheader">진행</td> 
      <td>문제가 있는 경우 완료율을 제거합니다. </td> 
     </tr> 
     <tr> 
      <td role="rowheader"><p>문서</p></td> 
      <td> <p>문서 버전, 연결된 문서 및 폴더를 포함하여 문서 탭의 모든 항목을 제거합니다.

   <b>참고</b>

   문제와 함께 문서를 이동하지 않도록 선택하면 문서가 삭제되고 30일 동안 휴지통에 보관됩니다. 관리자는 이를 복원할 수 있으며 이동된 문제에 대해 복원됩니다.

   문제를 이동한 후 삭제하면 복원된 문서가 복원한 관리자의 사용자 페이지에 있는 문서 영역에 배치됩니다.
   <br> </p>
   <p>기존 Workfront 스토리지 프로젝트에서 Adobe 클라우드 스토리지 프로젝트로 문제를 이동하면 이 옵션의 선택을 해제하고 사용할 수 없습니다. 문서는 원래 프로젝트에 유지됩니다.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">권한</td> 
      <td>문제가 공유되는 엔티티를 제거합니다. </td> 
     </tr> 
     <tr> 
      <td role="rowheader">업데이트</td> 
      <td>문제의 업데이트 섹션에서 주석을 제거합니다.</td> 
     </tr> 
    </tbody> 
   </table>


1. (선택 사항) **작업 선택** 섹션에서 문제를 이동할 작업을 선택합니다.
1. 목록에서 여러 문제를 선택한 경우 **문제 이동** 또는 **문제 이동**&#x200B;을 클릭합니다.

   이동된 문제가 지정된 프로젝트에 추가됩니다.




