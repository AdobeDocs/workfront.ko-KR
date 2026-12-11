---
user-type: administrator
product-area: system-administration;setup
title: 메타데이터 관리자
description: 사전 구축된 AI 공동 작업자인 메타데이터 관리자가 어떻게 이미지에 대한 검색 가능한 메타데이터를 제안하고, 이를 적용하기 전에 질문하는지 알아봅니다.
author: Becky
feature: System Setup and Administration
role: Admin
source-git-commit: 391526087eb10492afff0d4e9e329533fb98a9c7
workflow-type: tm+mt
source-wordcount: '447'
ht-degree: 4%
---
# 메타데이터 관리자

<div class="preview">이 페이지의 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다.</div>

메타데이터 관리자는 마케팅 팀이 작업이 진행되는 동안 나중에 프로세스가 진행되는 대신 문서를 찾고, 태그를 지정하고, 레이블을 지정할 수 있도록 지원하는 미리 빌드된 AI 공동 작업자입니다. 검색 가능한 이미지 메타데이터를 제안하고 적용하기 전에 질문합니다.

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
   <td><p>메타데이터 관리자를 구성하려면 [!UICONTROL 시스템 관리자] 또는 그룹 관리자여야 합니다.</p><p>메타데이터 관리자를 사용하는 데 특정 액세스 수준이 필요하지 않습니다.</p></td> 
  </tr> 
  </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 전제 조건

* 메타데이터 관리자를 사용하려면 먼저 Workfront 관리자가 메타데이터 관리자를 활성화해야 합니다.
* 조직은 새로운 문서 환경을 사용해야 합니다. 자세한 내용은 [Adobe 클라우드 저장소 개요](/help/quicksilver/review-and-approve-work/esm-overview.md)를 참조하십시오.
* 조직에 Adobe CX Coworker이 활성화되어 있어야 합니다. 자세한 내용은 [Workfront의 CX Enterprise Coworker 개요](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)를 참조하십시오.
* 메타데이터 관리자에서 사용하는 작업을 수행하려면 CX Enterprise Coworker 크레딧이 충분해야 합니다.

## 메타데이터 관리자 구성

메타데이터 관리자를 켜려면 다음을 수행합니다.

{{step-1-to-setup}}

1. 왼쪽 탐색에서 **AI 공동 작업자**&#x200B;를 클릭합니다.
1. 화면 오른쪽 상단의 **새 공동 작업자**&#x200B;를 클릭합니다.
1. **공동 작업자 추가** 페이지의 **사용할 준비** 영역에서 **메타데이터 관리자** 토글을 켭니다.

Collaborator 추가 페이지에 대한 자세한 내용은 [미리 보기 환경에서 Collaborator 구성](/help/quicksilver/ai-in-workfront/ai-collaborators/configure-ai-collaborators.md#configure-a-collaborator-in-the-preview-environment)을 참조하십시오.

## 메타데이터 관리자 사용

메타데이터 관리자는 문서를 업로드할 때 사용할 수 있습니다. 사용자는 도구 모음에서 트리거해야 합니다.

메타데이터를 생성하려면 다음을 수행합니다.

1. 메타데이터를 생성할 문서가 포함된 문서 목록으로 이동합니다.
1. 메타데이터를 생성할 각 문서를 클릭하여 선택합니다.
1. 화면 맨 아래의 파란색 막대에서 **메타데이터 생성**&#x200B;을 클릭합니다.

   문서에 대한 메타데이터가 생성됩니다. 메타데이터 관리자는 문서에 사용자 정의 양식을 첨부하고 추가된 메타데이터를 설명하는 문서에 업데이트를 추가합니다.

   또한 문서가 속한 상위 객체의 업데이트 영역에 댓글이 게시됩니다. 이 업데이트에는 영향을 받는 문서에 대한 링크가 나열되며 메타데이터 생성을 실행한 사용자에 태그를 지정합니다.

1. 문서의 업데이트에 게시된 메타데이터를 봅니다.

1. 메타데이터를 조정하거나 세분화하려면 문서에 게시된 업데이트에 회신하십시오. 메타데이터 관리자는 회신을 기반으로 조치를 취합니다.

