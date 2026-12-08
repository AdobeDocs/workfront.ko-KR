---
title: AI Assistant를 사용하여 요약
content-type: reference
description: 이 요약 기능을 사용하여 작업 항목과 문서를 빠르게 요약할 수 있습니다.
author: Becky
feature: Get Started with Workfront
exl-id: b7d4d9a5-cdc5-43a6-a58f-57480f702034
TQID: 'https://experienceleague.adobe.com/rE6-LoIb9rlLjYMvVWOwpCDAsdYI-YcrrYXq4hcEUP4'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: c042179c-157b-516d-b27c-e3bf303e8567
    internal-label: Get Started with Workfront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0de9444072216df04c81e0fe669a9ae2a19d6404
workflow-type: tm+mt
source-wordcount: '439'
ht-degree: 5%
---
# AI Assistant를 사용하여 요약

>[!IMPORTANT]
>
>2026년 9월부터 AI Assistant는 작업 완료를 위한 대화 인터페이스인 CX Enterprise Coworker으로 전환됩니다. AI 어시스턴트는 2027년 4월 15일 이후부터 사용할 수 없습니다. Coworker에 대한 자세한 내용은 [Workfront의 CX Enterprise Coworker 개요](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md)를 참조하십시오.

Workfront의 AI Assistant는 일부 객체를 요약할 수 있으므로 객체의 의도 또는 세부 사항을 세부적으로 파악할 수 있습니다.

예를 들어, AI Assistant에 프로젝트 요약을 요청하는 경우 프로젝트의 목적과 상태에 대한 간단한 설명을 반환하고, 완료된 작업과 아직 보류 중인 작업의 예를 제공하며, 몇 가지 추가 세부 사항과 메모를 제공합니다.

AI Assistant는 다음 객체를 요약할 수 있습니다.

* 프로젝트
* 작업
* 문제
* 문서

>[!NOTE]
>
>AI Assistant 요약 기능은 요약 패널과 다릅니다.
>
>Workfront의 요약 패널에 대한 자세한 내용은 [요약 개요](/help/quicksilver/workfront-basics/the-new-workfront-experience/summary-overview.md)를 참조하세요.



## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 패키지</td> 
   <td> <p>Any </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront 라이선스</td> 
   <td><p>표준</p>
  </tr> 
 </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 전제 조건

* Workfront 관리자가 조직에 대해 AI Assistant를 활성화해야 합니다.

  자세한 내용은 AI Assistant 개요 문서의 [AI Assistant에 대한 필수 구성 요소](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant)를 참조하십시오.
* Workfront 관리자가 귀하의 액세스 수준에 대해 AI Assistant를 활성화해야 합니다.

  자세한 내용은 [AI Assistant 사용 또는 사용 안 함](/help/quicksilver/workfront-basics/ai-assistant/enable-or-disable-assistant.md)을 참조하십시오.

## 요약 버튼을 사용하여 요약

다음 영역에는 AI Assistant를 사용하여 요약을 생성하는 버튼이 있습니다.

* 프로젝트 헤더: 프로젝트 요약
* 업데이트 영역: 댓글 요약

프로젝트 요약 또는 설명 요약 버튼을 사용하려면 다음 작업을 수행하십시오.

1. 버튼을 클릭합니다.

   AI Assistant가 열리고 프로젝트 또는 업데이트 스트림에 대한 최근 7일 동안의 의견이 요약된다는 프롬프트가 표시됩니다.

   AI Assistant는 객체의 크기 또는 복잡성에 따라 요약을 생성하는 데 몇 분 정도 걸릴 수 있습니다.

1. AI Assistant 패널에서 AI 요약을 봅니다.
1. (선택 사항) 필요한 정보를 제공하도록 프롬프트를 세분화합니다.

   예를 들어 콘텐츠 요약 프롬프트를 미세 조정하여 지난 7일이 아니라 지난 14일 동안의 주석을 요약할 수 있습니다.

## AI Assistant에서 오브젝트 요약

객체 요약을 보려면 다음과 같이 하십시오.

1. 요약을 보려는 객체로 이동합니다.
1. 화면 오른쪽 상단 근처에 있는 **AI Assistant** 아이콘 ![AI Assistant 아이콘](assets/ai-assistant-icon.png)을 클릭합니다.
1. AI Assistant 패널에서 다음과 같은 프롬프트를 입력합니다.

   * 세 문장으로 요약 제공
   * 요약

   AI Assistant는 객체의 크기 또는 복잡성에 따라 요약을 생성하는 데 몇 분 정도 걸릴 수 있습니다.

1. AI Assistant 패널에서 AI 요약을 봅니다.

