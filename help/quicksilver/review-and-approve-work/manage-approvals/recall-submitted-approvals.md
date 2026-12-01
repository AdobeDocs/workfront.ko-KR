---
product-area: projects
navigation-topic: approvals
title: 제출된 승인 회수
description: 승인을 위해 제출된 다음 객체를 불러올 수 있습니다.
author: Courtney and Alina
feature: Work Management, Digital Content and Documents
exl-id: 33df75f0-47d0-4848-8d9a-203f40d8831c
TQID: 'https://experienceleague.adobe.com/ItAwwM5EdjZeV5LRwfkSnEYB6GCfpuLzOCfANanm-hE'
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
source-git-commit: 2a09adb1557b0bf92603358516dc4d4143974cfb
workflow-type: tm+mt
source-wordcount: '1202'
ht-degree: 2%
---
# 제출된 승인 회수

승인을 위해 제출된 다음 객체를 불러올 수 있습니다.

* 프로젝트
* 작업
* 문제
* 타임시트
* 문서
* 액세스 권한 요청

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
   <p>밝거나 높음</p>
   <p>요청 이상</p>
   </td> 
  </tr> 
  <tr> 
   <td role="rowheader">액세스 수준 구성</td> 
   <td> <p>프로젝트, 작업, 문제, 타임시트, 문서에 대한 보기 또는 상위 액세스 권한</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">개체 권한</td> 
   <td> <p>승인과 연계된 오브젝트에 대한 보기 이상의 액세스 권한 </p></td> 
  </tr> 
 </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 프로젝트

프로젝트 승인을 회수하면 프로젝트가 승인 프로세스 시작 이전의 상태로 돌아갑니다.

프로젝트의 시작 상태와 연관된 승인이 호출되면 승인 프로세스는 무시되고 프로젝트는 시작 상태로 유지됩니다.

>[!NOTE]
>
>템플릿을 사용하여 프로젝트 또는 작업의 첫 번째 상태를 승인 프로세스와 연결할 수 있습니다. 템플릿에 승인을 추가하는 방법에 대한 자세한 내용은 [프로젝트 템플릿 편집](../../manage-work/projects/create-and-manage-templates/edit-templates.md)을 참조하십시오.

제출한 프로젝트 승인을 회수하려면

1. Adobe Workfront의 왼쪽 위 모서리에 있는 **홈** 아이콘 ![홈 아이콘](assets/home-icon-30x29.png)을 클릭합니다.

   >[!NOTE]
   >
   >Workfront 관리자는 사용자 환경의 홈 아이콘을 다음과 같이 변경할 수 있습니다.
   >
   >* 조직 설명을 위해 사용자 지정된 이미지로 대체합니다. 이 경우 아이콘은 이 문서에 표시된 것과 다르게 표시됩니다.
   >* 연결된 페이지를 다른 페이지로 바꿉니다. 이 경우 페이지의 오른쪽 상단에 있는 **주 메뉴** ![주 메뉴 아이콘](assets/main-menu-icon.png)을 클릭한 다음 **홈**&#x200B;을 클릭합니다.

1. **작업 목록** 영역에서 **내가 제출한 승인** 그룹화로 이동합니다.

1. 작업 목록에서 **프로젝트** 승인을 클릭합니다.

   그러면 작업 목록 오른쪽에 프로젝트가 열립니다.

   ![승인 보류 중인 프로젝트](assets/project-pending-approval-phome-nwe-350x106.png)

1. 오른쪽 패널의 오른쪽 위 모서리에서 **다시 실행**&#x200B;을 클릭합니다.

## 작업

작업 승인을 회수하면 작업은 승인 프로세스 시작 이전의 상태로 돌아갑니다.

작업의 시작 상태와 연관된 승인이 발생하면 승인 프로세스는 생략되고 작업이 시작 상태로 유지됩니다.

>[!NOTE]
>
>템플릿을 사용하여 프로젝트 또는 작업의 첫 번째 상태를 승인 프로세스와 연결할 수 있습니다. 템플릿에 승인을 추가하는 방법에 대한 자세한 내용은 [프로젝트 템플릿 편집](../../manage-work/projects/create-and-manage-templates/edit-templates.md)을 참조하십시오.

제출한 작업 승인을 회수하려면

1. Adobe Workfront의 왼쪽 위 모서리에 있는 **홈** 아이콘 ![홈 아이콘](assets/home-icon-30x29.png)을 클릭합니다.

   >[!NOTE]
   >
   >Workfront 관리자는 사용자 환경의 홈 아이콘을 다음과 같이 변경할 수 있습니다.
   >
   >* 조직 설명을 위해 사용자 지정된 이미지로 대체합니다. 이 경우 아이콘은 이 문서에 표시된 것과 다르게 표시됩니다.
   >* 연결된 페이지를 다른 페이지로 바꿉니다. 이 경우 페이지의 오른쪽 상단에 있는 **주 메뉴** ![주 메뉴 아이콘](assets/main-menu-icon.png)을 클릭한 다음 **홈**&#x200B;을 클릭합니다.

1. **작업 목록** 영역에서 **내가 제출한 승인** 그룹화로 이동합니다.

1. 작업 목록에서 **작업** 승인을 클릭합니다.

   그러면 작업 목록 오른쪽에 작업이 열립니다.

   ![승인 보류 중인 작업](assets/task-pending-approval-home-nwe-350x97.png)

1. 오른쪽 패널의 오른쪽 위 모서리에서 **다시 실행**&#x200B;을 클릭합니다.

## 문제

문제 승인을 회수하면 문제가 승인 프로세스 시작 이전의 상태로 돌아갑니다.

문제의 시작 상태와 관련된 승인을 회수하는 경우 승인 프로세스는 무시되고 문제는 시작 상태로 유지됩니다.

>[!NOTE]
>
>템플릿을 사용하여 문제의 첫 번째 상태를 승인 프로세스와 연결할 수 있습니다. 요청 대기열을 만드는 방법에 대한 자세한 내용은 [요청 대기열 만들기](../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md)를 참조하십시오.

1. Adobe Workfront의 왼쪽 위 모서리에 있는 **홈** 아이콘 ![홈 아이콘](assets/home-icon-30x29.png)을 클릭합니다.

   >[!NOTE]
   >
   >Workfront 관리자는 사용자 환경의 홈 아이콘을 다음과 같이 변경할 수 있습니다.
   >
   >* 조직 설명을 위해 사용자 지정된 이미지로 대체합니다. 이 경우 아이콘은 이 문서에 표시된 것과 다르게 표시됩니다.
   >* 연결된 페이지를 다른 페이지로 바꿉니다. 이 경우 페이지의 오른쪽 상단에 있는 **주 메뉴** ![주 메뉴 아이콘](assets/main-menu-icon.png)을 클릭한 다음 **홈**&#x200B;을 클릭합니다.

1. **작업 목록** 영역에서 **내가 제출한 승인** 그룹화로 이동합니다.

1. 작업 목록에서 **문제** 승인을 클릭합니다.

   그러면 작업 목록 오른쪽에 문제가 열립니다.

   ![승인 보류 중인 문제](assets/issue-pending-approval-home-nwe-350x103.png)

1. 오른쪽 패널의 오른쪽 위 모서리에서 **다시 실행**&#x200B;을 클릭합니다.

## 타임시트

타임시트 승인을 회수하면 타임시트는 승인을 위해 제출되기 전의 상태로 돌아갑니다.

1. Adobe Workfront의 왼쪽 위 모서리에 있는 **홈** 아이콘 ![홈 아이콘](assets/home-icon-30x29.png)을 클릭합니다.

   >[!NOTE]
   >
   >Workfront 관리자는 사용자 환경의 홈 아이콘을 다음과 같이 변경할 수 있습니다.
   >
   >* 조직 설명을 위해 사용자 지정된 이미지로 대체합니다. 이 경우 아이콘은 이 문서에 표시된 것과 다르게 표시됩니다.
   >* 연결된 페이지를 다른 페이지로 바꿉니다. 이 경우 페이지의 오른쪽 상단에 있는 **주 메뉴** ![주 메뉴 아이콘](assets/main-menu-icon.png)을 클릭한 다음 **홈**&#x200B;을 클릭합니다.

1. **작업 목록** 영역에서 **내가 제출한 승인** 그룹화로 이동합니다.

1. 작업 목록에서 **타임시트** 승인을 클릭합니다.

   작업 목록 오른쪽에 타임시트가 열립니다.

   ![승인 보류 중인 타임시트](assets/timesheet-pending-approval-home-nwe-350x157.png)

1. 오른쪽 패널의 오른쪽 위 모서리에서 **다시 실행**&#x200B;을 클릭합니다.

## 문서

문서 승인을 회수하려면 승인에서 한 명 또는 모든 사용자를 수동으로 제거해야 합니다.

1. Adobe Workfront의 왼쪽 위 모서리에 있는 **홈** 아이콘 ![홈 아이콘](assets/home-icon-30x29.png)을 클릭합니다.

   >[!NOTE]
   >
   >Workfront 관리자는 사용자 환경의 홈 아이콘을 다음과 같이 변경할 수 있습니다.
   >
   >* 조직 설명을 위해 사용자 지정된 이미지로 대체합니다. 이 경우 아이콘은 이 문서에 표시된 것과 다르게 표시됩니다.
   >* 연결된 페이지를 다른 페이지로 바꿉니다. 이 경우 페이지의 오른쪽 상단에 있는 **주 메뉴** ![주 메뉴 아이콘](assets/main-menu-icon.png)을 클릭한 다음 **홈**&#x200B;을 클릭합니다.

1. **작업 목록** 영역에서 **내가 제출한 승인** 그룹화로 이동합니다.

1. 작업 목록에서 **문서** 승인을 클릭합니다.

   그러면 작업 목록 오른쪽에 문서가 열립니다.

   ![Document.png](assets/document-350x232.png)

1. 오른쪽 패널의 오른쪽 상단에서 **승인 관리**&#x200B;를 클릭합니다. 승인 관리 상자가 열립니다.
1. 승인 관리 상자 내에서 사용자 이름과 인라인으로 **제거** 아이콘을 클릭합니다. 문서 승인을 완전히 회수하려면 모든 사용자를 제거하십시오.

   ![Remove_User.png](assets/remove-user-350x41.png)

## 액세스 권한 요청

1. Adobe Workfront의 왼쪽 위 모서리에 있는 **홈** 아이콘 ![홈 아이콘](assets/home-icon-30x29.png)을 클릭합니다.

   >[!NOTE]
   >
   >Workfront 관리자는 사용자 환경의 홈 아이콘을 다음과 같이 변경할 수 있습니다.
   >
   >* 조직 설명을 위해 사용자 지정된 이미지로 대체합니다. 이 경우 아이콘은 이 문서에 표시된 것과 다르게 표시됩니다.
   >* 연결된 페이지를 다른 페이지로 바꿉니다. 이 경우 페이지의 오른쪽 상단에 있는 **주 메뉴** ![주 메뉴 아이콘](assets/main-menu-icon.png)을 클릭한 다음 **홈**&#x200B;을 클릭합니다.

1. **작업 목록** 영역에서 **내가 제출한 승인** 그룹화로 이동합니다.

1. 작업 목록에서 **액세스 요청** 승인을 클릭합니다.

   그러면 작업 목록 오른쪽에 액세스 요청이 열립니다.

   ![승인 보류 중인 액세스 요청](assets/access-request-pending-approval-nwe-350x104.png)

1. 오른쪽 패널의 오른쪽 위 모서리에서 **다시 실행**&#x200B;을 클릭합니다.
