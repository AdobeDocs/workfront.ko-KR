---
product-area: documents
navigation-topic: approvals
title: 통합 검토 및 승인을 위해 Workfront Fusion 시나리오 업데이트
description: 조직에서 Workfront 클라우드 스토리지와 통합 검토 및 승인을 채택함에 따라 레거시 Workfront 증명을 기반으로 구축된 Adobe Fusion 시나리오를 인벤토리, 분류 및 수정합니다.
author: Courtney
feature: Work Management, Digital Content and Documents
role: Admin
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 090bfa3ad1685d5f760abd7ddb0763290a4e9304
workflow-type: tm+mt
source-wordcount: '855'
ht-degree: 0%
---
# 통합 검토 및 승인을 위해 Workfront Fusion 시나리오 업데이트

조직이 Adobe 클라우드 스토리지로 이동하면 일부 Workfront Fusion 시나리오가 Adobe 클라우드 스토리지를 사용하는 프로젝트와 호환되도록 업데이트해야 합니다. Workfront Proof을 사용하거나, 프로젝트를 만들거나, 문서를 사용하여 작업하는 시나리오가 영향을 받을 가능성이 가장 높습니다. 기존 Workfront 스토리지의 프로젝트에서만 작동하는 시나리오는 오늘날처럼 계속 작동합니다.

Fusion 마이그레이션 평가 기술은 Adobe Workfront Fusion MCP 서버를 통해 시나리오를 읽고 변경이 필요한 항목과 그 다음 작업을 알려줍니다. Claude, ChatGPT 또는 Copilot과 같은 지원되는 AI 에이전트 플랫폼에서 사용합니다.

시나리오가 사용하는 프로젝트를 사용하는 그룹에 대해 Workfront 관리자가 Adobe 클라우드 스토리지를 켜기 전에 평가를 실행합니다. 이렇게 하면 영향을 받는 시나리오를 먼저 업데이트할 수 있습니다.

조직이 Adobe 클라우드 스토리지로 이동할 때 변경되는 사항에 대한 요약을 보려면 [Adobe 클라우드 스토리지에서 Workfront으로 이동](/help/quicksilver/review-and-approve-work/workfront-storage.md)을 참조하십시오.

## 전제 조건

이 스킬을 사용하기 전에 다음을 수행해야 합니다.

* Adobe Workfront Fusion MCP 서버를 사용하여 Fusion을 AI 에이전트 플랫폼에 연결합니다. 자세한 내용은 Workfront Fusion 설명서의 [Adobe Workfront Fusion MCP 서버 구성](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)을 참조하십시오.
* 활성 Adobe Workfront Fusion 라이선스가 있고 검토할 Fusion 조직에 액세스할 수 있습니다.
* 검토할 시나리오에 대한 액세스 권한을 부여하는 Fusion 사용자 역할 및 팀 역할이 있어야 합니다.
* Claude, ChatGPT 또는 Copilot과 같은 기술을 지원하는 MCP 호환 AI 에이전트 플랫폼에 액세스할 수 있습니다.

>[!IMPORTANT]
>
>스킬은 시나리오를 읽기만 합니다. 생성, 실행, 업데이트 또는 삭제되지 않습니다.


## 스킬 설치

AI 아젠틱 플랫폼에서 스킬을 한 번 설치한 다음 새로운 대화를 시작하여 사용해 보십시오.

* **클라우드**: 사용자 지정 > 기술에서 스킬 파일을 업로드합니다. 자세한 내용은 클라우드 문서에서 [클라우드에서 기술 사용](https://support.claude.com/en/articles/12512180-use-skills)을 참조하십시오.
* **ChatGPT**: 플러그인 > 스킬에서 스킬을 업로드합니다. 자세한 내용은 ChatGPT 설명서의 [ChatGPT의 기술](https://help.openai.com/en/articles/20001066-skills-in-chatgpt)을 참조하십시오.
* **Copilot**: Copilot 에이전트 또는 작업 영역에 기술을 추가합니다. 자세한 내용은 다음 문서를 참조하십시오.
  * Microsoft Copilot Studio 설명서의 [에이전트에 기존 기술을 추가](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/skills-add-existing)
  * GitHub Copilot 설명서의 [GitHub Copilot용 에이전트 기술 추가](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills)

스킬이 설치되었는지 확인하려면 에이전트에게 사용 가능한 스킬을 나열하도록 요청하십시오.

## 기술로 할 수 있는 작업

스킬을 설치한 후 에이전트에게 시나리오를 자연어로 검토하도록 요청하십시오. 이 기술을 사용하여 다음을 수행할 수 있습니다.

* **단일 시나리오를 검토합니다.** 시나리오가 영향을 받는지 여부, 영향을 받는 이유 및 이를 수정하는 방법을 알아봅니다. 한 가지 시나리오로 시작하는 것이 좋습니다.
* **모든 시나리오를 검토합니다.** 작업을 계획할 수 있도록 필요한 주의력으로 시나리오를 그룹화한 요약을 얻으십시오.
* **Workfront Proof을 사용하는 시나리오를 찾습니다.** 이러한 시나리오는 재구성이 가장 필요할 수 있습니다.
* **다음 단계를 지우세요.** 영향을 받는 각 시나리오에 대해 스킬은 시나리오를 업데이트할지, 다시 빌드할지 또는 승인 템플릿과 같은 기본 기능으로 대체할지를 설명합니다.
* **새 시나리오를 만들 때 확인합니다.** 나중에 만드는 시나리오를 검토하여 Adobe 클라우드 스토리지와 통합 검토 및 승인과 호환되는지 확인하십시오.

### 프롬프트 예

* *Fusion 마이그레이션 평가 기술을 사용하여 활성 시나리오를 검토하고 Adobe 클라우드 저장소로 이동하기 전에 변경이 필요한 항목을 알려 주십시오.*
* *내 시나리오 중 Workfront Proof을 사용하는 시나리오는 무엇입니까?*
* *Adobe 클라우드 저장소 프로젝트를 사용하기 전에 이 시나리오에 필요한 사항은 무엇입니까?*

둘 이상의 Fusion 조직에 액세스할 수 있는 경우 대화 중에 조직을 전환할 수 있습니다. 에이전트에게 조직의 목록을 작성하도록 한 다음, 검토할 조직으로 전환하도록 요청하십시오. 예: _마케팅 운영 조직으로 전환_.

시나리오를 다시 작성할 때에는 Adobe Workfront 통합 검토 및 승인 커넥터를 사용하는 것이 좋습니다. 자세한 내용은 Workfront Fusion 설명서의 [Adobe Workfront 통합 검토 및 승인 모듈](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/references/apps-and-their-modules/adobe-connectors/workfront-review-and-approvals-modules)을 참조하십시오.

>[!NOTE]
>
>스킬이 시나리오의 다음 단계를 결정할 수 없는 경우가 있습니다. 이 경우 Workfront 고객 지원 센터에 문의하십시오. Fusion 마이그레이션 평가 스킬을 사용했음을 알리고 해당 시나리오에 대한 스킬의 검색 결과를 포함시킵니다.

## 스킬 다운로드

[Fusion 마이그레이션 평가 기술 다운로드](assets/fusion-acs-ura-migration.zip)

## 관련 문서

* [Adobe Workfront Fusion MCP 서버 구성](https://experienceleague.adobe.com/en/docs/workfront-fusion/using/set-up-and-manage-fusion/use-fusion-mcp-server/configure-fusion-mcp-server)
* [Adobe 클라우드 스토리지의 Workfront으로 이동](/help/quicksilver/review-and-approve-work/workfront-storage.md)
* [통합 검토 및 승인 개요](/help/quicksilver/review-and-approve-work/document-reviews-and-approvals/document-approvals-overview.md)
* [통합 검토 및 승인 시작](/help/quicksilver/review-and-approve-work/get-started-with-unified-approvals.md)
