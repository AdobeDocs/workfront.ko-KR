---
user-type: administrator
product-area: system-administration;setup
title: 프로덕션 전문가
description: 사전 설치된 AI 공동 작업자인 프로덕션 전문가가 작업 설명에 있는 사양으로 업로드된 이미지의 크기를 조정하는 방법을 알아봅니다.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '461'
ht-degree: 4%
---
# 프로덕션 전문가

<div class="preview">이 페이지의 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다.</div>

프로덕션 전문가는 미리 빌드된 AI 공동 작업자로, 필요한 모든 크기로 이미지를 생성하므로 디자이너가 수동으로 크기를 조정할 필요가 없습니다. 업로드된 이미지의 크기를 작업 설명의 사양에 맞게 조정합니다.

사전 빌드된 AI 공동 작업자에 대한 자세한 내용은 [사전 빌드된 AI 공동 작업자 구성](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md)을 참조하십시오.

## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] 패키지</td> 
   <td><p>Select, Prime 또는 Ultimate</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] 라이센스</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>액세스 수준 구성</td> 
   <td><p>프로덕션 전문가를 구성하려면 [!UICONTROL 시스템 관리자] 또는 그룹 관리자여야 합니다.</p><p>Production Specialist를 사용하는 데 특별한 액세스 수준은 필요하지 않습니다.</p></td> 
  </tr> 
  </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 전제 조건

<!--
becky check me: Added the Firefly entitlement and credits and Coworker prerequisites from the Slack thread in #ai-collaborators (Dec 11). Confirm the wording of "Firefly entitlement and credits", which is not used elsewhere in the docs.
-->

* 프로덕션 전문가를 사용하려면 Workfront 관리자가 프로덕션 전문가를 활성화해야 합니다.
* 조직은 새로운 문서 환경을 사용해야 합니다. 자세한 내용은 [Adobe 클라우드 저장소 개요](/help/quicksilver/review-and-approve-work/esm-overview.md)를 참조하십시오.
* 조직에 Adobe Firefly 권한 및 Adobe Firefly 크레딧이 있어야 합니다.
* 조직에 Adobe CX Coworker이 활성화되어 있어야 합니다. 자세한 내용은 [Workfront의 CX Enterprise Coworker 개요](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)를 참조하십시오.
* 프로덕션 전문가가 사용하는 작업을 수행하려면 CX Enterprise Coworker 크레딧이 충분해야 합니다.

## 프로덕션 전문가 구성

Production Specialist를 켜려면 다음을 수행합니다.

{{step-1-to-setup}}

1. 왼쪽 탐색에서 **AI 공동 작업자**&#x200B;를 클릭합니다.
1. 화면 오른쪽 상단의 **새 공동 작업자**&#x200B;를 클릭합니다.
1. **공동 작업자 추가** 페이지의 **사용할 준비** 영역에서 **프로덕션 전문가** 토글을 켭니다.

Collaborator 추가 페이지에 대한 자세한 내용은 [미리 보기 환경에서 Collaborator 구성](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)을 참조하십시오.

## 프로덕션 전문가 사용

프로덕션 전문가가 하나 이상의 이미지에 대해 크기 조정된 버전을 생성하도록 하려면 다음을 수행합니다.

1. 작업을 만듭니다.
1. 작업의 **설명** 필드에 각 이미지의 차원과 프로덕션 전문가에게 필요한 기타 세부 정보를 입력합니다.
1. 작업의 **문서** 영역에 크기를 조정할 이미지를 첨부합니다.
1. 다음 중 하나를 수행하십시오.

   * 생산 전문가를 태스크에 지정합니다. 공동 작업자를 작업에 할당하는 방법에 대한 자세한 내용은 [작업 에이전트 사용](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)을 참조하십시오.
   * 작업의 **업데이트** 영역에 **@**&#x200B;을(를) 입력하고 프로덕션 전문가를 선택한 다음 업데이트를 제출합니다.

   프로덕션 전문가는 실행하는 데 3~5분이 소요되며, 업데이트 영역에 상태를 게시합니다.

1. (조건부) 프로덕션 전문가에게 추가 정보가 필요한 경우 업데이트 영역에 게시됩니다. 요청된 정보를 게시물에 회신합니다.

   프로덕션 전문가는 업데이트 영역에서 이미지에 대한 계획된 변경 사항을 나열합니다.

   그런 다음 프로덕션 전문가는 연결된 이미지의 크기 조정된 버전을 작업에 나열된 크기로 만듭니다.
