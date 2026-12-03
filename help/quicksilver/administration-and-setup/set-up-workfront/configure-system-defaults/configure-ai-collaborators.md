---
user-type: administrator
product-area: system-administration;setup
navigation-upperic: configure-locations
title: AI 공동 작업자 구성
description: Adobe Workfront 관리자는 AI 공동 작업자를 구성하고 프로젝트 및 작업에 할당할 수 있습니다.
author: Becky
feature: System Setup and Administration
role: Admin
exl-id: c38801ee-9750-4ffb-a912-cdcccfc7c60a
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 36439072c82a799e02dc30103292c16a65a52a46
workflow-type: tm+mt
source-wordcount: '2681'
ht-degree: 2%
---
# AI 공동 작업자 구성

<!--
becky check me: Added the Preview notice below because this article now has highlighted content for the new Add Collaborator page. Confirm the Preview and release dates and remove the notice and the preview highlighting when the feature is GA.
-->

<div class="preview">이 페이지에서 강조 표시된 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다.</div>

AI 공동 작업자는 프로젝트, 작업 및 문제에 AI 에이전트를 온보딩하는 방법입니다. AI 공동 작업자를 구성한 다음 사용자와 마찬가지로 할당할 수 있습니다.

예를 들어 브랜드 지침으로 검토자 유형 AI Collaborator를 구성한 다음 해당 Collaborator에 문서를 검토하도록 지정할 수 있습니다.

사용 가능한 AI Collaborator 유형은 다음과 같습니다.

* AI 검토자: 브랜드 또는 Adobe Brand Intelligence을 사용하여 공동 작업자를 만든 다음 공동 작업자를 에셋에 대한 검토자로 할당합니다.

  자세한 내용은 [Workfront AI 검토자 시작](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/wf-ai-reviewer.md)을 참조하세요.

* 작업 에이전트: Adobe CX Coworker에서 제공하는 공동 작업자를 만들거나, 사전 빌드된 공동 작업자를 사용하거나, 지원되는 외부 플랫폼에서 에이전트를 연결한 다음 작업 또는 문제에 공동 작업자를 할당하여 작업 항목을 완료합니다.

  자세한 내용은 [작업 에이전트 사용](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)을 참조하세요.

  Adobe CX Enterprise Coworker에 대한 자세한 내용은 [Workfront의 CX Enterprise Coworker 개요](/help/quicksilver/workfront-basics/coworker-in-workfront/coworker-overview.md)를 참조하십시오.

AI 공동 작업자가 사용한 라이선스는 청구되지 않습니다. 조직에 Workfront 라이선스가 200개이고 AI 공동 작업자를 만드는 경우 201개의 라이선스가 사용 중이지만 200개만 청구됩니다.

* 프로젝트 코디네이터: 외부 에이전트를 구성할 필요 없이 프로젝트 상태를 모니터링하고 프로젝트 업데이트를 전송하는 즉시 사용 가능한 공동 작업자입니다.

  자세한 내용은 [프로젝트 코디네이터 공동 작업자 사용](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md)을 참조하십시오.

<!--
becky check me: Added the next section to describe the new Add Collaborator page, based on screenshots. Please check:
1. The page title (Add Collaborator) and the three group names: Custom Collaborators, Adobe Native Collaborators, Ready to use.
2. The card names: Review agent, Project coordinator, Intake coordinator, CX Coworker. The Production environment sections still use the names AI Reviewer, Work Agent, and Project Coordinator. Confirm the terms to use for each environment. Work Agent is not a term in Preview, so the Preview sections do not use it.
5. Added Production environment and Preview environment sections to each procedure, because the new UI is in Preview only. Confirm the heading names and that the Production steps still match the product.
3. The Ready to use collaborators: Metadata Manager, Production Specialist, Version Comparer, Context Summarizer. Confirm whether these are live and whether more display below the screenshot (for example, Resource PTO Detector).
4. What the Ready to use toggle does (creates the collaborator? requires a name, access level, and groups?). The screenshot shows only On/Off toggles.
-->

<div class="preview">

미리 보기 환경에서 **공동 작업자 추가** 페이지는 공동 작업자 유형(검토자, 작업 에이전트 또는 프로젝트 코디네이터)과 프로덕션 환경에서 사용되는 **계속**&#x200B;의 선택을 대체합니다. 이 페이지에서는 옵션을 다음 영역으로 구성합니다.

* **사용자 지정 공동 작업자**: 다른 플랫폼에서 에이전트를 연결하거나(**타사 에이전트를 연결하거나**) Adobe 에이전트 빌더에서 빌드한 에이전트를 연결하거나(**사용자 지정 에이전트를 연결하십시오**).
* **Adobe 기본 공동 작업자**: Adobe에서 제공하는 공동 작업자 중 하나를 선택하십시오. **검토 에이전트**, **프로젝트 코디네이터**, **Intake 코디네이터** 또는 **CX Coworker**. 각 카드는 검토, 프로젝트 또는 작업/문제와 같이 공동 작업자가 수행하는 작업 유형을 표시합니다.
* **사용할 준비가 되었습니다**: 전환으로 메타데이터 관리자, 프로덕션 전문가, 버전 비교자 또는 컨텍스트 요약 작성기와 같은 미리 빌드된 공동 작업자를 켭니다.

사전 빌드된 공동 작업자에 대한 설명은 [사전 빌드된 AI 공동 작업자 구성](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md)을 참조하십시오.

</div>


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
   <td><p>[!UICONTROL Standard]</p>
  </tr> 
  <tr> 
   <td>액세스 수준 구성</td> 
   <td>[!UICONTROL 시스템 관리자] 또는 그룹 관리자</span></td> 
  </tr> 
  </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 전제 조건

* [AI 검토자용](#for-ai-reviewers)
* [작업 에이전트용](#for-work-agents)

### AI 검토자의 경우:

* 파일에 Adobe Gen AI 계약에 서명해야 합니다.

  자세한 내용은 Workfront의 AI Assistant 문서에서 [Adobe Gen AI 계약 서명](/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md#sign-the-adobe-gen-ai-agreement)을 참조하십시오.
* AI 검토자에 사용하려면 Workfront에서 브랜드를 구성해야 합니다.

  지침은 [AI 검토자를 위한 브랜드 만들기 및 관리](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/create-a-brand.md)를 참조하십시오.
* AI 검토자에 Adobe Brand Intelligence을 사용하려면 조직에서 Workfront의 통합 검토 및 승인 경험을 사용해야 합니다.

  자세한 내용은 [통합 검토 및 승인 시작](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md)을 참조하세요.

### 작업 에이전트용

전제 조건은 에이전트의 출처에 따라 다릅니다.

* Adobe 기본: CX Enterprise Coworker 공동 작업자를 사용하려면 조직에서 Adobe CX Enterprise Coworker을 활성화해야 합니다. 외부 플랫폼에서 에이전트를 구성하거나 외부 플랫폼 자격 증명을 제공할 필요가 없습니다.
* 외부 플랫폼 또는 사용자 지정 에이전트: Workfront에서 작업 에이전트를 만들기 전에 연결할 플랫폼에서 에이전트를 구성합니다.

>[!NOTE]
>
>모든 에이전트 공급자와 연결하고자 하므로 사용 중인 공급자가 작업 에이전트와 현재 호환되지 않는 경우 계정 팀에 도움을 요청하십시오.

## 새 AI 검토자 만들기

Workfront 브랜드 또는 Adobe Brand Intelligence을 사용하도록 AI 검토자를 구성할 수 있습니다.

* **브랜드**: 브랜드는 Workfront에서 만들어집니다. 브랜드 지침이 포함된 PDF 파일을 업로드하거나 브랜드 요소를 수동으로 입력하여 Workfront에서 브랜드를 만들 수 있습니다.
* **Adobe Brand Intelligence**: AI 공동 작업자가 Adobe Brand Intelligence을 사용하여 에셋을 검토할 때 Frame.io에서 AI 검토자가 작성한 댓글을 볼 수 있습니다.


{{step-1-to-setup}}

1. 왼쪽 탐색에서 **AI 공동 작업자**&#x200B;를 클릭합니다.
1. 화면 오른쪽 상단의 **새 공동 작업자**&#x200B;를 클릭합니다.
1. 프로덕션 환경에서 **검토자**&#x200B;를 클릭한 다음 **계속**&#x200B;을 클릭합니다.

   또는

   <span class="preview">미리 보기 환경의 **Collaborator 추가** 페이지에서 **Adobe 기본 공동 작업자**&#x200B;에서 **에이전트 검토**.</span>

1. Collaborator Name 필드에 Collaborator의 이름을 입력합니다. 작업에서 사용 가능한 할당자 목록에 표시되는 이름입니다.
1. 공동 작업자가 검토에 브랜드를 사용할지 Adobe Brand Intelligence을 사용할지 선택합니다.
1. (조건부) AI 공동 작업자가 브랜드를 사용하는 경우 사용할 브랜드 및 브랜드 지침을 선택합니다.
1. **저장**&#x200B;을 클릭합니다.

## 작업 에이전트 구성

작업 에이전트는 Workfront의 작업 또는 문제에 할당할 수 있는 에이전트입니다. 이름, 액세스 수준 및 기타 세부 정보를 사용하여 작업 에이전트를 구성하고 사용자를 할당할 때처럼 작업에 할당합니다.

작업 에이전트는 에이전트이므로 에이전트를 구성하는 위치에 작업 및 기능이 구성됩니다. 작업 에이전트는 Coworker를 사용하는 사전 빌드된 작업 에이전트이거나 Copilot Studio, Claude, OpenAI 및 IBM과 같은 지원되는 외부 플랫폼에서 사용될 수 있습니다.

>작업 에이전트는 작업 또는 문제에 할당할 수 있습니다.

작업 에이전트에서 사용한 라이선스는 청구되지 않습니다. 조직에 200개의 Workfront 라이센스가 있고 작업 에이전트를 만드는 경우 201개의 라이센스가 사용 중이지만 200개만 청구됩니다.

작업 에이전트로 작업할 에이전트를 만드는 모범 사례 목록을 보려면 [작업 에이전트용 에이전트 만들기 모범 사례](#best-practices-for-creating-an-agent-for-a-work-agent)를 참조하십시오.

* [프로덕션 환경에서 작업 에이전트 구성](#configure-a-work-agent-in-workfront)
* [미리보기 환경에서 협력자 구성](#configure-a-collaborator-in-the-preview-environment)
* [작업 에이전트용 에이전트 생성 모범 사례](#best-practices-for-creating-an-agent-for-a-work-agent)

### 프로덕션 환경에서 작업 에이전트 구성 {#configure-a-work-agent-in-workfront}

{{step-1-to-setup}}

1. 왼쪽 탐색에서 **AI 공동 작업자**&#x200B;를 클릭합니다.
1. 화면 오른쪽 상단의 **새 공동 작업자**&#x200B;를 클릭합니다.
1. **작업 에이전트**&#x200B;를 선택한 다음 **계속**&#x200B;을 클릭합니다.
1. AI 공동 작업자 이름 필드에 공동 작업자의 이름을 입력합니다. 작업에서 사용 가능한 할당자 목록에 표시되는 이름입니다.
1. AI Collaborator 설명 필드에 Collaborator의 목적이나 수행하는 작업에 대한 설명을 입력합니다.
1. 액세스 수준 필드에서 이 공동 작업자의 액세스 수준을 선택합니다. 이 액세스 수준은 사용자가 수행할 수 있는 작업을 제어하는 것과 같은 방식으로 공동 작업자가 수행할 수 있는 작업을 제어합니다.
1. (선택 사항) 그룹 필드에서 작업 에이전트와 연결할 그룹을 선택합니다.

   >[!NOTE]
   >
   >그룹 관리자인 경우 이 필드에는 관리자인 그룹만 표시됩니다. 그룹 관리자는 그룹을 하나 이상 선택해야 합니다.

1. **에이전트의 원본 선택** 영역에서 Adobe Native를 사용할지, Copilot과 같은 공통 플랫폼에서 만든 에이전트를 연결할지, 사용자 지정 에이전트를 사용할지 여부를 선택합니다.
1. (조건부) Adobe Native를 선택하는 경우 사용할 공동 작업자, 즉 CX Enterprise Coworker 공동 작업자 또는 Intake 코디네이터와 같은 사전 빌드된 AI 공동 작업자를 선택합니다. 설명을 포함하여 미리 빌드된 공동 작업자에 대한 자세한 내용은 [미리 빌드된 AI 공동 작업자 구성](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md)을 참조하십시오.

   >[!NOTE]
   >
   >사전 빌드된 AI Collaborator를 켜면 프로비저닝되는 데 약 30초가 소요됩니다. 협력자가 준비될 때까지 회전자가 표시됩니다.

1. (조건부) 일반 플랫폼에서 에이전트를 사용하는 경우 에이전트 플랫폼에 대한 인증 세부 정보를 입력합니다.

   | 플랫폼 | 필수 인증 |
   |---|---|
   | Claude Managed Agents | Anthropic API 키<br>에이전트 ID<br>환경 ID |
   | 코파일럿 스튜디오 | 웹 채널 암호 |
   | IBM watsonx Orchestrate | 서비스 URL<br>API 키<br> 에이전트 ID |
   | OpenAI 에이전트 | API 키 <br>에이전트 ID |
   | 라이터 플레이북 | API 키 </br>플레이북 ID |

1. **연결 테스트**&#x200B;를 클릭합니다. 이렇게 하면 연결이 올바르게 설정되었는지 여부를 알 수 있습니다.
1. **Collaborator의 작업이 완료되면** 영역에서 Collaborator가 수행할 작업을 전환할 수 있습니다.

   * 알림 보내기: 에이전트는 업데이트 스트림에 댓글을 달며 작업을 요청하거나, 에이전트를 할당하거나, 프로젝트를 소유한 사용자에게 태그를 지정합니다.
   * 텍스트 기반 문서 업로드
   * 작업을 완료로 표시
   * 작업 필드 쓰기: 에이전트가 쓸 수 있는 양식 및 필드를 선택합니다.
   * 프로젝트 필드 쓰기: 에이전트가 쓸 수 있는 양식 및 필드를 선택합니다.

1. **저장**&#x200B;을 클릭합니다.

### 미리보기 환경에서 협력자 구성 {#configure-a-collaborator-in-the-preview-environment}

<div class="preview">

{{step-1-to-setup}}

1. 왼쪽 탐색에서 **AI 공동 작업자**&#x200B;를 클릭합니다.
1. 화면 오른쪽 상단의 **새 공동 작업자**&#x200B;를 클릭합니다.
1. **Collaborator 추가** 페이지에서 구성할 Collaborator 형식을 클릭합니다.

   * Copilot Studio, Claude, OpenAI, IBM 또는 Writer와 같은 플랫폼에서 에이전트를 연결하려면 **사용자 지정 공동 작업자**&#x200B;에서 **타사 에이전트 연결**&#x200B;을 클릭합니다.
   * Adobe 에이전트 빌더에서 빌드한 에이전트에 연결하려면 **사용자 지정 공동 작업자**&#x200B;에서 **사용자 지정 에이전트 연결**&#x200B;을 클릭합니다.
   * Adobe에서 제공하는 공동 작업자를 사용하려면 **Adobe 기본 공동 작업자**&#x200B;에서 **CX Coworker** 또는 **Intake 코디네이터**&#x200B;를 클릭하십시오.

1. AI 공동 작업자 이름 필드에 공동 작업자의 이름을 입력합니다. 작업에서 사용 가능한 할당자 목록에 표시되는 이름입니다.
1. AI Collaborator 설명 필드에 Collaborator의 목적이나 수행하는 작업에 대한 설명을 입력합니다.
1. 액세스 수준 필드에서 이 공동 작업자의 액세스 수준을 선택합니다. 이 액세스 수준은 사용자가 수행할 수 있는 작업을 제어하는 것과 같은 방식으로 공동 작업자가 수행할 수 있는 작업을 제어합니다.
1. (선택 사항) 그룹 필드에서 공동 작업자가 연결될 그룹을 선택합니다.

   >[!NOTE]
   >
   >그룹 관리자인 경우 이 필드에는 관리자인 그룹만 표시됩니다. 그룹 관리자는 그룹을 하나 이상 선택해야 합니다.

1. (조건부) Adobe 기본 공동 작업자를 선택한 경우 외부 플랫폼 자격 증명을 제공할 필요가 없습니다. 설명을 포함하여 Adobe 기본 공동 작업자에 대한 자세한 내용은 [미리 빌드된 AI 공동 작업자 구성](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/configure-prebuilt-ai-collaborators.md)을 참조하십시오.

   >[!NOTE]
   >
   >사전 빌드된 AI Collaborator를 켜면 프로비저닝되는 데 약 30초가 소요됩니다. 협력자가 준비될 때까지 회전자가 표시됩니다.

1. (조건부) **타사 에이전트 연결**&#x200B;을 선택한 경우 에이전트 플랫폼에 대한 인증 세부 정보를 입력하십시오.

   | 플랫폼 | 필수 인증 |
   |---|---|
   | Claude Managed Agents | Anthropic API 키<br>에이전트 ID<br>환경 ID |
   | 코파일럿 스튜디오 | 웹 채널 암호 |
   | IBM watsonx Orchestrate | 서비스 URL<br>API 키<br> 에이전트 ID |
   | OpenAI 에이전트 | API 키 <br>에이전트 ID |
   | 라이터 플레이북 | API 키 </br>플레이북 ID |

1. (조건부) **타사 에이전트 연결** 또는 **사용자 지정 에이전트 연결**&#x200B;을 선택한 경우 **연결 테스트**&#x200B;를 클릭합니다. 이렇게 하면 연결이 올바르게 설정되었는지 여부를 알 수 있습니다.
1. **트리거** 영역에서 공동 작업자가 할당된 작업 또는 문제에 대해 시작할 시기를 검토합니다. 기본적으로 공동 작업자는 작업이 할당되고 작업이 시작될 준비가 되면 시작됩니다. 변경하려면 **편집** 아이콘을 클릭하고 트리거를 선택하십시오. 자세한 내용을 보려면 **트리거가 작동하는 방법**&#x200B;을 클릭하세요.
1. (조건부) 타회사 또는 사용자 지정 에이전트를 선택한 경우 **Collaborator의 작업이 완료된 후** 영역에서 Collaborator가 수행할 작업을 전환할 수 있습니다.

   * 알림 보내기: 에이전트는 업데이트 스트림에 댓글을 달며 작업을 요청하거나, 에이전트를 할당하거나, 프로젝트를 소유한 사용자에게 태그를 지정합니다.
   * 텍스트 기반 문서 업로드
   * 작업을 완료로 표시
   * 작업 필드 쓰기: 에이전트가 쓸 수 있는 양식 및 필드를 선택합니다.
   * 프로젝트 필드 쓰기: 에이전트가 쓸 수 있는 양식 및 필드를 선택합니다.

1. **저장**&#x200B;을 클릭합니다.

</div>

작업에 할당하는 방법을 포함하여 작업 에이전트에 대한 자세한 내용은 [작업 에이전트 사용](/help/quicksilver/manage-work/tasks/assign-tasks/use-task-collaborators.md)을 참조하십시오.

### 작업 에이전트용 에이전트 생성 모범 사례

Workfront에서 작업 에이전트로 사용할 에이전트를 생성할 때 도움이 되는 모범 사례는 다음과 같습니다. 모범 사례를 보려면 에이전트를 만드는 응용 프로그램의 섹션을 클릭합니다.

+++ Claude

1. [platform.claude.com](https://platform.claude.com/)의 클라우드 콘솔로 이동합니다.
1. API 키를 만듭니다.
   1. API 키에서 오른쪽 상단의 **키 만들기**&#x200B;를 클릭합니다.
   1. 이름 및 만료 날짜를 입력합니다.
   1. 키를 복사하여 안전하고 안전한 곳에 저장하십시오. Workfront에서 작업 에이전트를 구성하려면 이 키가 필요합니다.

1. 환경을 만듭니다.
   1. **관리 에이전트** > **환경**&#x200B;에서 오른쪽 상단의 **환경 만들기**&#x200B;를 클릭합니다.
   1. 해당되는 경우 이름 및 호스팅 유형을 제공합니다.
   1. 필요에 따라 공유 패키지 및 메타데이터를 구성합니다. 환경은 여러 에이전트에서 재사용되고 공유 패키지 및 메타데이터를 허용할 수 있습니다.
      환경 ID는 왼쪽 상단 모서리의 환경 이름 아래에 표시됩니다.

1. 에이전트를 만듭니다.
   1. 관리 에이전트 > 에이전트에서 오른쪽 상단의 **에이전트 만들기**&#x200B;를 클릭합니다.
   1. 이름, 모델, 시스템 프롬프트, 스킬 및 도구를 입력합니다. 작업 에이전트는 작업 컨텍스트를 이 에이전트로 전달한 다음 작업을 실행하므로 설명하십시오.
      에이전트 ID는 왼쪽 상단 모서리의 에이전트 이름 아래에 나타납니다.

1. Workfront에서 작업 에이전트를 구성합니다.
   1. API 키, 환경 ID 및 에이전트 ID를 입력합니다
   1. 확인하려면 **연결 테스트**&#x200B;를 클릭하십시오.

1. Workfront 작업에 작업 에이전트를 할당합니다.
   1. 작업 에이전트는 모든 전임 작업이 완료된 후 실행됩니다.

+++
<!--
+++ Copilot Studio


+++
-->

## 프로젝트 코디네이터 구성

프로젝트 코디네이터는 프로젝트 상태를 모니터링하고 작업을 추적하는 데 도움이 되는 기본 공동 작업자입니다. 작업 에이전트와 달리 프로젝트 코디네이터는 외부 에이전트를 구성할 필요가 없습니다.


{{step-1-to-setup}}

1. 왼쪽 탐색에서 **AI 공동 작업자**&#x200B;를 클릭합니다.
1. 화면 오른쪽 상단의 **새 공동 작업자**&#x200B;를 클릭합니다.
1. 프로덕션 환경에서 **프로젝트 코디네이터**&#x200B;를 선택한 다음 **계속**&#x200B;을 클릭합니다.

   또는

   <span class="preview">미리 보기 환경의 **Collaborator 추가** 페이지에서 **Adobe 기본 공동 작업자**&#x200B;에서 **프로젝트 코디네이터**.</span>

1. **AI 공동 작업자 이름** 필드에 프로젝트 코디네이터의 이름을 입력하십시오. 프로젝트에서 공동 작업자로 표시되는 이름입니다.
1. (선택 사항) **AI Collaborator 설명** 필드에 프로젝트 코디네이터가 수행하는 작업 또는 목적에 대한 설명을 입력합니다.
1. **액세스 수준** 필드에서 프로젝트 코디네이터의 액세스 수준을 선택합니다. 이 액세스 수준은 사용자가 수행할 수 있는 작업을 제어하는 것과 같은 방식으로 공동 작업자가 프로젝트에서 수행할 수 있는 작업을 제어합니다.
1. (선택 사항) **그룹** 필드에서 프로젝트 코디네이터와 연결할 그룹을 선택합니다.

   >[!NOTE]
   >
   >그룹 관리자인 경우 이 필드에는 관리자인 그룹만 표시됩니다. 그룹 관리자는 그룹을 하나 이상 선택해야 합니다.

1. **코디네이터 작업** 영역에서 프로젝트 코디네이터가 프로젝트 업데이트를 보내는 방법을 지정합니다. 이러한 작업을 수행하려면 프로젝트 코디네이터에게 권한이 있어야 합니다. 프로젝트 코디네이터는 프로젝트 및 해당 작업에 대해 댓글을 달 수도 있습니다.

   프로젝트 업데이트에는 진행 상황 요약, 프로젝트 상태, 지연 또는 위험 상태의 작업 또는 승인, 누락된 필드 또는 할당 등이 포함될 수 있습니다.

   * **Cadence** 필드에서 프로젝트 코디네이터가 업데이트를 매일 전송하는지 또는 매주 전송하는지 여부를 선택합니다.
   * (조건부) 주간을 선택한 경우 **일** 필드에서 업데이트를 전송할 요일을 선택합니다.
   * **시간** 필드에서 업데이트를 보낼 시간을 선택합니다.
   * **시간대** 필드에서 업데이트 시간의 시간대를 선택합니다.
   * **업데이트를 받는 사람** 필드에서 업데이트가 프로젝트 소유자에게 갈 것인지 프로젝트 이해 당사자에게 갈 것인지를 선택합니다. 기본값은 프로젝트 소유자입니다.

1. **저장**&#x200B;을 클릭합니다.

프로젝트 코디네이터를 저장한 후 사용자가 사용하는 레이아웃 템플릿의 프로젝트 헤더에 **프로젝트 코디네이터** 필드를 추가하십시오. 사용자는 헤더에서 필드를 사용할 수 있을 때까지 프로젝트에 프로젝트 코디네이터를 할당할 수 없습니다.

자세한 지침은 [레이아웃 템플릿을 사용하여 개체 머리글 사용자 지정](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-object-headers.md)을 참조하십시오.

프로젝트에 할당하는 방법을 포함하여 프로젝트 코디네이터에 대한 자세한 내용은 [프로젝트 코디네이터 공동 작업자 사용](/help/quicksilver/manage-work/projects/manage-projects/use-project-coordinator.md)을 참조하십시오.

## AI 공동 작업자 관리

기존 AI 공동 작업자를 편집, 복사 및 삭제할 수 있습니다.

>[!NOTE]
>
>그룹 관리자는 자신이 관리자인 그룹과 연결된 AI 공동 작업자만 보고 상호 작용할 수 있습니다. 다른 그룹도 주어진 AI 공동 작업자와 연결된 경우 그룹 관리자는 이를 볼 수 있지만 편집할 수는 없습니다.

{{step-1-to-setup}}

1. 왼쪽 탐색에서 **AI 공동 작업자**&#x200B;를 클릭합니다.
1. (조건부) Collaborator를 편집하려면 편집할 Collaborator의 이름을 클릭하고 Collaborator 편집 창에서 편집한 다음 **저장**&#x200B;을 클릭합니다.
1. (조건부) Collaborator를 삭제하려면 삭제하려는 AI Collaborator 행에서 삭제 아이콘 ![삭제 아이콘](assets/delete-collaborator-icon.png)을 클릭한 다음 **삭제**&#x200B;를 클릭합니다.
