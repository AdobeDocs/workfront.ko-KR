---
user-type: administrator
product-area: system-administration;setup
title: 컨텍스트 요약기
description: 사전 빌드된 AI 공동 작업자인 컨텍스트 요약 작성기가 Workfront Planning 레코드를 요약하고 연결된 Workfront 개체에 대한 업데이트로 요약을 게시하는 방법에 대해 알아봅니다.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 391526087eb10492afff0d4e9e329533fb98a9c7
workflow-type: tm+mt
source-wordcount: '388'
ht-degree: 4%
---
# 컨텍스트 요약기

<div class="preview">이 페이지의 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다.</div>

컨텍스트 요약 작성기는 Workfront Planning 레코드를 요약하고 연결된 Workfront 개체에 대한 업데이트로 요약을 게시하는 미리 빌드된 AI 공동 작업자입니다. Planning 레코드를 요약할 때마다 연결된 객체에 변경 사항에 대한 업데이트가 표시됩니다. 이렇게 하면 Workfront Planning과 Workfront 간에 컨텍스트가 손실되지 않도록 요약 정보가 계속 다운스트림됩니다.

사전 빌드된 AI 공동 작업자에 대한 자세한 내용은 [사전 빌드된 AI 공동 작업자 구성](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-prebuilt-ai-collaborators.md)을 참조하십시오.

## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td>[!DNL Adobe Workfront] 패키지</td> 
   <td><p>모든 워크플로우 패키지 및 모든 Planning 패키지</p></td> 
  </tr> 
  <tr> 
   <td>[!DNL Adobe Workfront] 라이센스</td> 
   <td><p>[!UICONTROL Standard]</p></td> 
  </tr> 
  <tr> 
   <td>액세스 수준 구성</td> 
   <td><p>컨텍스트 요약 작성기를 사용하려면 [!UICONTROL 시스템 관리자] 또는 그룹 관리자여야 합니다.</p></td> 
  </tr> 
  </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 전제 조건

* 컨텍스트 요약 작성기를 사용하려면 먼저 활성화해야 합니다.

  지침은 [레코드 연결](/help/quicksilver/planning/records/connect-records.md)을 참조하세요.
* 컨텍스트 요약 작성기에서 레코드에 대한 변경 사항으로 해당 오브젝트를 업데이트하려면 먼저 Workfront 오브젝트가 Workfront Planning 레코드에 연결되어 있어야 합니다.
* 조직에 Adobe CX Coworker이 활성화되어 있어야 합니다. 자세한 내용은 [Workfront의 CX Enterprise Coworker 개요](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)를 참조하십시오.
* 컨텍스트 요약 작성기에서 사용하는 작업을 수행하려면 CX Enterprise Coworker 크레딧이 충분해야 합니다.

## 컨텍스트 요약 작성기 활성화

컨텍스트 요약 작성기를 설정하려면 다음을 수행합니다.

{{step-1-to-setup}}

1. 왼쪽 탐색에서 **AI 공동 작업자**&#x200B;를 클릭합니다.
1. 화면 오른쪽 상단의 **새 공동 작업자**&#x200B;를 클릭합니다.
1. **공동 작업자 추가** 페이지의 **사용할 준비** 영역에서 **컨텍스트 요약 작성기** 토글을 켜십시오.

Collaborator 추가 페이지에 대한 자세한 내용은 [미리 보기 환경에서 Collaborator 구성](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)을 참조하십시오.

## 컨텍스트 요약 작성기 사용

{{step1-to-planning}}

1. 연결할 레코드가 있는 작업 영역을 클릭합니다.

   작업공간이 열리고 레코드 유형이 카드로 표시됩니다.
1. 레코드 유형의 카드를 클릭하여 레코드 유형 페이지를 엽니다.
1. 요약할 레코드 옆의 확인란을 클릭합니다.
1. 화면 하단의 파란색 막대에서 **업데이트 요약**&#x200B;을 클릭합니다.

마지막 요약 이후의 변경 사항을 포함한 요약이 Workfront 오브젝트의 업데이트 영역에 표시됩니다.
