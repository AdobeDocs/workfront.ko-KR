---
product-area: projects
navigation-topic: update-work-items-and-view-updates
title: AI Assistant를 사용하여 업데이트 요약
description: 오브젝트의 업데이트에는 AI Assistant를 사용하여 업데이트를 요약하는 버튼이 포함되어 있습니다.
author: Becky
feature: Get Started with Workfront
exl-id: d0c26f90-a01b-4226-b6a0-647808f71e08
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/mn2wjOObMJ62DCpZNOEX3jvqPNA-kN7-vukY9E4-KHM'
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
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '506'
ht-degree: 3%
---
# AI Assistant를 사용하여 업데이트 요약

Workfront의 AI 도우미는 업데이트 스트림의 콘텐츠를 요약할 수 있으므로 Workfront 오브젝트와 관련하여 발생하는 의견과 토론을 빠르게 이해할 수 있습니다.

콘텐츠 요약 버튼을 사용하여 요약을 생성하거나 AI Assistant에 프롬프트를 입력할 수 있습니다.


>[!IMPORTANT]
>
>2026년 9월부터 AI Assistant는 작업 완료를 위한 대화 인터페이스인 CX Enterprise Coworker으로 전환됩니다.
>현재 의료 서비스, 금융 또는 민감한 데이터가 있는 기타 산업의 조직에서는 동료가 제공되지 않습니다.
>
>이들 기관이 CX Enterprise Coworker 출범 전 AI 협약을 수락한 경우 AI 비서를 이용할 수 있다.
>
>AI 어시스턴트는 2027년 4월 15일 이후부터 사용할 수 없습니다.
>
>Coworker에 대한 자세한 내용은 [Workfront의 CX Enterprise Coworker 개요](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)를 참조하십시오.


## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오. 

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 패키지</td> 
   <td><p>모든 워크플로우 패키지</p>
      </td>
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront 라이선스</td> 
   <td><p>표준</p>
   </td>
  </tr>

<tr> 
   <td role="rowheader">개체 권한</td> 
   <td><p>업데이트를 보려는 오브젝트에 대한 이상의 권한 보기</p>
   </td>
  </tr>

</tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

<!--
Old:
<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront plan</td> 
   <td><p>New: Any</p>
       <p>or</p>
       <p>Current: Not available</p></td>
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront license</td> 
   <td><p>New: Standard</p>
       <p>or</p>
       <p>Current: Not available</p></td>
  </tr> 
 </tbody> 
</table>
-->

## 전제 조건

다음 설정은 2026년 9월 CX Coworker 출시 전에 활성화되어야 합니다. 아래 설정은 더 이상 사용할 수 없습니다. 조직에서 이러한 기능을 활성화하려면 Workfront 계정 담당자에게 문의하십시오.

* Workfront 관리자는 조직에 대해 AI Assistant를 활성화해야 합니다.

  자세한 내용은 AI Assistant 개요 문서의 [AI Assistant에 대한 필수 구성 요소](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant)를 참조하십시오.
* Workfront 관리자는 귀하의 액세스 수준에 대해 AI Assistant를 활성화해야 합니다.

  자세한 내용은 [AI Assistant 사용 또는 사용 안 함](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md)을 참조하십시오.

## 설명 요약 버튼을 사용하여 요약

>[!NOTE]
>
>AI Assistant 요약 기능은 요약 패널과 다릅니다.
>
>Workfront의 요약 패널에 대한 자세한 내용은 [요약 개요](/help/quicksilver/workfront-basics/the-new-workfront-experience/summary-overview.md)를 참조하세요.

1. 요약할 업데이트가 있는 개체로 이동합니다.
1. 왼쪽 패널에서 **업데이트**&#x200B;를 클릭합니다.
1. **업데이트** 영역 상단의 **댓글 요약** 단추를 클릭합니다.

   AI Assistant가 열리고 업데이트 스트림에 대한 최근 7일 동안의 주석을 요약하라는 메시지가 표시됩니다.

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
