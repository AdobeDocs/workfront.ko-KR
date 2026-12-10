---
title: AI에서 제공하는 양식 채우기를 사용하여 프롬프트 또는 문서를 사용하여 요청 채우기
content-type: reference
description: AI를 사용하여 프롬프트를 입력하거나 문서를 제공하여 요청 필드를 자동으로 채울 수 있습니다.
author: Alina, Becky
feature: Get Started with Workfront
exl-id: 4a22f9ea-c9ee-4947-8683-9989c54903b1
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/Z2t6RQBsQZK6MNRd3w2gWEY8k9YU48Jsco7pev7papM'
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
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 189336e0527f37073aecb00b07df5708974a7d46
workflow-type: tm+mt
source-wordcount: '1875'
ht-degree: 2%
---
# AI에서 제공하는 양식 채우기를 사용하여 프롬프트 또는 문서를 사용하여 요청 채우기

>[!IMPORTANT]
>
>이 기능을 사용하려면 조직이 Workfront AI Assistant를 사용하기 위한 요구 사항을 충족해야 합니다. 자세한 내용은 [AI Assistant의 필수 구성 요소](/help/quicksilver/ai-in-workfront/ai-assistant/ai-assistant-overview.md#prerequisites-to-ai-assistant)를 참조하십시오.
>
>2026년 9월부터 AI Assistant는 작업 완료를 위한 대화 인터페이스인 CX Enterprise Coworker으로 전환됩니다.
>
>현재 의료 서비스, 금융 또는 민감한 데이터가 있는 기타 산업의 조직에서는 동료가 제공되지 않습니다.
>
>이들 기관이 CX Enterprise Coworker 출범 전 AI 협약을 수락한 경우 AI 비서를 이용할 수 있다.
>
>AI 어시스턴트는 2027년 4월 15일 이후부터 사용할 수 없습니다.
>
>Coworker에 대한 자세한 내용은 [Workfront의 CX Enterprise Coworker 개요](/help/quicksilver/ai-in-workfront/coworker-in-workfront/coworker-overview.md)를 참조하십시오.

AI 양식 채우기는 입력한 프롬프트에 따라 요청 필드를 자동 채우는 데 도움이 됩니다. 또한 프롬프트에 추가하는 다음 정보를 기반으로 필드를 채울 수도 있습니다.

* 이메일
* 업로드된 문서
* 프로젝트, 작업 또는 문제에 대한 링크입니다.

요청을 제출하기 전에 이러한 제안을 승인하거나 거부할 수 있습니다.

이 기능은 Workfront 요청 영역에서 Workfront 및 Workfront Planning 요청 모두에 대한 요청을 만들 때 사용할 수 있습니다.

## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 또는 워크플로우 패키지</td> 
   <td> <p>Any </p> </td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront 라이선스</td> 
   <td> <p>기여자 이상</p>
   <p>요청 이상</p>
    </td> 
  </tr> 
  <tr> 
   <td role="rowheader">액세스 수준 구성</td> 
   <td> <p>문제에 대한 액세스 편집</p>  </td> 
  </tr> 
   <td role="rowheader">개체 권한</td> 
   <td><p>요청 대기열에 요청을 추가하는 액세스 권한</p> <p>기존 요청에 대한 이상의 권한 보기</p> <p>요청 대기열 설정에 대한 자세한 내용은 <a href="../../../manage-work/requests/create-and-manage-request-queues/create-request-queue.md" class="MCXref xref">요청 대기열 만들기</a>를 참조하십시오. </p> </td> 
  <tr>
  </tr>
 </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 전제 조건

AI에서 제공하는 양식 채우기를 사용하여 프롬프트 또는 문서를 사용하여 요청을 채우려면 다음 중 **모두**&#x200B;이(가) 적용되어야 합니다.

* 조직에는 Select, Prime 또는 Ultimate Workfront 또는 Workflow 패키지가 있어야 합니다.
* 다음 설정은 2026년 9월 CX Coworker 출시 전에 활성화되어야 합니다. 아래 설정은 더 이상 사용할 수 없습니다. 조직에서 이러한 기능을 활성화하려면 Workfront 계정 담당자에게 문의하십시오.
  * Workfront 관리자는 조직에 대한 Adobe Gen AI 계약에 서명해야 합니다

    계약 서명에 대한 자세한 내용은 [Adobe Gen AI 계약 서명](/help/quicksilver/ai-in-workfront/ai-assistant/sign-adobe-gen-ai-agreement.md)을 참조하십시오.
  * Workfront 관리자가 조직의 시스템 설정에서 AI Assistant를 활성화해야 합니다

    시스템 설정에서 AI Assistant를 활성화하는 방법에 대한 자세한 내용은 [AI Assistant 활성화 또는 비활성화](/help/quicksilver/ai-in-workfront/ai-assistant/enable-or-disable-assistant.md)를 참조하십시오.

## AI에서 제공하는 양식 채우기 사용 시 고려 사항

AI에서 제공하는 양식 채우기를 사용할 때는 다음 사항을 고려하십시오

* AI 양식 채우기는 이미 채운 필드를 덮어쓰지 않습니다.
* 사용자는 액세스 권한이 없는 데이터에 대한 제안을 받지 않습니다.
* 계산된 데이터에 종속된 필드는 지원되지 않습니다. 예를 들어 필드 A가 계산된 필드이고 필드 B의 옵션이 필드 A에서 파생된 경우 양식 채우기에서 필드 B를 자동으로 채울 수 없습니다.

<!--
* Files that you use in Form Fill powered by AI are uploaded to Azure storage for 24 hours. This is necessary for document processing. 
* All files uploaded to Azure are currently stored in US Azure clusters for the 24 hour storage window. 
-->

## 조직에 대해 AI 기반의 양식 채우기 활성화

>[!NOTE]
>
>AI에서 제공하는 양식 채우기는 조직 수준에서 활성화되며, 특정 사용자 또는 액세스 수준에 대해 활성화 또는 비활성화할 수 없습니다.

자세한 내용은 [시스템 환경 설정 구성](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md)을 참조하십시오.

<!--

This should point to the System Preferences article, since it's not a user function: 

1. Click the **[!UICONTROL Main Menu]** icon ![Main Menu](/help/_includes/assets/main-menu-icon-left-nav.png) in the upper-left corner, then click **[!UICONTROL Setup]** ![Setup icon](/help/_includes/assets/gear-icon-setup.png).
1. Click **System**, then under System, click **Preferences**.
1. In the AI preference section, turn on the **Enable AI** setting.
1. Turn on the **AI Form Fill** setting.
1. To disable Form Fill powered by AI, turn off **AI Form Fill**.

-->

## 텍스트 프롬프트에서 제안 받기

AI 양식 채우기는 이메일과 같은 텍스트를 기반으로 필드 값을 제안할 수 있습니다. 텍스트 블록에 붙여넣으면 Workfront은 텍스트를 처리하여 텍스트를 기반으로 필드 값을 제안합니다.

예를 들어 이메일에 &quot;6월 1일 날짜입니다&quot;가 포함되어 있고 요청 양식에 기한 필드가 있는 경우, AI 양식 채우기는 해당 필드 값에 6월 1일을 제안합니다.

양식을 채울 때 Workfront도 유사한 컨텍스트에 대한 이전 요청을 확인합니다. 예를 들어 프롬프트에서 특정 클라이언트에 대한 요청이라고 언급하면 Workfront에서 이전 요청을 기반으로 해당 클라이언트에 대한 청구 주소를 자동으로 찾아 입력할 수 있습니다.

전체 폼이나 폼의 한 구역에 적용할 텍스트에 붙여넣을 수 있습니다.

붙여넣은 텍스트 프롬프트에 따라 제안을 사용하려면 다음을 수행합니다.

1. 요청 만들기를 시작합니다.

   지침은 [요청 만들기 및 제출](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md)을 참조하세요.

1. 전체 양식에 텍스트 프롬프트를 적용하려면 양식 이름 아래의 AI 아이콘 ![AI 아이콘](assets/request-prompt-icon.png)을 클릭합니다.

   또는

   단일 섹션에 대한 텍스트 프롬프트를 적용하려면 섹션 이름 옆에 있는 AI 아이콘 ![AI 아이콘](assets/request-prompt-icon.png)을 클릭합니다.

1. 프롬프트 상자에 텍스트를 붙여넣습니다.
1. **양식 채우기**&#x200B;를 클릭합니다.

   Workfront은 양식에 대한 제안을 생성합니다.
1. 각 필드 제안에 대해 해당 필드에 대해 **수락** 또는 **거부**&#x200B;을 선택합니다.

   ![제안 수락 또는 거부](assets/accept-reject-suggestion.png)

   또는

   모든 제안을 수락하거나 거부하려면 페이지 맨 위에서 **모두 수락** 또는 **모두 거부**&#x200B;를 선택하십시오.

   >[!NOTE]
   >
   >검토되지 않은 제안은 요청을 제출할 때 자동으로 수락됩니다.
1. 요청을 제출하려면 **제출**&#x200B;을 클릭하세요.

### 텍스트 프롬프트 예

이러한 예제는 AI가 다른 프로젝트를 참조할 수 있는 다양한 방법에 대한 프롬프트를 보여 줍니다.

#### 지난 고객 캠페인 참조

>[!BEGINSHADEBOX]

(고객사)의 2분기 출시와 유사한 캠페인 요청을 이번에는 자사의 자동차 사업부에 생성합니다. 동일한 결과물 세트와 대상자 프로필을 유지합니다.

>[!ENDSHADEBOX]

#### 기존 프로젝트를 기반으로 구축

>[!BEGINSHADEBOX]

지난 봄 (프로젝트 이름) 프로젝트 킥오프와 동일한 설정을 사용합니다. 동일한 경영진 대상을 타겟팅하지만 이 분기의 날짜가 업데이트된 디지털 광고 캠페인을 실행하려고 합니다.

>[!ENDSHADEBOX]

#### 과거 결과물의 스타일 재사용

>[!BEGINSHADEBOX]

작년에 실행한 (고객사) 여름 프로모션 캠페인과 유사한 요청을 준비합니다. 소셜 미디어 자산에 집중하고, 스페인어를 기본 언어로 유지하며, 예산을 75,000달러로 조정합니다.

>[!ENDSHADEBOX]

#### 이전 캠페인 유형에서 확장

>[!BEGINSHADEBOX]

Q1의 (캠페인 이름) 웨비나 시리즈 캠페인을 참조로 사용하십시오. 같은 등록 워크플로우와 자산을 원하지만 이번엔 주제가 &#39;금융기획의 AI&#39;이고 청중은 젊은 전문직 종사자들이다.

>[!ENDSHADEBOX]

#### 다른 제품에 대한 요청 반복

>[!BEGINSHADEBOX]

우리가 처리한 (클라이언트 회사) 리브랜딩 프로젝트와 마찬가지로 캠페인 요청을 설정하되, 클라이언트로 (새 클라이언트 회사)로 대체합니다. 모든 결과물을 기업 브랜딩에 맞게 정렬합니다.

>[!ENDSHADEBOX]

#### 암시적 참조가 포함된 서술 스타일

>[!BEGINSHADEBOX]

우리는 작년에 했던 명절 소셜 광고와 비슷한 캠페인을 계획하고 있습니다. 예산은 약 50k여야 하며 목표는 리드 생성이고 결과물에는 Instagram 및 TikTok 자산이 포함되어야 합니다.

>[!ENDSHADEBOX]


## 업로드한 문서에 따라 제안 받기

AI에서 제공하는 양식 채우기는 프롬프트를 사용하여 요청을 채우거나 업로드한 문서를 기반으로 필드 값을 제안할 수 있습니다.

이 유형의 제안은 유사한 컨텍스트에 대한 이전 요청도 확인합니다. 예를 들어 프롬프트에서 특정 클라이언트에 대한 요청이라고 언급하면 Workfront에서 이전 요청을 기반으로 해당 클라이언트에 대한 청구 주소를 자동으로 찾아 입력할 수 있습니다.

### 문서 업로드 보호

#### 지원되는 파일 유형

지원되는 파일 유형은 다음과 같습니다.

<table>
<tr style="border: 0;">
<td>
<ul>
<li>BMP</li>
<li>DOC</li>
<li>DOCX</li>
<li>GIF</li>
<li>JPEG</li>
<li>ODP</li>
</ul>
</td>
<td>
<ul>
<li>ODS</li>
<li>ODT</li>
<li>PDF</li>
<li>PNG</li>
<li>PPT</li>
<li>PPTX</li>
</ul>
</td>
<td>
<ul>
<li>RTF</li>
<li>TIFF</li>
<li>TXT</li>
<li>WEBP</li>
<li>XLS</li>
<li>XLSX</li>
</ul>
</td>
</tr>
</table>

#### 지원되는 파일 크기

각 파일의 크기는 최대 100MB입니다

#### 파일 수

최대 50개의 파일(페이지, 슬라이드 또는 시트)을 업로드할 수 있습니다.

>[!IMPORTANT]
>
>문서는 각각 별도의 파일로 간주되는 일련의 이미지로 변환됩니다.
>
>예를 들어 50개의 슬라이드가 있는 PowerPoint 또는 10개의 페이지가 있는 Word 문서 5개를 업로드할 수 있습니다.

#### 지원되는 필드 유형

Workfront 필드 유형은 지정된 필드를 자동으로 채울 수 있는지 여부에 영향을 줍니다.

<table>
<tr>
<td>AI에서 제공하는 <b>지원되는 </b><br> 양식 채우기가 채울 수 있음</td>
<td><b>지원되지 않음</b> <br>AI에서 제공하는 양식 채우기가 채워지지 않음</td>
</tr>
<tr>
<td>
<ul>
<li>한 줄 텍스트</li>
<li>텍스트 영역 또는 단락</li>
<li>날짜 필드</li>
<li>확인란</li>
<li>라디오 버튼</li>
<li>단일 및 다중 선택 드롭다운</li>
<li>외부 조회</li>
<li>내부 조회</li>
<li>참조</li>
<li>Workfront Planning 포함 필드</li>
</ul>
</td>
<td><li>타이프 어헤드</li>
</ul>
</td>
</tr>
</table>

#### 기타 모범 사례

AI 양식 채우기에 문서를 업로드할 때 다음 사항을 고려하십시오.

* AI 양식 채우기는 현재 라틴 알파벳에 최적화되어 있습니다.
* 8포인트 이상의 텍스트 크기를 사용하는 것이 좋습니다.
* AI Form Fill은 회전되거나 왜곡된 이미지, 그래프 및 카운트 또는 이미지의 개체에 대한 공간적 이유 사용과 같은 문서의 이미지에 어려움이 있을 수 있습니다.
* 항상 그렇듯이 요청을 제출하기 전에 결과의 정확성을 확인하는 것이 좋습니다.

### 문서를 업로드하여 요청 자동 채우기

전체 양식이나 양식의 단일 섹션에 적용할 문서를 업로드할 수 있습니다.

1. 요청 만들기를 시작합니다.

   지침은 [요청 만들기 및 제출](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md)을 참조하세요.

1. 전체 양식에 문서를 적용하려면 양식 이름 아래의 AI 아이콘 ![AI 아이콘](assets/request-prompt-icon.png)을 클릭합니다.

   또는

   단일 섹션에 대한 문서를 적용하려면 섹션 이름 옆에 있는 AI 아이콘 ![AI 아이콘](assets/request-prompt-icon.png)을 클릭합니다.

1. **파일 업로드**&#x200B;를 클릭한 다음 파일 관리자에서 파일을 선택합니다.

   또는

   파일 관리자에서 **요청 양식을 자동으로 채우도록 파일 업로드** 상자로 문서를 드래그합니다.
1. **양식 채우기** 또는 **섹션 채우기**&#x200B;를 클릭합니다.

   Workfront은 양식에 대한 제안을 생성합니다.
1. 각 필드 제안에 대해 해당 필드에 대해 **수락** 또는 **거부**&#x200B;을 선택합니다.

   ![제안 수락 또는 거부](assets/accept-reject-suggestion.png)

   또는

   모든 제안을 수락하거나 거부하려면 페이지 맨 위에서 **모두 수락** 또는 **모두 거부**&#x200B;를 선택하십시오.

   >[!NOTE]
   >
   >검토되지 않은 제안은 요청을 제출할 때 자동으로 수락됩니다.
1. 요청을 제출하려면 **제출**&#x200B;을 클릭하세요.

### 다른 오브젝트에 대한 링크를 추가하여 요청 자동 채우기

전체 양식이나 양식의 단일 섹션에 적용할 프롬프트에 기존 프로젝트, 작업 또는 문제에 대한 링크를 추가할 수 있습니다.

1. 새 요청에 포함할 정보가 있는 프로젝트, 작업 또는 문제로 이동하여 브라우저 주소 줄에서 클립보드로 오브젝트의 링크를 복사합니다.

   프로젝트, 작업 또는 문제는 요청과 동일한 Workfront 인스턴스에 있어야 합니다.

1. 요청 만들기를 시작합니다.

   지침은 [요청 만들기 및 제출](/help/quicksilver/manage-work/requests/create-requests/create-submit-requests.md)을 참조하세요.

1. 연결된 개체의 정보를 전체 양식에 적용하려면 양식 이름 아래의 **AI 아이콘** ![AI 아이콘](assets/request-prompt-icon.png)을 클릭하십시오.

   또는

   단일 구역에 대해 연결된 개체의 정보를 적용하려면 구역 이름 옆에 있는 **AI 아이콘** ![AI 아이콘](assets/request-prompt-icon.png)을 클릭합니다.

1. 프롬프트 추가를 시작한 다음 프로젝트, 작업 또는 문제에서 복사한 링크를 프롬프트 창에 붙여넣습니다.
1. (조건부) **양식에 적용** 또는 **섹션에 적용**&#x200B;을 클릭합니다.
1. **양식 채우기** 또는 **섹션 채우기**&#x200B;를 클릭합니다.

   Workfront은 양식에 대한 제안을 생성합니다.
1. 각 필드 제안에 대해 해당 필드에 대한 **제안 수락** 또는 **제안 거부** 아이콘을 클릭합니다.

   ![제안 수락 또는 거부](assets/accept-reject-suggestion.png)

   또는

   모든 제안을 수락하거나 거부하려면 페이지 맨 위에서 **모두 수락** 또는 **모두 거부**&#x200B;를 선택하십시오.

   >[!NOTE]
   >
   >검토되지 않은 제안은 요청을 제출할 때 자동으로 수락됩니다.
1. 요청을 제출하려면 **제출**&#x200B;을 클릭하세요.

## 문제 해결

예상되는 제안을 받지 못하는 경우 다음 중 하나로 인해 발생할 수 있습니다.

* 이전 요청의 필드 값을 제안하려면 시스템에 최소 1개월 이상의 요청 데이터가 있어야 합니다.
* 제안 사항을 가져오기 위해 문서를 업로드할 때 문서 업로드 가드레일을 따르지 않았을 수 있습니다. 자세한 내용은 이 문서에서 [문서 업로드 가드레일](#document-upload-guardrails)을(를) 참조하십시오.
* AI 양식 채우기는 외부 조회 필드 값을 채울 수 있습니다. 그러나 외부 조회 필드에 수식 필드에 대한 종속성이 있는 경우 AI가 필드 옵션을 정확하게 검색할 수 없고 해당 필드 값을 채우지 않습니다.


