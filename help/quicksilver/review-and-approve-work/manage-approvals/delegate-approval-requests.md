---
product-area: projects
navigation-topic: approvals
title: 승인 요청 위임
description: '승인 요청을 위임하면 다른 사용자에게 일정 기간 동안 요청을 승인하도록 지정할 수 있습니다(예: 휴가 중에 부재 중인 경우).'
author: Courtney
feature: Work Management, Digital Content and Documents
exl-id: 01b76dd5-98cb-4f0d-97ff-7e665f843a9c
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/NaHz1Kof1NTCYBST3qhAy-K8BQZKvqOoI1VCEyA2yXM'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b04e3dc0-3a59-45b1-aa02-b0b6d5f87eff
    internal-label: Approvals
  - id: c10f2e93-7a58-4212-aa24-684c265ebe76
    internal-label: Requests
  - id: ce22a157-dd2c-405f-b740-c2f204bb4c1a
    internal-label: Timesheets
  - id: f0dd7b45-76b5-49d4-afe3-39f436b6fbd3
    internal-label: Projects
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: b2851ec8394a87b9ea4c73950c170bcb73aeb2e1
workflow-type: tm+mt
source-wordcount: '1499'
ht-degree: 1%
---
# 승인 요청 위임

{{highlighted-preview}}

부재 중 할당된 작업을 임시로 위임할 수 있습니다. 작업 및 문제 할당을 위임하거나 승인 요청을 위임할 수 있습니다. 이 문서에서는 승인 요청을 위임하는 방법에 대해 설명합니다. 작업 및 문제 할당 위임에 대한 자세한 내용은 [작업 및 문제 위임](../../manage-work/delegate-work/how-to-delegate-work.md)을 참조하세요.

승인이 귀하에게 지정된 방식(귀하에게 직접 지정되었는지, 멤버인 팀이나 귀하의 작업 역할에 지정되었는지 여부에 상관없이 다음 유형의 승인을 위임할 수 있습니다.

* 프로젝트 승인
* 작업 승인
* 문제 승인
* <span class="preview">문서 승인</span>

타임시트, 문서 또는 증명 승인을 위임할 수 없습니다. <span class="preview">이제 미리 보기 환경에서 문서 승인을 위임할 수 있습니다. </span>

>[!NOTE]
>
>승인을 위임하기 위해 예약하는 날짜와 일치하지 않는 일이 없도록 사용자 프로필의 시간대가 예약의 시간대와 일치하는 것이 좋습니다. 자세한 내용은 다음 문서를 참조하십시오.
>
>* [일정 만들기](../../administration-and-setup/set-up-workfront/configure-timesheets-schedules/create-schedules.md)
>* [사용자 프로필 편집](../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md)
>

## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table style="table-layout:auto"> 
 <col> 
 </col> 
 <col> 
 </col> 
 <tbody> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront 패키지</p></td> 
   <td> <p>Any</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront 라이선스</p></td> 
   <td>
   <p>밝거나 높음</p>
   <p>검토 이상</p> 
   </td> 
  </tr> 
 </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 위임된 승인에 대한 사용자 액세스 이해

지정된 승인 기간 동안 승인 요청을 위임하는 사용자는 다음과 같은 기능을 갖습니다.

* 결정이 내려지지 않은 기존 승인 요청을 승인하거나 거부할 수 있음
* 지정된 기간 동안 수신된 새 승인 요청을 승인 및 거부할 수 있음
* 승인 대기 중인 오브젝트에 대한 보기 액세스 권한이 부여됨

  >[!NOTE]
  >
  >Adobe Workfront 관리자는 사용자가 특정 오브젝트 유형에 액세스하지 못하도록 제한할 수 있습니다. 사용자에게 객체 유형에 대한 액세스 권한이 없고 해당 유형에 대한 승인이 사용자에게 위임된 경우 사용자에게 객체에 대한 보기 액세스 권한이 없습니다. 그러나 사용자는 [작업 승인](../../review-and-approve-work/manage-approvals/approving-work.md)에 설명된 대로 **Home** 페이지에서 승인 요청을 승인하거나 거부할 수 있습니다.\
  >예를 들어 사용자 A는 그룹 A에 속합니다. Workfront 관리자가 그룹 A의 액세스 권한을 제한하여 이 그룹의 사용자가 Workfront 내의 작업을 볼 수 없도록 했습니다. 작업 승인 요청이 사용자 A에게 위임되면 사용자 A는 승인이 연관된 작업을 볼 수 없습니다. 하지만 사용자 A는 홈 페이지의 승인 요청을 승인하거나 거부할 수 있습니다.

  Workfront 관리자가 설정 내의 개체 유형에 대한 액세스를 제한하는 방법에 대한 자세한 내용은 [사용자 지정 액세스 수준 만들기 또는 수정](../../administration-and-setup/add-users/configure-and-grant-access/create-modify-access-levels.md)을 참조하십시오. 

승인 위임이 중단되거나 취소된 후 승인자로 지정된 사용자는 다음과 같습니다.

* 승인이 필요한 항목에 대한 작업을 승인할 수 있는 액세스 권한이 더 이상 없습니다.
* 작업 항목에 대한 보기 액세스 권한이 계속 있음\
  승인 위임을 통해 객체에 대한 보기 액세스 권한이 부여된 사용자는 승인 위임이 중지되거나 회수된 후에도 해당 보기 액세스 권한을 유지합니다. 승인이 위임되는 동안 사용자가 액세스할 수 있었던 객체에 대한 보기 액세스를 제거하려면 객체로 이동하여 객체에서 직접 액세스 권한을 제거해야 합니다.

<div class="preview">

## 미리보기에서 위임된 문서 승인에 대한 사용자 액세스 이해

위임 기간 동안 위임하는 사용자는 문서 승인에 대해 다음 작업을 수행할 수 있습니다.

* 기존 문서 승인에 대한 결정을 내리고 이미 결정한 요청을 포함하여 할당된 요청을 검토합니다.
* 새 문서 승인에 대한 결정을 내리고 위임 기간 동안 받은 요청을 검토합니다.
* 승인 대기 중인 문서를 봅니다.
* 내 승인 위젯, 문서 세부 정보 페이지 또는 요약 패널에서 작업을 수행합니다.

사용자는 역할에 사용할 수 있는 작업만 수행할 수 있습니다.

* 승인자인 경우 승인, 변경 사항 포함 승인 또는 작업 필요 를 선택할 수 있습니다.
* 검토자의 경우 검토 완료를 선택할 수 있습니다. 그들은 문서에 대한 승인 결정을 내릴 수 없습니다.

사용자가 결정하는 결정은 사용자의 결정에 포함되므로 문서 승인은 사용자가 없는 동안 계속 이동합니다. 돌아올 때 해당 결정을 검토하고 필요한 경우 이를 변경하거나 취소할 수 있습니다.

승인 작업 과정에서 위임된 결정에는 두 이름이 모두 표시되므로 사용자를 대신하여 각 결정을 내린 사용자를 볼 수 있습니다.

위임이 중지되면 위임한 사용자는 이미 열어 둔 검토를 포함하여 문서 승인에 대한 결정을 더 이상 내리거나 변경할 수 없습니다. 위임을 통해 액세스 권한을 받은 문서에 대한 보기 액세스 권한을 유지합니다. 이 액세스 권한을 제거하려면 각 문서에서 해당 액세스 권한을 제거합니다.

>[!IMPORTANT]
>
>증명 승인에는 적용되지 않습니다. 증명 승인을 위임할 수 없으며 문서 승인을 위임받은 사용자에게 증명 승인에 대한 액세스 권한이 없습니다.


</div>

## 다른 사용자에게 승인 위임 {#delegate-your-approvals-to-another-user}

승인이 귀하에게 지정된 방식(귀하에게 직접 지정되었는지, 멤버인 팀이나 귀하의 작업 역할에 지정되었는지 여부에 상관없이 다음 유형의 승인을 위임할 수 있습니다.

* 프로젝트 승인
* 작업 승인
* 문제 승인
* <span class="preview">문서 승인</span>

타임시트, 문서 또는 증명 승인을 위임할 수 없습니다. <span class="preview">이제 미리 보기 환경에서 문서 승인을 위임할 수 있습니다.</span>

승인을 위임할 때는 다음 사항을 고려하십시오.

* 승인을 위임하면 모든 승인이 위임됩니다. 개별 승인 요청을 위임할 수 없습니다.
* 한 명의 사용자에게만 승인을 위임할 수 있으며 여러 사용자에게 동시에 승인을 위임할 수 없습니다.\
  모든 프로젝트, 작업, 문제 및 <span class="preview">문서</span>에 대한 모든 승인이 지정한 사용자에게 위임됩니다.
* 최대 5명의 사용자가 동일한 사용자에게 동시에 승인을 위임할 수 있습니다. 즉, 한 명의 사용자를 동시에 5명 이상의 사용자에 대한 임시 승인자로 지정할 수 없다.
* 승인과 관련된 활동이 업데이트 > 시스템 활동 탭에 표시됩니다. 승인을 위임하는 사용자와 승인을 위임받는 사용자 모두 승인 활동과 관련된 이메일 알림을 받습니다.


### 홈 영역에서 승인 위임


다른 사용자에게 승인을 위임하려면 다음 작업을 수행하십시오.

1. 오른쪽 상단의 **[!UICONTROL 주 메뉴]** ![주 메뉴 아이콘](assets/main-menu-icon.png)을 클릭한 다음 **[!UICONTROL 홈]**&#x200B;을 클릭합니다.
1. (조건부) **사용자 지정**&#x200B;을 클릭하여 **내 승인** 위젯을 추가합니다.
1. 내 승인 위젯으로 이동한 다음 **내 승인 위임**&#x200B;을 클릭합니다.

   >[!NOTE]
   >
   >Workfront 관리자는 설정 영역에서 승인 위임을 비활성화할 수 있습니다. 승인 위임이 비활성화된 경우 승인 위임 버튼이 표시되지 않습니다.

   ![홈에서 승인 위임](assets/delegate-approvals-home.png)

1. 내 승인 위임 섹션에 다음 정보를 지정합니다.

   * **이름**: 승인을 위임할 사용자의 이름을 입력한 다음 드롭다운 메뉴에 표시될 때 이름을 클릭합니다.
   * **시작 날짜**: 전달할 승인 날짜를 선택하십시오. 선택한 날짜의 오전 12시에 전송이 시작됩니다.\
     시작 날짜는 현재 날짜이거나 미래 날짜여야 합니다.
   * **종료 날짜**: 다음 중 하나를 실행하십시오.
     * 전달을 중지할 승인 날짜를 선택합니다. 선택한 날짜에 오후 11시 59분에 전달이 종료됩니다.
     * **종료 날짜 없음**&#x200B;을(를) 선택하여 승인을 무기한 위임하도록 Workfront을 구성하십시오.

1. **저장**&#x200B;을 클릭합니다.

### 사용자 프로필에서 승인 위임

1. 왼쪽 패널에서 **기본 메뉴** 아이콘 > **사용자 이름** > **휴가**&#x200B;를 클릭합니다.
1. **승인 위임**&#x200B;을 클릭합니다.

   >[!NOTE]
   >
   >Workfront 관리자는 설정 영역에서 승인 위임을 비활성화할 수 있습니다. 승인 위임이 비활성화된 경우 승인 위임 버튼이 표시되지 않습니다.

1. 내 승인 위임 섹션에 다음 정보를 지정합니다.

   * **이름**: 승인을 위임할 사용자의 이름을 입력한 다음 드롭다운 메뉴에 표시될 때 이름을 클릭합니다.
   * **시작 날짜**: 전달할 승인 날짜를 선택하십시오. 선택한 날짜의 오전 12시에 전송이 시작됩니다.\
     시작 날짜는 현재 날짜이거나 미래 날짜여야 합니다.
   * **종료 날짜**: 다음 중 하나를 실행하십시오.
     * 전달을 중지할 승인 날짜를 선택합니다. 선택한 날짜에 오후 11시 59분에 전달이 종료됩니다.
     * **종료 날짜 없음**&#x200B;을(를) 선택하여 승인을 무기한 위임하도록 Workfront을 구성하십시오.

## 승인 위임 업데이트 또는 중지 {#update-or-stop-an-approval-delegation}

1. 오른쪽 상단의 **[!UICONTROL 주 메뉴]** ![주 메뉴 아이콘](assets/main-menu-icon.png)을 클릭한 다음 **[!UICONTROL 홈]**&#x200B;을 클릭합니다.
1. (조건부) **사용자 지정**&#x200B;을 클릭하여 **내 승인** 위젯을 추가합니다.

1. 내 승인 위젯으로 이동한 다음 **위임 편집**&#x200B;을 클릭합니다.
   ![위임 편집](assets/edit-delegations.png)
<!--
   Or

   If your system or group administrator enabled task and issue delegation, click **Edit delegation**, then click **Delegate approvals**.
   -->

1. (조건부) 다음 중 하나를 수행합니다.

   * 기존 승인 위임을 업데이트하려면: 표시되는 정보를 변경한 다음 **저장**&#x200B;을 클릭합니다.

   * 기존 위임을 중지하려면 **위임 중지**&#x200B;를 클릭한 다음 **위임 중지**&#x200B;를 클릭하여 확인합니다.

## 위임된 승인 보기 {#view-delegated-approvals}

내 승인 위젯에서 다음 유형의 승인 위임만 볼 수 있습니다.

* 프로젝트 승인
* 작업 승인
* 문제 승인
* <span class="preview">문서 승인</span>

위임된 승인을 보려면 다음과 같이 하십시오.

1. 오른쪽 상단의 **[!UICONTROL 주 메뉴]** ![주 메뉴 아이콘](assets/main-menu-icon.png)을 클릭한 다음 **[!UICONTROL 홈]**&#x200B;을 클릭합니다.
1. (조건부) **사용자 지정**&#x200B;을 클릭하여 **내 승인** 위젯을 추가합니다.
1. **내 승인** 위젯에서 **필터** 드롭다운 메뉴를 클릭한 다음 **위임된 승인**&#x200B;을 클릭합니다.\
   내게 위임된 모든 승인이 목록에 표시됩니다. <span class="preview">위임된 문서 승인에는 해당 승인을 위임한 사용자의 이름이 표시됩니다.</span>
