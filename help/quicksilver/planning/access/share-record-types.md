---
title: 레코드 유형 공유
description: Adobe Workfront Planning 사용 시 공동 작업을 보장하기 위해 다른 사용자와 레코드 유형을 공유할 수 있습니다.
author: Alina
feature: Workfront Planning
role: User, Admin
recommendations: noDisplay, noCatalog
exl-id: bf49db73-09f1-417e-836b-16c6062740d4
last-update: 2026-04-01T18:23:03.000Z
git-commit-file: c04fc32836179ccbd80a7de3978493caf8ba8670
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: aaad328c8406796392e77f8434f3b85f55bfbe2c
workflow-type: tm+mt
source-wordcount: '1523'
ht-degree: 1%
---

<!-- take the Remove permissions section out, at the end - this is what Lilit said: Because of "Everyone in the workspace can view" wildcard, currently it's not possible to entirely remove access to a record type. Let's take out this section. -->

# 레코드 유형 공유

<!--
<span class="preview">The highlighted information on this page refers to functionality not yet generally available. It is available only in the Preview environment for all customers. After the release to Preview, the same features are also available monthly in the Production environment for customers who enabled fast releases. </span>   

<span class="preview">For information about fast releases, see [Enable or disable fast releases for your organization](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md). </span>
-->

{{planning-important-intro}}

Adobe Workfront Planning에서 레코드 작업을 할 때 공동 작업을 보장하기 위해 다른 사용자와 레코드 유형을 공유할 수 있습니다.

>[!IMPORTANT]
>
>작업 영역에 대한 액세스 권한이 있는 사용자는 작업 영역의 모든 레코드 유형에 대해 적어도 보기 권한을 자동으로 부여받습니다.
>보기를 공유해도 사용자에게 레코드 유형에 대한 권한이 부여되지 않습니다. 공유 작업 영역만 사용자에게 레코드 유형에 대한 권한을 부여할 수 있습니다.
>
>* Workfront Planning에서 개체 공유에 대한 일반적인 내용은 [Adobe Workfront Planning의 공유 권한 개요](/help/quicksilver/planning/access/sharing-permissions-overview.md)를 참조하십시오.
>* 자세한 내용은 이 문서의 [레코드 종류 공유 시 고려 사항](#considerations-when-sharing-record-types) 섹션을 참조하십시오.

## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오. 

<!--at GA, check that the Workfront plans article linked below has Planning info-->



<table style="table-layout:auto"> 
<col> 
</col> 
<col> 
</col> 
<tbody> 
    <tr> 
<tr> 
   <td role="rowheader"><p>Adobe Workfront 패키지</p></td> 
   <td> 
<p>Planning 패키지가 있는 모든 Workfront 또는 워크플로우</p> 
또는
<p>모든 Workfront Planning을 독립 실행형 제품 패키지로</p> 
 </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Workfront 라이선스</p></td> 
   <td><p>Any</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>Adobe Planning 라이선스</p></td> 
   <td><p>Any</p> 
  </td> 
  </tr> 
  <tr> 
   <td role="rowheader"><p>액세스 수준 구성</p></td> 
   <td> <p>워크플로우와 Planning 패키지가 모두 있는 경우 액세스 레벨에 워크플로우와 Planning 라이선스 유형을 모두 추가해야 합니다.</p>   
</td> 
  </tr>  
  <tr> 
   <td role="rowheader"><p>개체 권한</p></td> 
   <td>  <p>작업 공간 및 레코드 유형에 대한 권한 관리</p>  
   <p><b>중요</b></p>
   <p>작업 영역에 대한 관리 권한이 있는 사용자만 레코드 유형에 대한 관리 권한을 공유할 수 있습니다.</p></td> 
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
<p>Users must be added to the Adobe Admin Console in order to gain permissions to Workfront Planning views.</p>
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
   <td>  <p>Manage permissions to a record type</p>  
   <p>Only users with Manage permissions to a workspace can share Manage permissions to a record type</p></td> 
  </tr> 
 
</tbody> 
</table>
-->

## 레코드 유형 공유 시 고려 사항

* 작업 영역에 권한을 부여하면 기본적으로 작업 영역의 레코드 유형에 대해 동일한 권한이 사용자에게 부여됩니다.

  또한 개별 레코드 유형에 대한 권한을 조정할 수 있습니다.

  그러나 작업 영역에 대해 가지고 있는 권한보다 레코드 유형에 대해 더 높은 권한을 부여할 수는 없습니다.
* 작업 영역에서 사용자에게 기록 유형에 대한 사용 권한을 보다 낮게 부여할 수 있습니다. 예를 들어 작업 공간에 대한 기여 권한 및 레코드 유형에 대한 보기 권한이 있을 수 있습니다.
* 작업 영역에 대한 관리 권한이 있는 직원은 항상 작업 영역의 모든 레코드 유형에 대한 관리 액세스 권한을 유지합니다. 상속된 권한이 꺼져 있더라도 레코드 유형에서 해당 권한을 낮출 수 없습니다.

* 현재 레코드 유형을 공유할 때 다음을 수행할 수 있습니다.

  * 기록 유형을 처음 공유하지만 작업 공간에 대한 권한이 없는 경우, 사용자에게 작업 공간에 대한 보기 권한을 부여합니다.

    또한 작업 영역의 모든 레코드 유형에 대해 보기 권한을 부여합니다.

    레코드 유형에 대한 권한을 부여하면 공유 상자에 해당 레코드 또한 작업 공간에 추가된다는 표시가 나타납니다.
  * 상속된 권한을 비활성화할 때는 작업 영역의 모든 사용자(작업 영역 관리자는 제외)에 대해 레코드 유형을 보기 전용으로 만듭니다.

    작업 영역에 대한 관리 권한이 있는 사람은 레코드 유형에 대해 상속된 권한을 해제할 때에도 항상 레코드 유형에 대한 관리 권한을 갖습니다.
  * 레코드 유형에 대한 사용자의 사용 권한을 낮춥니다. 작업 공간에 있는 레코드 유형에서 다른 사람의 레코드 유형 권한을 늘릴 수 없습니다.

    예를 들어 작업 영역에 대한 기여 권한이 있는 사용자가 자신의 권한을 특정 레코드 유형으로 [보기]로 변경할 수 있습니다. 그러나 작업 영역에 대한 보기 권한이 있는 경우 레코드 유형에 Contribute 권한을 부여할 수 없습니다.

<!--
* Depending on which environment you access record types, the following might be true: (***********and change indent below*******:)
-->

* &#x200B;<!--In the Production environment,--> 작업 영역의 사용자에 대한 레코드 종류에 대한 액세스 권한을 제거할 수 없습니다. 작업 영역에 대해 적어도 보기 권한이 있는 경우 모든 사용자는 항상 모든 레코드 유형에 대해 적어도 보기 권한을 갖습니다.

<!--

<div class="preview">

* In the Preview environment, you can restrict access to a record type from people that have permissions to access the workspace. 

</div>
-->

* 다음 엔티티와 내부적으로 레코드 유형을 공유할 수 있습니다.

  Workfront 사용자, 그룹, 팀, 회사 및 작업 역할
* 레코드 유형은 Workfront 외부의 사용자와 외부에서 공유할 수 없습니다.
* 작업 공간 권한이 보기 권한보다 높지 않은 사용자에게 레코드 유형에 대한 권한을 부여하려면 먼저 보기 권한보다 높은 권한을 가진 사용자와 작업 공간을 공유해야 합니다. 그러면 레코드 유형에 작업 공간에 대한 더 높은 권한이 적용됩니다.

* 글로벌 레코드 유형은 원래 작업 영역과 추가된 다른 보조 작업 영역 모두에서 공유할 수 있습니다.

  자세한 내용은 [작업 영역 간 레코드 형식 개요](/help/quicksilver/planning/architecture/cross-workspace-record-types-overview.md)를 참조하십시오.


## 레코드 종류에 대한 권한 공유

작업 공간에 대한 관리 권한이 있는 경우 작업 공간의 개별 레코드 유형에 대한 권한을 조정할 수 있습니다.

{{step1-to-planning}}

1. 레코드 유형을 공유할 작업 영역을 엽니다.

1. 다음 중 하나를 수행하십시오.

   * 레코드 종류 카드에서 **자세히** 메뉴 > **공유**&#x200B;를 클릭합니다.
   * 레코드 종류 카드를 클릭하여 레코드 종류의 페이지를 연 다음, 모든 레코드 종류 보기에서 **공유** > **레코드 종류 공유**&#x200B;를 클릭합니다.

   **공유** 상자가 열립니다.

   ![&#128279;](assets/permissions-for-record-types-with-inherited-permissions-on.png)에서 상속된 사용 권한을 가진 레코드 형식에 대한 사용 권한

   <!--new screen shot above-->

   **작업 영역의 모든 사용자가 볼 수 있음** 옵션이 기본적으로 선택됩니다.  작업 영역에 대한 보기 이상의 권한이 있는 모든 사용자는 레코드 유형을 볼 수 있습니다.

   <!--1. <span class="preview"> Expand the drop-down menu for granting access, and select Only invited people can access.</span>-->

1. (선택 사항) 작업 영역에서 권한을 상속하는 사용자, 팀, 그룹, 회사 또는 작업 역할을 보려면 **상속된 권한** 옵션 아래의 사용자 수를 클릭합니다.

   >[!TIP]
   >
   >상속된 권한 목록에서 개별 엔티티를 제거할 수 없습니다.

1. (선택 사항 및 조건부) <!--reword this when "Only invited people..." is added--> 특정 엔터티와 레코드 형식을 공유하고 해당 엔터티가 작업 영역에 이미 가지고 있는 것과 다른 레코드 형식에 액세스할 수 있도록 하려면 다음을 수행하십시오.

   1. **상속된 권한** 드롭다운 메뉴에서 **사용 안 함**&#x200B;을(를) 선택합니다.

      >[!TIP]
      >
      >Workspace 관리자는 레코드 유형에 대한 관리 권한을 계속 보유합니다.

   1. **이 레코드 형식에 대한 액세스 권한 부여** 필드에서 작업 영역에 대해 부여한 권한 수준과 다른 권한 수준을 부여할 사용자, 팀, 그룹, 회사 또는 작업 역할을 추가합니다.
   1. (선택 사항) 그룹, 팀, 역할 또는 회사와 공유할 때 엔티티 이름 위로 마우스를 이동하고 오른쪽 화살표를 클릭하여 권한을 받는 사용자 목록을 확장합니다.

      ![그룹과 레코드 유형 공유](assets/share-record-type-with-group-expanding-arrow-highlighted.png)

      <!--new screen shot above-->

   1. 권한 수준을 선택합니다.

   >[!IMPORTANT]
   >
   >* 팀, 그룹, 회사 및 작업 역할 외에도 Adobe Admin Console에 추가된 사용자와만 공유할 수 있습니다. Workfront 전용 사용자는 추가할 수 없습니다. 자세한 내용은 [Adobe Admin Console에서 사용자 관리](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md)를 참조하십시오.
   >* 작업 영역에서 사용자에게 기록 유형에 대한 권한보다 더 큰 권한을 부여할 수 없습니다.
   >* 작업 영역에 대한 관리 권한이 있는 경우 사용자에게 레코드 유형에 대한 관리 권한보다 적은 권한을 부여할 수 없습니다.
   >* 작업 영역에 대한 기여 권한이 있는 경우 사용자에게 레코드 유형에 대한 권한을 덜 부여할 수 있습니다.
   > 자세한 내용은 [Adobe Workfront Planning의 공유 권한 개요](/help/quicksilver/planning/access/sharing-permissions-overview.md)를 참조하십시오.
   >* 사용자와 레코드 유형을 공유하면 기본 작업 역할과 이메일도 필드에 표시됩니다. 사용자 이메일을 보려면 액세스 수준의 사용자 개체에 대해 연락처 정보 보기 설정을 활성화해야 합니다.

1. 작업 영역에 대한 액세스 권한이 없는 사용자에게 레코드 종류를 볼 수 있는 액세스 권한을 부여하려면 **이 보기에 대한 액세스 권한 부여** 필드에 사용자, 그룹, 팀, 회사 또는 작업 역할의 이름을 입력한 다음 목록에 표시될 때 클릭합니다.

   선택한 엔터티가 레코드 종류 및 **보기** 권한이 있는 작업 영역에 추가됩니다.

   시스템 관리자는 항상 공유 레코드 유형에 대한 관리 권한을 받으며, 사용자가 시스템 관리자임을 나타냅니다.

1. (선택 사항) **링크 복사**&#x200B;를 클릭하여 레코드 종류에 대한 링크를 클립보드에 복사하고 다른 사용자와 공유합니다.
1. **저장**&#x200B;을 클릭합니다.

   이제 레코드 유형이 다른 사용자와 공유됩니다.
   와 레코드 유형을 공유한 사용자는 다음 엔티티에 대한 권한 부여에 대한 인앱 및 이메일 알림을 모두 수신합니다.

   * 레코드 유형
   * 기록 유형을 작업 영역과 공유하기 전에 작업 영역에 대한 권한이 없었던 경우 작업 영역입니다.

1. 복사한 링크를 다른 사용자와 공유합니다. 링크를 받은 사용자는 활성 사용자여야 하며 레코드 유형 페이지에 액세스하여 선택한 보기에 표시할 수 있도록 Workfront에 로그인해야 합니다. 레코드 유형을 볼 수 있으려면 레코드 유형에 대한 권한이 있어야 합니다.

## 레코드 유형에 대한 권한 제거

레코드 유형에서 사용자의 권한을 제거할 수 있습니다. 그러나 레코드 유형에 대해 적어도 보기 권한을 제공하는 작업 영역에 대해 적어도 보기 권한은 유지됩니다. 작업 영역의 레코드 유형에 대한 권한이 없도록 하려면 작업 영역에서 해당 액세스 권한을 제거해야 합니다.

{{step1-to-planning}}

1. 공유를 중지할 레코드 종류가 있는 작업 영역을 연 다음 레코드 종류 카드를 클릭합니다. 그러면 레코드 유형 페이지가 열립니다.

1. 보기의 탭에서 레코드 종류의 오른쪽 상단의 **공유**&#x200B;를 클릭합니다.
1. **레코드 종류 공유**&#x200B;를 클릭합니다.

   **공유** 상자가 열립니다.
1. 권한을 제거할 사용자, 그룹, 팀, 회사 또는 작업 역할을 찾은 다음 이름 오른쪽에 있는 권한 드롭다운 메뉴를 확장한 다음 **제거**&#x200B;를 클릭합니다. <!--check the screen shot below - the UI text for View might not be accurate-->

   ![레코드 형식 공유 드롭다운에서 옵션 제거](assets/remove-option-on-record-type-sharing-drop-down.png)

1. **저장**&#x200B;을 클릭합니다.

   직원들에게 더 이상 레코드 종류에 대해 표시된 권한이 없습니다. 하지만 작업 영역 권한에서도 제거하지 않는 한 해당 작업공간에 대한 권한은 계속 있습니다.

   레코드 유형에 액세스하지 못하도록 제거된 사용자에게 더 이상 이러한 권한이 없다는 알림이 없습니다.

<!--
 This is not working yet: *************************** edit this before publishing, because this was not tested with record types - this section came from sharing views *******************: 

## Grant permissions to a record type from a permission request

Users who access a link to a record type to which they do not have permissions can request permissions to the record type. All users with Manage permissions to the view receive the permission request and can grant or deny the permissions. 

1. (Conditional) If you are are the manager of a view, you might receive a request from another user to access the view in the following areas:
   
   * An in-app notification
      ![In-app notification for access request for view](assets/in-app-notification-for-access-request-for-view.png)
   * An email notification
      ![In-app notification for access request for view](assets/in-app-notification-for-access-request-for-view.png)
1. (Conditional) From the notification area in Workfront, click the in-app notification
   Or
   From the email notification, click **View all notifications**, then click the notification in the list.

   The **Pending access requests** box displays. 

      ![Notifications list approval box](assets/notifications-list-approval-box.png)
1. (Optional) For the user whose permissions you want to approve, select one of the following options from the drop-down menu to the right of the user's name: 
   * **View**
   * **Manage**
1. Select the user for whom you want to approve or deny the permission, then click **Approve all** or **Deny all**. 
1. Click the left-pointing arrow to the left of **Pending access requests**, then click **Save**.

   If you approved the request, the users are added to the sharing box of the view. The user requesting the permission receives an email confirmation that their request was approved. 
   
   will they also get an in-app notification??
-->

