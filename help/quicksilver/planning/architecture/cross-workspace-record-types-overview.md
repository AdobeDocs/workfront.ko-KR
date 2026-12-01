---
title: Cross-workspace 레코드 유형 개요
description: 레코드 종류를 전역 또는 연결할 수 있도록 설정할 수 있습니다. 글로벌 레코드 유형은 Adobe Workfront Planning의 중앙 또는 기본 작업 영역에서 여러 작업 영역에 추가할 수 있지만 연결 가능한 레코드 유형은 자체 작업 영역이 아닌 다른 작업 영역에서 연결할 수 있습니다.
feature: Workfront Planning
role: User, Admin
author: Alina
recommendations: noDisplay, noCatalog
exl-id: aeedd871-dcd3-4fb3-bfc5-99db3e7c9296
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/G0zsfMcj1dSM-QN3lPprt8rPSoG1Wli4lWqDzMiG3c4'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: a0dacc9f-0e23-495b-8e9f-a77c2e60b40c
    internal-label: Work management
subfeature_v2:
  - id: eb361af2-3e4f-4a79-b5f3-7a344ac5794c
    internal-label: Workfront Planning
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
source-git-commit: bf43ee21c6121fb6f016614c26f3fe3e707a9836
workflow-type: tm+mt
source-wordcount: '1973'
ht-degree: 0%
---
# 작업 영역 간 레코드 유형 개요

<span class="preview">이 페이지에서 강조 표시된 정보는 아직 일반적으로 사용할 수 없는 기능을 참조합니다. 모든 고객을 위한 미리보기 환경에서만 사용할 수 있습니다. 미리보기에 릴리스된 후 빠른 릴리스를 활성화한 고객을 위해 프로덕션 환경에서도 매월 동일한 기능을 사용할 수 있습니다. </span>

<span class="preview">빠른 릴리스에 대한 자세한 내용은 [조직의 빠른 릴리스 사용 또는 사용 안 함](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md).</span>을 참조하세요.


{{planning-important-intro}}

Adobe Workfront Planning에서 레코드 유형에 대해 작업 영역 간 기능을 활성화할 수 있습니다. 작업 영역 간 레코드 유형은 두 개 이상의 작업 영역에서 참조하거나 액세스할 수 있습니다.

>[!IMPORTANT]
>
>기록 유형에 대해 교차 작업 영역 기능을 활성화하려면 조직에서 다음 패키지를 구매해야 합니다.
>
>연결 가능한 레코드 유형을 구성하려면:
>
>
>* 모든 Workfront 패키지 및 모든 Planning 패키지
>
>   또는
>
>* 모든 워크플로우 및 Planning Prime 또는 Ultimate 패키지
>
>글로벌 레코드 유형을 구성하려면 다음을 수행합니다.
>
>* 모든 Workfront 패키지 및 Planning Plus 패키지
>     
>   또는
>
>* 모든 워크플로우 및 Planning Prime 또는 Ultimate 패키지
>
>각 Workfront Planning 패키지에 포함된 내용에 대한 자세한 내용은 Workfront 계정 담당자에게 문의하십시오.
>자세한 내용은 [Adobe Workfront Planning 액세스 개요](/help/quicksilver/planning/access/access-overview.md)를 참조하십시오.

다음은 레코드 유형의 작업 영역 간 기능입니다.

* **글로벌 레코드 종류**: 사용자가 관리하는 다른 작업 영역에 글로벌 레코드 종류를 추가할 수 있습니다.

* **연결 가능한 레코드 종류**: 사용자는 다른 작업 영역에서 이 레코드 종류에 연결할 수 있습니다.

이 문서에서는 작업 영역 간 레코드 유형에 대한 개요를 제공합니다. 레코드 종류의 작업 영역 간 기능을 정의하는 방법에 대한 자세한 내용은 [레코드 종류에 대한 작업 영역 간 기능 구성](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md)을 참조하십시오.

## 글로벌 레코드 유형 개요

글로벌 레코드 유형은 Workfront Planning의 중앙 또는 기본 작업 영역에서 여러 작업 영역에 추가할 수 있습니다.

일반적인 워크플로우를 사용하여 여러 팀 조직을 위한 Workfront Planning을 구현할 때 각 팀의 작업 영역에 추가하여 작업을 캡처 및 관리할 수 있는 주요 레코드 유형(예: 캠페인 또는 결과물)에 대한 일관된 구조와 메타데이터를 정의해야 할 수 있습니다.

중앙 수준으로 롤업하려면 각 팀의 작업이 필요할 수도 있습니다.

이러한 워크플로우에서는 한 작업 공간에 모든 것을 추가하거나 모든 작업 공간에 조직의 모든 사람을 추가할 필요 없이 팀 간 가시성을 잠금 해제하면서 팀이 작업을 일관되게 캡처하도록 할 수 있습니다. 글로벌 레코드 유형을 사용하여 이를 수행할 수 있습니다.

글로벌 레코드 유형을 사용하려면 다음을 수행하십시오.

1. 관리하는 작업 영역에서 레코드 유형을 전역으로 구성합니다.

   작업 영역 관리자는 표준 라이선스를 가진 사용자, 팀, 그룹, 역할 및 회사에 권한을 부여하여 선택한 레코드 유형을 자신이 관리하는 작업 영역에 추가할 수 있습니다.

   원래 레코드 유형은 원래 작업 영역에 존재하지만 다른 작업 영역에서 볼 수 있게 됩니다.

   자세한 내용은 [레코드 형식에 대한 작업 영역 간 기능 구성](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md)을 참조하십시오.
1. 글로벌 레코드 유형으로 구성된 기존 작업 영역에서 보조 작업 영역에 레코드 유형을 추가합니다.

   기록 유형은 다음 작업 공간에 존재합니다.

   * 글로벌 레코드 유형으로 지정된 원래 작업 영역입니다.
   * 보조 작업 영역.

   자세한 내용은 [다른 작업 영역에서 기존 레코드 형식 추가](/help/quicksilver/planning/architecture/add-existing-record-types-from-another-workspace.md)를 참조하십시오.

   다음 섹션에서는 글로벌 레코드 유형과 원래 또는 보조 작업 공간에서 글로벌 레코드 유형이 작동하는 방식에 대한 고려 사항을 설명합니다.

### 원래 기본 작업 영역의 글로벌 레코드 유형에 대한 고려 사항

글로벌로 구성된 레코드 종류에는 다음 속성이 있습니다.

* 모든 정보(모양, 원본 필드)는 원본 작업공간에서만 편집할 수 있습니다.

* 원래 작업공간의 글로벌 레코드 유형에 대해 다음 작업을 수행할 수 있습니다.

  * 편집

    글로벌 레코드 유형 편집에는 해당 모양, 작업 영역 간 기능 및 원본 작업 영역에서 만들어진 모든 필드 편집이 포함됩니다.
  * 공유

    레코드 유형을 공유하면 작업 공간에 사용자가 추가되고 해당 사용자와 레코드가 공유됩니다.
  * 삭제

    글로벌 레코드 유형이 추가된 모든 보조 작업 영역에서 if의 모든 인스턴스를 삭제한 후에만 원래 작업 영역에서 글로벌 레코드 유형을 삭제할 수 있습니다.

    자세한 내용은 [레코드 종류 삭제](/help/quicksilver/planning/architecture/delete-record-types.md)를 참조하세요.
  * 다른 작업 영역에서 연결 가능하도록 설정
  * 요청 양식 만들기 및 관리
  * 자동화 제작 및 관리
  * 비즈니스 규칙 만들기 및 관리

* 다음 레코드는 글로벌 레코드 유형의 기본 작업 공간에 표시됩니다.

  * 기본 작업 영역의 글로벌 레코드 유형에서 추가된 레코드
  * 추가된 보조 작업 영역의 글로벌 레코드 유형에서 추가된 레코드

    보조 작업공간에서 추가하는 레코드는 기본 작업공간에서 롤업되고 표시됩니다. 원래 주 작업 영역의 모든 구성원은 해당 구성원에 대한 보기 권한을 갖게 되며 보조 작업 영역에 대한 권한이 없는 경우에도 주 작업 영역에서만 레코드를 볼 수 있습니다.
* 추가된 위치에 따라 기본 작업 영역에 표시된 레코드에 대한 다음 권한 시나리오가 있습니다.

  * 작업공간 및 원래 글로벌 레코드 유형에 대한 권한과 마찬가지로 기본 작업공간에서 생성된 레코드에 대한 권한이 있습니다.
  * 보조 작업 공간에서 생성된 레코드에 대한 권한은 보조 작업 공간에서 생성된 레코드 및 해당 공간의 글로벌 레코드 유형에 대한 권한과 동일합니다.

  <!--
    Removed this as this was too confusing: 
    * When the original global record type is added to multiple secondary workspaces, users gain the following visibility to the records added to the global record types: 
        * Members of the original workspace automatically gain View permissions to all records added from any workspace, even if they are  not members of those workspaces. They can view these records in the following workspaces, only if they are a member of these following workspaces: 
            * The primary workspace
            * The secondary workspace where the records were added. Secondary workspace members can view only records from workspaces where they are a member.
    -->

* 글로벌 레코드 유형에 연결된 레코드 유형은 이 레코드 유형이 추가된 작업 영역에서 연결에 사용할 수 있습니다.

  예를 들어, 지역 레코드 유형과 연결된 캠페인 글로벌 레코드 유형이 있고 캠페인 레코드 유형을 보조 작업 공간에 추가한 경우, 지역은 보조 작업 공간에서 서로 연결할 수 있게 됩니다. 이제 보조 작업 영역 구성원은 캠페인을 만들고 지역에 연결할 수 있습니다.

* 원래 작업 영역에서 글로벌 레코드 유형에 대해 생성된 필드는 레코드 유형이 추가된 모든 작업 영역에서 볼 수 있습니다.

  원래 작업 영역에서만 필드 설정을 편집할 수 있습니다.

  원래 작업 영역에서 생성된 필드의 설정은 보조 작업 영역에 대한 권한에 관계없이 모든 구성원의 보조 작업 영역에서 읽기 전용입니다.

  보조 작업 영역 관리자는 원래 작업 영역에 구성된 필드의 필드 설정을 수정할 수 없습니다. 원래 작업 영역의 작업 영역 관리자만 원래 작업 영역에서 필드 설정을 수정할 수 있습니다.

  <!--<span class="preview">Fields created for the global record types in their secondary workspaces are not visible in the primary workspace.</span>-->

### 보조 작업 영역의 글로벌 레코드 유형에 대한 고려 사항

* 보조 작업 영역 기여자는 팀 작업 영역에서 글로벌 레코드 유형에 대한 기여 권한을 받습니다. 보조 작업 영역에서 레코드를 추가하고 관리할 수 있습니다.

* 보조 작업 영역 뷰어는 팀 작업 영역에서 글로벌 레코드 유형에 대한 보기 권한을 받습니다. 레코드를 추가하고 관리할 수 없습니다.

* 보조 작업 영역 관리자는 보조 작업 영역의 글로벌 레코드 유형에서 추가된 레코드 유형에 대해 다음과 같은 추가 작업을 수행할 수 있습니다.

  * 삭제하십시오.

    보조 작업 영역에서 레코드 유형을 삭제하면 보조 작업 영역에서만 레코드 유형이 제거됩니다. 보조 작업 영역에서 추가된 레코드도 보조 공간에서 삭제됩니다. 보조 공간에 추가된 레코드는 기본 작업 공간에 남아 있습니다. 레코드 유형은 원래 작업 공간이나 추가된 다른 보조 작업 공간에서 삭제되지 않습니다.

    자세한 내용은 [레코드 종류 삭제](/help/quicksilver/planning/architecture/delete-record-types.md)를 참조하세요.

  * 공유

    보조 작업 공간에서 글로벌 레코드 유형을 공유하면 다음과 같은 결과가 발생합니다.

    * 사용자가 보기 권한이 있는 작업 영역에 추가됩니다.
    * 사용자는 보조 작업 영역에서 글로벌 레코드 유형의 모든 레코드에 대해 동일한 권한을 받습니다.
  * 레코드 유형의 보기를 공유합니다.

    보조 작업 영역의 글로벌 레코드 유형에서는 보기를 공개적으로 공유할 수 없습니다. 보조 작업 영역 내부에서만 보기를 공유할 수 있습니다. 원래 작업 영역에서 글로벌 레코드 유형에 대한 보기를 내부적으로 공개적으로 공유할 수 있습니다.

    자세한 내용은 [보기 공유](/help/quicksilver/planning/access/share-views.md)를 참조하십시오.

  <div class="preview">

  * 비즈니스 규칙 만들기 및 관리

    보조 작업 영역의 레코드 유형에 추가된 비즈니스 규칙은 이 작업 영역의 레코드에만 적용됩니다.

  </div>

  <!--
    move the second div below this bullet at release: 
    * Add new fields

        The fields exist only in the secondary workspace and they are not visible in any other workspace. 

        A view shared from the secondary workspace will not be accessible in any other workspace if it contains fields created in those workspaces. 
        
        Only fields created in the primary workspace are visible in other workspaces. 
    -->



<!--
These two capabilities will come later - and edit some of the bullets below after these capabilities are released:
 
* Add request forms to it
* Add automations to it
-->

* 보조 작업 영역의 글로벌 레코드 유형에 대해 다음 작업을 수행할 수 있는 사용자는 없습니다.

  * 편집

    모양, 작업 영역 간 기능 또는 원본 작업 영역에서 추가된 필드는 편집할 수 없습니다.
  * 자동화 제작 및 관리
  * 요청 양식 만들기 및 관리

    보조 레코드 유형 페이지의 요청 양식을 사용하거나 기본 글로벌 레코드 유형에 대해 생성된 요청 양식을 작성하고 Workspace 필드를 업데이트할 때 레코드를 저장할 작업 영역을 구체적으로 표시하여 보조 레코드 유형에 대한 레코드를 생성할 수 있습니다.
    자세한 내용은 [레코드를 만들도록 Adobe Workfront Planning 요청 제출](/help/quicksilver/planning/requests/submit-requests.md)을 참조하십시오.


* 보조 작업 영역에 추가된 레코드는 이러한 작업 영역에 대한 보기 이상의 권한이 있는 경우 다음 작업 영역에서 볼 수 있습니다.

  * 추가된 보조 위치
  * 글로벌 레코드 유형의 원래 기본 작업 영역

* 다음 시나리오는 보조 작업 공간에서 생성된 레코드에 액세스하는 데 사용됩니다.

  * 원래 작업 영역에 대한 관리 권한이 있고 보조 작업 영역에 대한 권한이 없는 경우 원래 작업 영역의 보조 작업 영역에서 추가된 레코드를 볼 수 있지만, 원래 작업 영역에서 관리할 수는 없습니다.
  * 원래 및 보조 작업 영역에 대한 관리 권한이 있는 경우 글로벌 레코드 유형의 원래 작업 영역과 해당 작업 영역이 추가된 보조 작업 영역 모두에서 레코드를 관리할 수 있습니다.
  <!--
    not anymore: * You can view the records in additional secondary workspaces where the global record type is added only if you have View permissions to those workspaces
    -->
* 보조 작업 영역에서는 글로벌 레코드 유형의 보기를 공개적으로 공유할 수 없습니다.

### 글로벌 레코드 유형의 연결에 대한 액세스 권한

* 원본 작업공간의 글로벌 레코드 유형에 연결된 레코드 유형은 글로벌 레코드 유형이 추가된 다른 작업공간에서 볼 수 있으며 글로벌 레코드 유형이 추가된 보조 작업공간에서 연결에 사용할 수 있습니다.

<div class="preview">

* 두 개의 연결된 글로벌 레코드 유형이 보조 작업 영역에 추가되면 작업 영역 간 연결을 해제하고 레코드를 로컬로 연결할 수 있습니다.

  각 보조 레코드 유형은 두 레코드 유형에 대한 자체 레코드만 표시하며 서로 연결할 수 있습니다. 글로벌 작업 영역 및 다른 보조 작업 영역의 레코드가 더 이상 표시되지 않습니다.

</div>

### 글로벌 레코드 유형의 API 액세스

Workfront Planning API를 사용하여 보조 작업 공간에서 글로벌 레코드 유형에 레코드를 추가할 때 시스템은 사용자가 글로벌 레코드 유형의 원래 작업 공간에서 레코드를 만들 수 있는 액세스 권한이 있는지 확인합니다.

다음과 같은 경우:

* 사용자에게 액세스 권한이 있는 경우 글로벌 레코드 유형의 원래 작업 영역에 레코드가 생성됩니다.

* 사용자에게 액세스 권한이 없는 경우 글로벌 레코드 유형의 원래 작업 영역에 액세스할 수 없고 레코드를 만들 수 있는 작업 영역 ID를 제공해야 한다는 오류가 표시됩니다.

## 연결 가능한 레코드 유형 개요

관리하는 모든 작업 영역에서 연결 가능한 것으로 정의된 레코드 유형에 연결할 수 있습니다.

팀에는 다른 작업 영역의 레코드 유형에 연결된 레코드가 필요하거나 다른 작업 영역의 레코드에 속한 레코드에서 캡처된 정보를 보아야 할 수 있습니다. 레코드 종류를 연결 가능한 것으로 지정하여 이 구성을 수행할 수 있습니다.

연결 가능한 레코드 유형을 사용하려면 다음을 수행하십시오.

1. 특정 작업 영역에서 연결할 수 있도록 레코드 종류를 구성하십시오.

   작업 영역 관리자는 연결할 수 있는 지정된 레코드 유형의 작업 영역을 선택할 수 있습니다.

   원본 레코드 유형은 원본 작업 공간에 존재하며 다른 작업 공간에서 로 연결할 수 있습니다.

   >[!TIP]
   >
   >시스템 관리자만 시스템의 모든 작업 영역에서 연결 가능한 레코드 종류를 지정할 수 있습니다. 다른 모든 작업 영역 관리자는 레코드 유형에 연결할 특정 작업 영역을 지정할 수 있습니다.
   >
   >자세한 내용은 [레코드 형식에 대한 작업 영역 간 기능 구성](/help/quicksilver/planning/architecture/configure-record-type-cross-workspace-capabilities.md)을 참조하십시오.
1. 관리하는 다른 작업 영역에서 연결 가능한 것으로 지정된 레코드 유형에 연결합니다.

   자세한 내용은 [레코드 종류 연결](/help/quicksilver/planning/architecture/connect-record-types.md)을 참조하세요.
