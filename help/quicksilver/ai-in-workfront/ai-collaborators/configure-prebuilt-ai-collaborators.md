---
user-type: administrator
product-area: system-administration;setup
title: 사전 빌드된 AI 공동 작업자 구성
description: Adobe Workfront 관리자는 요청 검토자와 같은 Adobe에서 사전 빌드된 AI 공동 작업자를 사용자가 작업 및 문제에 할당할 수 있는 작업 에이전트로 구성할 수 있습니다.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '756'
ht-degree: 3%
---
# 사전 빌드된 AI 공동 작업자 구성

<div class="preview">이 페이지에서 강조 표시된 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다.</div>

## 개요

사전 빌드된 AI 공동 작업자는 누락된 정보에 대한 요청 확인과 같은 특정 작업을 수행하도록 설정된 Adobe의 준비된 작업 에이전트입니다. Adobe 기본 작업 에이전트로 사용할 수 있으므로 외부 플랫폼에서 에이전트를 구성하거나 외부 플랫폼 자격 증명을 제공할 필요가 없습니다.

작업 에이전트를 구성할 때 미리 빌드된 Collaborator를 에이전트의 소스로 선택합니다. 그런 다음 작업 에이전트의 이름을 지정하고, 액세스 수준을 설정하고, 수행할 수 있는 작업을 선택할 수 있습니다. 사용자는 구성된 작업 에이전트를 다른 작업 에이전트를 할당하는 것과 같은 방식으로 작업 또는 문제에 할당합니다. 사용자는 에이전트가 사전 빌드된 공동 작업자임을 알 필요가 없습니다.

작업 에이전트 및 기타 AI 공동 작업자 유형에 대한 자세한 내용은 [AI 공동 작업자 구성](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md)을 참조하십시오.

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
   <td>[!UICONTROL 시스템 관리자] 또는 그룹 관리자</td> 
  </tr> 
  </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

<!--
becky check me: Updated the steps below for the new Add Collaborator page. Confirm that the Adobe Native cards and the Ready to use toggles are how an administrator turns on a prebuilt collaborator, and confirm the Ready to use list.
-->

## 전제 조건

조직에 Adobe CX Coworker이 활성화되어 있어야 합니다. 자세한 내용은 [Workfront의 CX Enterprise Coworker 개요](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)를 참조하십시오.

## 사전 빌드된 AI Collaborator 구성

### 프로덕션 환경에서

작업 에이전트를 구성할 때 사전 빌드된 AI Collaborator를 구성합니다. **에이전트의 원본 선택** 영역에서 **Adobe 네이티브**&#x200B;를 선택한 다음 아래 목록에서 사용할 미리 빌드된 공동 작업자를 선택하십시오.

전체 단계는 [프로덕션 환경에서 작업 에이전트 구성](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-work-agent-in-workfront)을 참조하십시오.

### 미리보기 환경에서

<div class="preview">

**Collaborator 추가** 페이지에서 미리 빌드된 AI Collaborator를 설정합니다. **Adobe 기본 공동 작업자**&#x200B;에서 구성할 공동 작업자(예: **검토자 요청** 또는 **CX Enterprise Coworker**)를 클릭합니다. 일부 사전 빌드된 공동 작업자는 **사용할 준비가 됨** 아래에 나열되며, 여기서 토글을 사용하여 이를 켭니다.

세부 정보 및 트리거 영역의 단계는 [미리 보기 환경에서 공동 작업자 구성](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)을 참조하십시오.

</div>

공동 작업자가 구성되면 사용자는 이를 작업 또는 문제에 할당할 수 있습니다. 자세한 내용은 [작업 에이전트 사용](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)을 참조하세요.

## 사전 빌드된 AI 공동 작업자 사용 가능

### CX Enterprise Coworker {#cx-enterprise-coworker}

Adobe CX Enterprise Coworker을 사용하여 작업 요청을 이행합니다.

자세한 내용은 [Workfront의 CX Enterprise Coworker 개요](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)를 참조하십시오.

### 요청 검토자 {#request-reviewer}

요청 검토자는 요청의 세부 정보, 사용자 정의 양식 및 첨부 파일에서 누락되거나 일관되지 않은 정보를 확인합니다. 피드백을 게시하거나 사용자의 승인으로 변경합니다.

자세한 내용은 [검토자 요청](/help/quicksilver/ai-in-workfront/ai-collaborators/request-reviewer.md)을 참조하세요.

>[!NOTE]
>
>규칙이 만들어질 때 요청 검토자를 라우팅 규칙에 지정할 수 있지만 나중에 지정할 수는 없습니다.

<!--
becky check me: Added the next section for the Ready to use collaborators, which are in Preview. Please check:
1. The four collaborators and their descriptions. The descriptions come from the Add Collaborator page cards, combined with earlier source descriptions.
2. The Requirement lines. They came from earlier sources (Context Carrier, Production Specialist, Version Comparer, Metadata Manager). Confirm they are still accurate.
3. The Context Summarizer was called Context Carrier and Campaign Summarizer in earlier sources. Confirm that they are the same collaborator.
4. The steps for turning on and using each collaborator are not documented yet (the previous "Steps to be added" placeholders were removed from the visible text). The only information is that you turn each one on with a toggle on the Add Collaborator page.
5. Whether more Ready to use collaborators display below the screenshot, such as the Resource PTO Detector (still commented out below).
-->

## AI 공동 작업자 사용 준비 완료

<div class="preview">

다음 AI 공동 작업자가 사용할 준비가 되었습니다. **Collaborator 추가** 페이지의 **사용 준비** 영역에서 사용할 Collaborator에 대한 토글을 켜십시오.

### 컨텍스트 요약기 {#context-summarizer}

컨텍스트 요약 작성기는 Workfront Planning 레코드에 대한 변경 사항을 요약하고 해당 레코드의 연결된 프로젝트에 요약을 게시합니다. 간략한 정보가 계속 다운스트림으로 흘러가게 하여 컨텍스트가 분산되지 않도록 합니다. 이를 통해 기록 관리자와 프로젝트 관리자는 보고서를 작성하지 않고도 프로젝트 팀을 최신 상태로 유지할 수 있습니다.

요구 사항: Workfront 프로젝트 및 Workfront Planning 프로젝트는 Planning 레코드에 연결되어 있어야 합니다. 컨텍스트 요약 작성기가 실행되도록 트리거되어야 합니다.

자세한 내용은 [컨텍스트 요약 작성기](/help/quicksilver/ai-in-workfront/ai-collaborators/context-summarizer.md)를 참조하십시오.

### 프로덕션 전문가 {#production-specialist}

프로덕션 전문가는 필요한 모든 크기의 이미지를 생성하므로 디자이너는 수동으로 크기를 조정할 필요가 없습니다. 업로드된 이미지의 크기를 작업 설명의 사양에 맞게 조정합니다.

요구 사항: 사용자는 작업 또는 문제에 프로덕션 전문가를 할당해야 합니다.

자세한 내용은 [프로덕션 전문가](/help/quicksilver/ai-in-workfront/ai-collaborators/production-specialist.md)를 참조하십시오.

### 버전 비교 도구 {#version-comparer}

버전 비교자는 문서의 두 버전을 비교하여 프로젝트 팀이 손으로 차이점을 찾는 대신 콘텐츠를 더 빠르게 이동할 수 있습니다. 최신 문서 버전을 이전 버전과 비교하고 변경 사항에 대한 요약과 설명을 비교합니다.

요구 사항: 문서에 버전이 두 개 이상 있어야 합니다.

자세한 내용은 [Version Comparer](/help/quicksilver/ai-in-workfront/ai-collaborators/version-comparer.md)를 참조하세요.

### 메타데이터 관리자 {#metadata-manager}

메타데이터 관리자는 마케팅 팀이 작업이 진행되는 동안 나중에 프로세스가 진행되는 대신 문서를 찾고, 태그를 지정하고, 레이블을 지정할 수 있도록 지원합니다. 검색 가능한 이미지 메타데이터를 제안한 다음 사용자 승인 후 적용합니다.

요구 사항: 메타데이터 관리자는 문서를 업로드할 때 사용할 수 있습니다. 사용자는 도구 모음에서 트리거해야 합니다.

자세한 내용은 [메타데이터 관리자](/help/quicksilver/ai-in-workfront/ai-collaborators/metadata-manager.md)를 참조하십시오.

</div>

<!--
### Resource PTO Detector {#resource-pto-detector}

The Resource PTO Detector helps project teams make sure delivery isn't affected by time off, by identifying tasks assigned to people who are out of office.

Requirements: Tasks must be assigned, and PTO must be logged in Workfront.

Steps to be added.
-->
