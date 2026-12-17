---
product-area: documents
navigation-topic: approvals
title: 승인 템플릿 관리
description: 승인 템플릿이 생성되면 편집, 공유 및 삭제할 수 있습니다.
author: Courtney
feature: Work Management, Digital Content and Documents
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
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 4ba3c56fa21597952e3b9a13afa373e51b659772
workflow-type: tm+mt
source-wordcount: '506'
ht-degree: 5%
---
# 승인 템플릿 관리

승인 템플릿을 만든 후 편집, 공유 또는 삭제할 수 있습니다. 시스템 관리자는 템플릿을 만들거나 공유한 사용자에 관계없이 계정에서 모든 템플릿을 편집, 삭제 및 대량 삭제할 수도 있습니다.

>[!IMPORTANT]
>
>이 문서의 내용은 특정 계정에만 사용할 수 있는 업데이트된 문서 승인 기능에 적용됩니다. 표준 승인 프로세스에 대한 자세한 내용은 [작업 승인](/help/quicksilver/review-and-approve-work/manage-approvals/manage-approvals.md)에 나열된 문서를 참조하십시오.

## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 패키지</td> 
   <td><p>기존 Workfront 스토리지를 사용하여 승인을 관리하는 모든 Workfront 패키지</p>
<p>Adobe 클라우드 스토리지를 사용하여 승인을 관리하는 모든 워크플로우 패키지</p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront 라이선스</td> 
   <td> <p>표준</p> 
   <p>플랜</p>
   </td> 
  </tr> 
 </tbody> 
</table>

이 표의 정보에 대한 자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 템플릿 편집

템플릿을 편집하려면 다음 작업을 수행하십시오.

1. 왼쪽 패널에서 **검토 및 승인** > **승인 템플릿**&#x200B;을 클릭합니다.
1. 편집할 템플릿 옆에 있는 확인란을 선택합니다. 페이지 하단에 표시줄이 나타납니다.
1. 표시줄에서 **편집**&#x200B;을 클릭합니다.
1. 필요에 따라 템플릿을 업데이트합니다.
1. **저장**&#x200B;을 클릭합니다.

만든 템플릿을 편집할 수 있습니다. 시스템 관리자는 템플릿 작성자에 관계없이 계정에서 모든 템플릿을 편집할 수 있습니다.

## 템플릿 공유

기본적으로 템플릿은 작성자만 볼 수 있습니다. 특정 사용자 또는 조직의 모든 사용자와 공유할 수 있으므로 승인 요청 시 이를 보고 편집하고 사용할 수 있습니다.

템플릿을 공유하려면 다음 작업을 수행하십시오.

1. 왼쪽 패널에서 **검토 및 승인** > **승인 템플릿**&#x200B;을 클릭합니다.
1. 공유할 템플릿 옆에 있는 확인란을 선택합니다. 페이지 하단에 표시줄이 나타납니다.
1. 바에서 **공유**&#x200B;를 클릭합니다. **승인 템플릿 공유** 대화 상자가 열립니다.
1. 공유 드롭다운을 클릭한 후 다음 중 하나를 선택합니다.

   <table>
   <tr>
   <td><strong>모든 사용자와 공유됨</strong></td>
   <td>조직의 모든 사용자가 템플릿을 보고 사용할 수 있습니다.</td>
   </tr>
   <tr>
   <td><strong>초대된 사용자만 액세스 가능</strong></td>
   <td>귀하와 귀하가 추가한 사용자만 템플릿을 보고 편집하고 사용할 수 있습니다. 새 템플릿의 기본값입니다.</td>
   </tr>
   </table>

1. **초대된 사람만 액세스할 수 있음**&#x200B;을 선택한 경우 **승인 템플릿 액세스 권한 부여**&#x200B;에서 **사람 검색** 필드를 사용하여 액세스 권한을 부여할 사용자를 추가하십시오.
1. **공유**&#x200B;를 클릭합니다.

승인 템플릿 목록의 **다음 사용자와 공유** 열에는 각 템플릿에 액세스할 수 있는 사용자가 표시됩니다. 항상 템플릿의 작성자로 나열되며 제거할 수 없습니다.

## 템플릿 삭제

생성한 템플릿을 삭제할 수 있습니다. 시스템 관리자는 공유 설정에 관계없이 다른 시스템 관리자가 만든 템플릿을 포함하여 계정의 모든 템플릿을 삭제하거나 대량 삭제할 수 있습니다.

하나 이상의 템플릿을 삭제하려면 다음 작업을 수행하십시오.

1. 왼쪽 패널에서 **검토 및 승인** > **승인 템플릿**&#x200B;을 클릭합니다.
1. 하나 이상의 템플릿 옆에 있는 확인란을 선택합니다.
1. 페이지 맨 아래 표시줄에서 **삭제**&#x200B;를 클릭한 다음 삭제를 확인합니다.

>[!WARNING]
>
>템플릿 삭제는 영구적입니다. 시스템 관리자인 경우 소유하지 않은 템플릿을 선택할 수 있습니다. 확인하기 전에 목록을 주의 깊게 검토하십시오. 특히 여러 템플릿을 한 번에 삭제할 경우 더욱 그러합니다.
