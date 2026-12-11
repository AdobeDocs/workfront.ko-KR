---
user-type: administrator
product-area: system-administration;setup
title: 요청 검토자
description: 사전 빌드된 AI 공동 작업자인 요청 검토자가 누락된 정보, 명확하지 않은 정보 또는 일관되지 않은 정보에 대한 요청을 확인하는 방법에 대해 알아봅니다.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 4122da6486db9acb0d3cddb9b6bd39cbc6fd8198
workflow-type: tm+mt
source-wordcount: '529'
ht-degree: 3%
---
# 요청 검토자

<div class="preview">이 페이지의 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다.</div>

요청 검토자는 요청의 세부 사항, 사용자 정의 양식 및 첨부 파일에서 누락되거나 명확하지 않거나 일관되지 않은 정보를 확인하는 미리 빌드된 AI 공동 작업자입니다. 피드백을 게시하거나 사용자의 승인으로 변경합니다.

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
   <td><p>요청 검토자를 구성하려면 [!UICONTROL 시스템 관리자] 또는 그룹 관리자여야 합니다.</p><p>요청 검토자를 사용하는 데 특정 액세스 수준은 필요하지 않습니다.</p></td> 
  </tr> 
  </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 전제 조건

* 조직에 Adobe CX Coworker이 활성화되어 있어야 합니다. 자세한 내용은 [Workfront의 CX Enterprise Coworker 개요](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)를 참조하십시오.
* 요청 검토자가 사용하는 작업을 수행하려면 CX Enterprise Coworker 크레딧이 충분해야 합니다.

## 요청 검토자 구성

{{step-1-to-setup}}

1. 왼쪽 탐색에서 **AI 공동 작업자**&#x200B;를 클릭합니다.
1. 화면 오른쪽 상단의 **새 공동 작업자**&#x200B;를 클릭합니다.
1. **공동 작업자 추가** 페이지의 **Adobe 기본 공동 작업자**&#x200B;에서 **검토자 요청**&#x200B;을 클릭합니다.
1. **AI 공동 작업자 이름** 필드에 공동 작업자 이름을 입력하십시오. 작업에서 사용 가능한 할당자 목록에 표시되는 이름입니다.
1. **AI 공동 작업자 설명** 필드에 공동 작업자의 목적이나 공동 작업자가 수행하는 작업에 대한 설명을 입력합니다.
1. **액세스 수준** 필드에서 이 공동 작업자의 액세스 수준을 선택합니다. 이 액세스 수준은 사용자가 수행할 수 있는 작업을 제어하는 것과 같은 방식으로 공동 작업자가 수행할 수 있는 작업을 제어합니다.
1. (선택 사항) **그룹** 필드에서 공동 작업자가 연결할 그룹을 선택합니다.

   >[!NOTE]
   >
   >그룹 관리자인 경우 이 필드에는 관리자인 그룹만 표시됩니다. 그룹 관리자는 그룹을 하나 이상 선택해야 합니다.

1. **트리거** 영역에서 공동 작업자가 할당된 작업 또는 문제에 대해 시작할 시기를 검토합니다. 기본적으로 공동 작업자는 작업이 할당되고 작업이 시작될 준비가 되면 시작됩니다. 변경하려면 **편집** 아이콘을 클릭하고 트리거를 선택하십시오. 자세한 내용을 보려면 **트리거가 작동하는 방법**&#x200B;을 클릭하세요.
1. **저장**&#x200B;을 클릭합니다.

   >[!NOTE]
   >
   >요청 검토자에 대해 외부 플랫폼 자격 증명을 제공할 필요가 없습니다. 이 설정을 켜면 프로비저닝되는 데 약 30초가 소요됩니다. 공동 작업자가 준비될 때까지 회전기가 표시됩니다.

Collaborator 추가 페이지와 다른 유형의 공동 작업자에 대한 자세한 내용은 [미리 보기 환경에서 공동 작업자 구성](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)을 참조하십시오.

## 요청 검토자 사용

요청 검토자가 요청을 검사하도록 하려면 다음을 수행하십시오.

1. 검토하려는 요청으로 이동합니다.
1. 요청에 요청 검토자를 할당합니다. 공동 작업자 할당에 대한 자세한 내용은 [작업 에이전트 사용](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)을 참조하세요.

   요청 검토자가 요청의 **업데이트** 영역에 결과를 게시합니다. 누락되었거나 일치하지 않는 결과 목록 정보입니다.
1. (선택 사항) **업데이트** 영역에서 요청 검토자의 메시지에 회신합니다.

   요청 검토자는 회신에 따라 요청을 업데이트합니다.
