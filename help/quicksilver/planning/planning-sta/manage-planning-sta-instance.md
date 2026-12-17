---
title: Adobe Workfront Planning 인스턴스를 독립 실행형 제품으로 관리
description: 이 문서에서는 조직에서 를 독립 실행형 제품으로 구입한 경우 Adobe Workfront Planning에 대한 환경 설정 및 고객 정보를 관리하는 방법에 대해 설명합니다.
author: Alina
feature: Workfront Planning
recommendations: noDisplay, noCatalog
role: User, Admin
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
source-git-commit: 794654629c4ae17208182ce05ff7a1211bf9ec64
workflow-type: tm+mt
source-wordcount: '731'
ht-degree: 1%
---

# Adobe Workfront Planning 인스턴스를 독립 실행형 제품으로 관리

<!--

Add to this article the  "Administrator experience" section in this document, after Lilit proof it: https://adobe-my.sharepoint.com/:w:/r/personal/alinaw_adobe_com/_layouts/15/Doc.aspx?sourcedoc=%7B0EC828A2-7D86-42B5-B262-C79017BCF02A%7D&file=Without%20pricing_WFP_Standalone_Documentation.docx&action=default&mobileredirect=true

-->

>[!IMPORTANT]
>
>이 문서의 정보는 독립 실행형 제품으로 구입한 경우 Adobe Workfront Planning에 적용됩니다. 귀사에서 Adobe Workfront Planning 전용 패키지를 구매했지만 Workfront Workflow 패키지를 구매하지 않은 경우 이 문서를 참조하십시오.
>
>Workfront 패키지와 함께 구입한 경우 Adobe Workfront Planning에 대한 자세한 내용은 [Adobe Workfront Planning 시작](/help/quicksilver/planning/general/planning-overview.md)을 참조하십시오.

<span class="preview">이 페이지에서 강조 표시된 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다. 미리보기에 릴리스된 후 빠른 릴리스를 활성화한 고객을 위해 프로덕션 환경에서도 매월 동일한 기능을 사용할 수 있습니다. </span>

<span class="preview">빠른 릴리스에 대한 자세한 내용은 [조직의 빠른 릴리스 사용 또는 사용 안 함](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md)을 참조하세요. </span>

Workfront Planning 관리자는 Adobe Workfront Planning 인스턴스를 관리할 수 있습니다.

다른 사용자로 로그인할 수 있을 뿐만 아니라 Workfront Planning에 대해 다음 설정을 구성할 수 있습니다.

* [사용자 정의 분기 또는 <span class="preview">날짜 및 이벤트</span>](#configure-dates-and-events)

<!--
<div class="preview">

* Access Levels

</div>
-->

* [고객 정보](#configure-customer-info)
* [환경 설정](#configure-your-systems-preferences)
* 팀

  자세한 내용은 [독립 실행형 제품으로 Adobe Workfront Planning에서 팀 관리](/help/quicksilver/planning/planning-sta/manage-teams-in-planning-sta.md)를 참조하십시오.
* 사용자

  자세한 내용은 [독립 실행형 제품으로 Adobe Workfront Planning에서 사용자 관리](/help/quicksilver/planning/planning-sta/manage-users-in-planning-sta.md)를 참조하십시오.

Workfront Planning을 독립형 제품으로 구성하는 것은 Adobe Workfront에서 일부 설정을 구성하는 것과 비슷합니다. 그러나 Workfront Planning에서 사용할 수 있는 정보에 대한 제한이 있습니다.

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
   <td role="rowheader"><p>Adobe Workfront Planning 패키지</p></td> 
   <td> 
<p>모든 Workfront Planning을 독립형 패키지로</p>

</td> </tr>
  <tr> 
   <td role="rowheader"><p>Adobe Workfront 라이선스</p></td> 
   <td><p>계획 수립 관리자</p>
   </td> 
  </tr>

</tbody> 
</table>

독립 실행형 패키지로 Workfront에 필요한 액세스에 대한 자세한 내용은 [독립 실행형 제품으로 Adobe Workfront Planning에 필요한 액세스](/help/quicksilver/planning/planning-sta/access-needed-for-planning-sta.md)를 참조하십시오.
+++    

## 다른 사용자로 로그인

Planning 관리자는 다른 사용자로 로그인하여 해당 사용자의 문제를 해결할 수 있습니다. Workfront Planning에서 다른 사용자로 로그인하는 것은 Workfront에서 다른 사용자로 로그인하는 것과 비슷합니다.

다른 사용자로 로그인하려면 다음을 수행합니다.

1. Workfront Planning에서 시스템 관리자로 로그인합니다.
1. **주 메뉴** 아이콘 ![주 메뉴](assets/main-menu-shell.png)를 클릭합니다.
1. **다음으로 로그인**&#x200B;을 클릭합니다.

자세한 내용은 [다른 사용자로 로그인](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/log-in-as-another-user.md)을 참조하십시오.


## 날짜 및 이벤트 구성

시스템에 대한 사용자 지정 분기, 사용자 지정 주, <span class="preview"> 휴일 및 사용자 지정 이벤트를 구성할 수 있습니다. 그런 다음 레코드의 타임라인 보기에서 사용할 수 있습니다. </span>

사용자 정의 분기, 주, 휴일 및 이벤트를 구성하려면 다음을 수행합니다.

1. Workfront Planning에서 시스템 관리자로 로그인합니다.
1. **주 메뉴** 아이콘 ![주 메뉴](assets/main-menu-shell.png)를 클릭합니다.
1. **날짜 및 이벤트**&#x200B;를 클릭한 후 다음 중 하나를 선택하십시오.

   * **사용자 정의 분기**: 조직의 분기가 일정 날짜(예: 업무일 또는 쇼핑일) 이외의 특정 기준을 기반으로 하는 경우 사용자 정의 분기를 만들 수 있습니다.

     Workfront Planning 인스턴스에 대해 최대 100분기를 구성할 수 있습니다. 타임라인 보기에서 이러한 사용자 정의 분기를 사용할 수 있습니다.

     Workfront Planning에서 사용자 정의 분기를 구성하는 것은 Workfront에서 사용자 정의 분기를 구성하는 것과 유사합니다.

   <div class="preview">

   * **국가별 휴일**: 조직의 일정에 휴일을 추가할 수 있습니다.
   * **사용자 지정 이벤트**: 팀 가용성에 영향을 줄 수 있는 조직 고유의 이벤트를 추가할 수 있습니다.

     자세한 내용은 [Adobe Workfront Planning에 대한 사용자 정의 영역 구성](/help/quicksilver/planning/architecture/configure-dates-and-events-for-planning.md)을 참조하십시오.

   </div>

<!--
<div class="preview">

## Access Levels

<span class="preview">As a Planning administrator, you can control what users can see and do in the product. From the Access levels area in Setup, you can create, configure, and assign access levels to users. Planning as a standalone product includes a default Planning Standard license type. Access levels are available to all existing and new Planning customers.</span>

To configure access levels: 

1. Log in as a System administrator in Workfront Planning. 
1. Click the **Main Menu** icon ![Main Menu](assets/main-menu-shell.png).
1. Click **Access Levels**. 

1. Select the access level you want to copy and customize, then click **Copy**.

   Or

   If you are editing an existing access level, select the access level by clicking the box at the left of that access level, then click **Edit**.

1. In the box that displays, update the following to configure the custom access level:

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
      <td role="rowheader">Name</td> 
      <td> <p>Type a name for your access level. </p> <p>If you just copied an access level to create a new one, the default name is Access Level Name (Copy), where Access Level Name is the access level you copied.</p> <p><strong>Tip</strong>: We recommend that you include the original name of the access level in the name of the copy. For example, at ACME company, a copy of the Standard access level might be named ACME Standard.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Description </td> 
      <td>Type a description for the access level. It's helpful to list here what an user with this access level will be able to access.</td> 
     </tr> 
   
    </tbody> 
   </table>

1. Select any of the following: 


   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     
     <tr> 
      <td role="rowheader">View only updates in which they have been included in the conversation</td> 
      <td> Enables users to see only comments where their name or the name of their team has been included. <p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Never allow users to delete comments </td> 
      <td> Prevents users from deleting the comments they make on items.  <p><b>NOTE</b>:</p> <p>No one can delete the comments of other users.</p> </td> 
     </tr> 
     <tr>
      <td role="rowheader">Disable Ideation space</td> 
      <td>
      <p>Select this setting to allow users to access Ideation space.</p> 
      <p>This is selected by default.</p>
      <p>For more information, see <a href="/help/quicksilver/planning/ideation/get-started-with-planning-ideation.md" class="MCXref xref">Get started with Ideation space for Adobe Workfront Planning </a>.</p>
      <p>This is selected by default.</p>
      </td> 
     </tr>
     <tr>
      <td role="rowheader">Disable the CX Coworker panel in Workfront</td> 
      <td>
      <p>Select this setting to allow users to access the Coworker panel.</p> 
      <p>For more information, see <a href="/help/quicksilver/ai-in-workfront/coworker-in-workfront/use-coworker-in-workfront.md" class="MCXref xref">Use CX Enterprise Coworker in Workfront</a>.</p>
      <p><b>NOTE:</b></p>
      <p>Not all customers have access to Coworker.</p>
      </td> 
     </tr>
      
     
    
    </tbody> 
   </table>

  
1. Click **Save**.

   After the access level is created, you can assign it to a user (unless it is a System Administrator access level). 
   
   For more information, see [Edit a user's profile](../../../administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md). 
   
   For information about how an Adobe administrator assigns a System Administrator access level to a users, see the section [Create system administrators in Workfront with the Adobe Admin Console](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/admin-console.md#create-system-administrators-in-workfront-with-the-adobe-admin-console). in the article Manage users in the Adobe Admin Console.

</div>

-->

## 고객 정보 구성

Adobe Workfront Planning 제품 구성의 일부로, 설정의 고객 정보 섹션에서 조직에 대한 세부 정보를 관리할 수 있습니다.

Workfront Planning에서 고객 정보 섹션을 구성하는 것은 Workfront에서 구성하는 것과 유사합니다.

1. Workfront Planning에서 시스템 관리자로 로그인합니다.
1. **주 메뉴** 아이콘 ![주 메뉴](assets/main-menu-shell.png)를 클릭합니다.
1. **시스템**&#x200B;을 클릭한 다음 **고객 정보**&#x200B;를 클릭합니다.

   자세한 내용은 [시스템에 대한 기본 정보 구성](/help/quicksilver/administration-and-setup/get-started-wf-administration/configure-basic-info.md)을 참조하십시오.


## 시스템의 환경 설정 구성

Planning 관리자는 Workfront Planning 시스템에 대한 환경설정을 구성할 수 있습니다.

설정의 시스템 환경 설정 영역에서 변경한 사항은 시스템의 모든 사용자와 Workfront Planning의 경험에 영향을 줍니다.

Workfront Planning을 독립 실행형 제품 구현으로 수행하는 동안 시스템 환경 설정을 구성하고 그 이후에 가끔씩만 다시 방문하는 것이 좋습니다.

Workfront Planning 시스템 환경설정을 구성하는 것은 Workfront에서 구성하는 것과 유사합니다.

1. Workfront Planning에서 시스템 관리자로 로그인합니다.
1. **주 메뉴** 아이콘 ![주 메뉴](assets/main-menu-shell.png)를 클릭합니다.
1. **시스템**&#x200B;을 클릭한 다음 **기본 설정**&#x200B;을 클릭합니다.

   자세한 내용은 [시스템 환경 설정 구성](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)을 참조하십시오.

