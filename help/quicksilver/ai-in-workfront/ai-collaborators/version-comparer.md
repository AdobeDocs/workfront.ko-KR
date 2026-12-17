---
user-type: administrator
product-area: system-administration;setup
title: 버전 비교 도구
description: 사전 빌드된 AI 공동 작업자인 버전 비교기가 최신 버전의 문서를 이전 버전과 비교하고 변경 사항 요약과 주석을 비교하는 방법에 대해 알아봅니다.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: cff3c02a978a15bb3f9e9ec2f2b70ac847fd7a34
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 4%
---
# 버전 비교 도구

<div class="preview">이 페이지의 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다.</div>

버전 비교자는 프로젝트 팀이 손으로 차이점을 발견하지 않고 콘텐츠를 더 빠르게 이동할 수 있도록 문서의 두 버전을 비교하는 사전 빌드된 AI 공동 작업자입니다. 최신 문서 버전을 이전 버전과 비교하고 변경 사항에 대한 요약과 설명을 비교합니다.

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
   <td><p>버전 비교자를 구성하려면 [!UICONTROL 시스템 관리자] 또는 그룹 관리자여야 합니다.</p><p>Version Comparer를 사용하는 데 특별한 액세스 수준은 필요하지 않습니다.</p></td> 
  </tr> 
  </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 전제 조건

* 버전 비교자를 사용하려면 Workfront 관리자가 버전 비교자를 활성화해야 합니다.
* 조직은 새로운 문서 환경을 사용해야 합니다. 자세한 내용은 [Adobe 클라우드 저장소 개요](/help/quicksilver/review-and-approve-work/esm-overview.md)를 참조하십시오.
* 조직에 Adobe CX Coworker이 활성화되어 있어야 합니다. 자세한 내용은 [Workfront의 CX Enterprise Coworker 개요](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)를 참조하십시오.
* 버전 비교자에서 사용하는 작업을 수행하려면 CX Enterprise Coworker 크레딧이 충분해야 합니다.

## 버전 비교자 구성

**요구 사항:** 문서에 두 개 이상의 버전이 있어야 합니다.

버전 비교기를 켜려면:

{{step-1-to-setup}}

1. 왼쪽 탐색에서 **AI 공동 작업자**&#x200B;를 클릭합니다.
1. 화면 오른쪽 상단의 **새 공동 작업자**&#x200B;를 클릭합니다.
1. **공동 작업자 추가** 페이지의 **사용할 준비** 영역에서 **Version Comparer** 토글을 켜세요.

Collaborator 추가 페이지에 대한 자세한 내용은 [미리 보기 환경에서 Collaborator 구성](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)을 참조하십시오.

## 버전 비교자 사용

문서의 버전을 비교하려면 다음과 같이 하십시오.

1. 문서 목록에서 비교하려는 버전을 가진 문서를 선택합니다.
1. 화면 하단의 파란색 막대에서 **버전 비교**&#x200B;를 클릭합니다.

   >[!NOTE]
   >
   >**버전 비교** 옵션을 보려면 막대에서 **자세히** 아이콘(세 점)을 클릭해야 할 수 있습니다.

변경 내용에 대한 간단한 요약을 포함하여 **업데이트** 영역의 Version Comparer 주석입니다.
