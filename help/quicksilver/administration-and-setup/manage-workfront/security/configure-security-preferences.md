---
user-type: administrator
product-area: system-administration;user-management;setup
navigation-topic: security
title: 시스템 환경 설정 구성
description: Adobe Workfront 관리자는 보안 환경 설정을 포함하여 Workfront 시스템에 대한 환경 설정을 구성할 수 있습니다.
author: Becky
feature: System Setup and Administration
role: Admin
exl-id: f92ceed7-b191-425b-9fff-1b0947f32db8
last-update: 2026-04-01T18:03:50.000Z
git-commit-file: b03dbe8e217593e0f3a6fcd522148dcd8b7670b8
TQID: 'https://experienceleague.adobe.com/46D3BBajFk39FP-dMDk0SuSSGM5nYPKas11Bs159R9Y'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: d5896d07-2812-5418-8b18-8957a0d7f0fb
    internal-label: System Setup and Administration
subfeature_v2:
  - id: e147ce9d-7675-49bd-8a32-44f27d865560
    internal-label: Get started
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 79d16240fafd23700fc6dcfb297aad66747ad7cc
workflow-type: tm+mt
source-wordcount: '1642'
ht-degree: 7%
---
# 시스템 환경 설정 구성

<!--
DON'T DELETE, DRAFT OR HIDE THIS ARTICLE. IT IS LINKED TO THE PRODUCT, THROUGH THE CONTEXT SENSITIVE HELP LINKS.</p>
-->

<!--Audited: 05/2024-->

{{preview-fast-release-general}}

{{important-admin-console-onboard}}

Adobe Workfront 관리자는 다음을 포함하여 Workfront 시스템에 대한 환경 설정을 구성할 수 있습니다.

* 모바일 앱 및 기타 통합 애플리케이션에서 Workfront에 액세스
* iframe에 Workfront 포함 규칙

시스템 환경 설정에서 변경한 사항은 시스템의 모든 사용자와 Workfront에서의 경험에 영향을 줍니다.

Workfront 구현 중에 시스템 환경 설정을 구성하고, 그 이후에 가끔씩만 다시 방문하는 것이 좋습니다.

## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table style="table-layout:auto"> 
 <col> 
 <col> 
 <tbody> 
  <tr> 
   <td role="rowheader">Adobe Workfront 패키지</td> 
   <td><p>Any</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">Adobe Workfront 라이선스</td> 
   <td><p>표준</p><p>플랜</p></td> 
  </tr> 
  <tr> 
   <td role="rowheader">액세스 수준 구성</td> 
   <td> <p>Workfront 관리자여야 합니다.</p> </p> </td> 
  </tr> 
 </tbody> 
</table>

자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.

+++

## 시스템 환경 설정 구성

{{step-1-to-setup}}

1. 왼쪽 패널에서 **시스템** > **기본 설정**&#x200B;을 클릭합니다.

1. 다음 필드 중 하나를 선택하여 조직에 대한 설정을 설정합니다.

   <table style="table-layout:auto"> 
    <col> 
    <col> 
    <tbody> 
     <tr> 
         <td role="rowheader"> <p>빠른 릴리스 프로세스 활성화</p> </td> 
         <td>분기별 릴리스 대신 조직에 대한 월별 Workfront 릴리스를 활성화할 수 있습니다.</p><p>빠른 릴리스 프로세스에 대한 자세한 내용은 <a href="/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-fast-release-process.md" class="MCXref xref">조직의 빠른 릴리스 사용 또는 사용 안 함</a>을 참조하세요.</p></td> 
        </tr> 
        <tr> 
         <td role="rowheader"> <p>iframe에 Workfront 포함 허용</p> </td> 
         <td>Workfront을 iframe에 포함할 수 있습니다.<p>이 옵션은 기본적으로 비활성화되어 있습니다.</p><p><b>중요</b>: iframe에 웹 기반 응용 프로그램을 표시하면 응용 프로그램이 클릭재킹 보안 취약성이 발생할 수 있습니다.</p></td> 
        </tr> 
        <tr> 
         <td role="rowheader">Office 365 추가 기능에서 SAML 2.0 인증 허용</td> 
         <td> <p>Workfront을 SAML 2.0 Single Sign-On 솔루션과 통합할 때 Office 365 추가 기능에 대한 iframe에서만 Workfront을 포함할 수 있습니다. </p> <p>이 옵션은 기본적으로 활성화되어 있습니다.</p> <p><b>참고</b>: 위의 옵션 <strong>iframe에 Workfront 포함 허용</strong>을 사용하면 <strong>Office 365 추가 기능에서 SAML 2.0 인증 허용</strong> 옵션이 활성화되고 흐리게 표시됩니다.</p> </td> 
        </tr> 
        <tr> 
         <td role="rowheader">외부 페이지 URL을 만들 때 세션 정보 사용을 활성화합니다.</td> 
         <td> <p>대시보드에 외부 페이지를 추가할 때 사용자가 사이트의 세션 ID 정보를 사용할 수 있도록 허용합니다.</p> <p>이 옵션은 기본적으로 안전하지 않으며 꺼져 있습니다. 통합을 위해 대신 OAuth를 사용하는 것이 좋습니다.</p> <p>대시보드에 외부 페이지를 추가하는 방법에 대한 자세한 내용은 <a href="../../../reports-and-dashboards/dashboards/creating-and-managing-dashboards/embed-external-web-page-dashboard.md" class="MCXref xref">외부 웹 페이지를 대시보드에 포함</a>을 참조하십시오.</p> </td> 
        </tr> 
        <tr> 
         <td role="rowheader">사람들이 Workfront의 모바일 애플리케이션을 사용할 수 있도록 허용</td> 
         <td> <p>사용자가 모바일 앱(iPad 및 휴대폰 앱용 Workfront 보기)에 액세스할 수 있도록 허용합니다.</p> <p>이 옵션은 기본적으로 활성화되어 있습니다. </p> <p>Workfront 보기에 대한 자세한 내용은 <a href="../../../workfront-basics/mobile-apps/using-workfront-view/use-workfront-view.md" class="MCXref xref">Adobe Workfront 보기 사용</a>을 참조하세요. 모바일 앱에 대한 자세한 내용은 <a href="../../../workfront-basics/mobile-apps/using-the-workfront-mobile-app/use-the-mobile-app.md" class="MCXref xref">Adobe Workfront 모바일 앱 사용: 문서 색인</a>을 참조하십시오.</p> </td> 
        </tr> 
        <tr> 
      <td role="rowheader"> <p>이메일 주소를 사용하여 Workfront 계정이 없는 사람들과 공동 작업</p> </td> 
      <td>Workfront 사용자는 이름 대신 이메일 주소를 포함하여 Workfront 계정이 없는 사용자와 특정 항목을 공유할 수 있습니다. 사용자는 이메일 주소를 사용하여 외부 사용자와 다음 항목을 공유할 수 있습니다.
       <ul>
        <li>문서<br></li>
        <li>문서 요청<br></li>
        <li>문서 승인</li>
        <li>캘린더</li>
       </ul><p>이 옵션은 기본적으로 활성화되어 있습니다.</p> <p><b>중요</b>: 이 옵션을 사용하지 않도록 설정한 경우 Workfront 인스턴스에서 외부 사용자 액세스 수준을 사용할 수 없습니다. 자세한 내용은 <a href="../../../administration-and-setup/add-users/access-levels-and-object-permissions/default-access-levels-in-workfront.md" class="MCXref xref">기본 제공 액세스 수준</a>을 참조하세요.</p> </td> 
     </tr> 
     <!--
     <tr> 
      <td role="rowheader">Require external users to register with a password</td> 
      <td> <p>Requires external users to register before they are able to view items in Workfront. By default, this option is disabled. When you enable this option, people without a Workfront account who are included in certain updates by their email address, will be prompted to create an account before they can view the item they are included on. This creates an External User account for them.</p> <p>This option is disabled by default.</p> </td> 
     </tr> 
     <tr> 
      <td role="rowheader">Automatically log users out after</td> 
      <td> Lets you specify when a user is logged out of Workfront, after a period of inactivity. By default, users are logged out after 8 hours of inactivity. <p>This option also affects Workfront customers who are using a single sign-on solution.</p> <p>This setting is not available to organizations that have been migrated to Adobe IMS.</p></td> 
     </tr> 
     <tr> 
      <td role="rowheader">Automatically log mobile users out after </td> 
      <td>Lets you specify when a user is logged out of the Workfront application, after a period of inactivity. By default, users are logged out after 7 days of inactivity. <p>This option also affects Workfront customers who are using a single sign-on solution.</p> <p>This setting is not available to organizations that have been migrated to Adobe IMS.</p></td> 
     </tr>
     -->
     <tr> 
      <td role="rowheader">사용자 정의 도움말 URL</td> 
      <td>메인 메뉴 도움말 아이콘이 이동할 내부 사용자 정의 도움말 사이트를 정의할 수 있습니다. 자세한 내용은 <a href="/help/quicksilver/administration-and-setup/customize-workfront/brand-workfront/configure-custom-help-url.md">사용자 지정 도움말 URL 구성</a>을 참조하십시오.</p></td> 
     </tr>
    <tr> 
      <td role="rowheader">액세스 수준 내 자동 업그레이드 비활성화</td> 
      <td>기여자 액세스 수준에 대한 자동 업그레이드 프로세스를 비활성화할 수 있습니다. 이 설정을 선택하면 승인 결정 한도를 초과한 기여자 라이선스 사용자는 관리자가 수동으로 새 라이선스로 업그레이드해야 합니다.</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">우선 순위 작업 목록 활성화 </td> 
      <td>사용자에 대해 우선 순위 작업 목록 환경을 활성화하거나 비활성화하도록 선택할 수 있습니다. 사용자는 Workfront에 우선순위 아이콘을 계속 볼 수 있지만 기능에 액세스할 수는 없습니다. 우선 순위에 대한 자세한 내용은 <a href="/help/quicksilver/administration-and-setup/set-up-workfront/workfront-testing-environments/wf-preview-sandbox-environment.md">우선 순위 시작</a>을 참조하세요.</td> 
     </tr>
     <tr>
      <td>벌크 편집에서 항상 필수 필드 적용</td>
      <td><p>오브젝트를 벌크 편집할 때 사용자가 필수 필드에 정보를 입력하도록 할지 여부를 선택할 수 있습니다.</p> <p>이 옵션을 선택한 경우 벌크 편집 모드로 저장하기 전에 필수 필드에 값이 있어야 합니다. 필수 필드에 벌크로 선택된 하나 이상의 객체에 대한 값이 없으면 저장할 수 없습니다.</p> <p>이 옵션을 선택하지 않으면 사용자가 필드를 수정할 때만 필수 필드가 적용됩니다. 필드가 수정되지 않으면 선택 사항으로 처리되고 확인되지 않습니다.</p></td>
     </tr>
     <tr>
      <td><span class="preview">일괄 편집에서 고급 표시 논리 활성화</span></td>
      <td><span class="preview"><p>오브젝트를 벌크 편집할 때 고급 표시 논리를 적용할지 여부를 선택할 수 있습니다. (이 옵션은 고급 표시 논리에만 적용됩니다. 이 논리 유형에 액세스하려면 조직이 Workflow Prime 이상의 패키지에 있어야 합니다.)</p> <p>이 옵션을 선택하면 개체를 대량 편집하는 동안 고급 표시 논리가 평가되고 적용됩니다. 필드의 가시성과 동작은 구성된 규칙 및 조건을 기반으로 동적으로 제어됩니다.</p> <p>이 옵션을 선택하지 않으면 대량 선택한 객체의 필드에 논리가 적용되지 않습니다.</p></span></td>
     </tr>
     <tr>
      <td role="rowheader">Admin Console에서 생성된 사용자의 액세스 수준</td>
      <td>Adobe Admin Console을 통해 Workfront에서 만든 사용자에게 자동으로 할당할 기본 액세스 수준을 선택할 수 있습니다. 기본값을 설정하지 않으면 이러한 사용자는 기여자 또는 요청자 액세스 수준을 계속 받습니다. 시스템 관리자 및 외부 사용자 액세스 수준은 기본값으로 사용할 수 없으며, 이 설정은 Workfront Planning을 독립 실행형 제품으로 사용하는 조직에서는 사용할 수 없습니다.<p><b>참고</b>: 이 기본값으로 설정된 동안에는 액세스 수준을 삭제할 수 없습니다. 기본 액세스 수준을 삭제하려면 먼저 다른 기본 액세스 수준을 선택합니다.</p></td>
     </tr>
     <tr> 
      <td role="rowheader">스토리지 환경 설정 </td> 
      <td>이 섹션에서는 Adobe 클라우드 환경 설정을 활성화할 수 있습니다. 전체 조직 또는 특정 그룹에 대해 Adobe 클라우드 스토리지를 활성화 또는 비활성화하도록 선택할 수 있습니다. 
      <p>다음 정보를 업데이트합니다.</p>
      <ul><li><b>기본값</b>: 기존 Workfront 저장소 또는 Adobe 클라우드 저장소 선택</li>
      <li><b>사용자가 저장소 공급자를 선택할 수 있도록 허용</b>: 사용자가 Workfront 개체를 만들 때 두 저장소 형식 중에서 선택할 수 있도록 허용합니다.</li>
      <li><b>적용 대상</b>: 기본 설정이 전체 조직에 적용되는지 또는 특정 그룹에 적용되는지 여부를 선택합니다.</li>
      <li><b>Adobe 클라우드 스토리지로 변환할 포트폴리오를 선택하십시오</b>: Workfront 레거시 스토리지에서 Adobe 클라우드 스토리지로 자동으로 변환할 포트폴리오를 선택하십시오. 포트폴리오는 시스템 기본 설정을 저장할 때 변환됩니다.</li></ul>     
    Adobe 클라우드 저장소에 대한 자세한 내용은 <a href="/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-esm.md">조직에 Adobe 클라우드 저장소 사용</a>을 참조하세요.</td></tr>
    <tr> 
      <td role="rowheader">Adobe 클라우드 스토리지로 변환할 포트폴리오 선택 </td> 
      <td>기존 Workfront 스토리지 포트폴리오를 Adobe 클라우드 스토리지로 변환할 수 있습니다. 자세한 내용은 <a href="/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/convert-portfolios-to-acs.md">레거시 포트폴리오를 Adobe 클라우드 스토리지로 변환</a>을 참조하십시오.</td> 
     </tr>
     <tr> 
      <td role="rowheader">AI 활성화 </td> 
      <td>AI 환경 설정 영역에서 설정을 켜면 AI Assistant를 비롯한 AI를 활성화할 수 있습니다. <p><b>참고</b>: 조직에서 AI를 사용하려면 특정 요구 사항을 충족해야 합니다. 요구 사항을 포함하여 AI에 대한 자세한 내용은 <a href="/help/quicksilver/workfront-basics/ai-assistant/ai-assistant-overview.md">AI Assistant 개요</a>를 참조하십시오.</p></td> 
     </tr>
    <tr> 
      <td role="rowheader">AI 양식 채우기 </td> 
      <td>사람들이 AI로 양식 채우기를 사용하여 요청 양식을 자동으로 채울 수 있도록 허용합니다. 자세한 내용은 <a href="/help/quicksilver/manage-work/requests/create-requests/autofill-from-prompt-document.md">AI에서 제공하는 양식 채우기를 사용하여 프롬프트 또는 문서를 사용하여 요청을 채우는 방법</a>을 참조하십시오.</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">요청 양식의 지능형 자동 완성 </td> 
      <td>이전 요청 데이터를 기반으로 요청 양식을 자동 완성하는 기능을 활성화하도록 선택할 수 있습니다. 양식 자동 완성에 대한 자세한 내용은 <a href="/help/quicksilver/manage-work/requests/create-requests/autofill-suggestions-from-previous.md">이전 데이터의 요청 자동 채우기</a>를 참조하십시오.</td> 
     </tr>
     <tr> 
      <td role="rowheader">AI Beta 참여 </td> 
      <td>현재 Beta에 있는 AI 기능을 활성화하도록 선택할 수 있습니다. 이 옵션을 활성화하면 활성화할 AI Beta 기능을 선택할 수 있습니다. 각 AI Beta 기능에 대한 자세한 내용을 보려면 해당 기능 옆에 있는 정보 아이콘을 클릭합니다
    <tr> 
      <td role="rowheader">계획 수립 디자이너</td> 
      <td>Workfront Planning 패키지를 구입한 고객에게만 제공됩니다. 이 설정을 켜면 사용자가 Planning Designer을 사용하여 작업 공간을 만들고 편집할 수 있습니다. 자세한 내용은 <a href="/help/quicksilver/planning/general/planning-ai-designer.md">Adobe Workfront Planning Designer 시작</a>을 참조하십시오.</td> 
     </tr>
     <tr> 
      <td role="rowheader">읽기 전용 MCP 도구</td> 
      <td>Workfront MCP 서버가 프로젝트, 작업 또는 기타 항목을 찾거나 나열하는 등의 Workfront 데이터에 대한 읽기 작업을 수행할 수 있습니다. 이 옵션은 기본적으로 활성화되어 있습니다.<p>Workfront MCP 서버에 대한 자세한 내용은 <a href="/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md">Adobe Workfront MCP 서버 구성</a>을 참조하십시오.</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">MCP 도구 작성</td> 
      <td>Workfront MCP 서버가 Workfront 데이터에 대한 만들기, 업데이트 및 삭제 작업을 수행할 수 있습니다. 이 옵션은 기본적으로 비활성화되어 있습니다.<p>Workfront MCP 서버에 대한 자세한 내용은 <a href="/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md">Adobe Workfront MCP 서버 구성</a>을 참조하십시오.</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">승인된 리디렉션 URL</td> 
      <td>사용자 지정 AI 에이전트 플랫폼을 통해 연결하는 조직의 MCP 에이전트에 대한 로그인을 완료할 수 있는 콜백(리디렉션) URL을 제어합니다.<p>MCP 서버용 리디렉션 URL을 추가하는 방법에 대한 지침은 이 문서의 <a href="#add-or-remove-an-authorized-redirect-url">승인된 리디렉션 URL 추가 또는 제거</a>를 참조하십시오.</p></td> 
     </tr>
     <tr> 
      <td role="rowheader">테스트 환경</td> 
      <td>Workfront 테스트 환경에 액세스할 수 있습니다. 자세한 내용은 <a href="/help/quicksilver/workfront-basics/priorities/get-started-with-priorities.md">Adobe Workfront 미리 보기 샌드박스 환경</a>을 참조하십시오.</p></td> 
    </tbody> 
   </table>

1. **저장**&#x200B;을 클릭합니다.

   여기에 저장한 변경 사항은 Workfront의 모든 사용자와 외부 사용자로서 시스템과 상호 작용하는 모든 사용자의 경험에 영향을 줍니다.

## 승인된 리디렉션 URL 추가 또는 제거

승인된 리디렉션 URL을 사용하면 연결 또는 테넌트 ID가 포함된 URL과 같이 OAuth 콜백 URL이 조직에 고유한 사용자 지정 AI 에이전트 플랫폼을 연결할 수 있습니다.

승인된 리디렉션 URL이 필요한 경우에 대한 자세한 내용은 [Adobe Workfront MCP 서버 구성](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md)에서 [OAuth와 연결](/help/quicksilver/workfront-basics/workfront-mcp-server/configure-workfront-mcp-server.md#connect-with-oauth)을 참조하십시오.

+++ 를 확장하여 MCP에 대해 승인된 리디렉션 URL을 관리하는 단계별 지침을 봅니다.

URL을 추가하려면:

1. 시스템 환경 설정 페이지에 아직 없는 경우 Workfront의 왼쪽 상단에 있는 **기본 메뉴** 아이콘을 클릭하고 **설정**&#x200B;을 클릭한 다음 왼쪽 패널에서 **시스템** > **환경 설정**&#x200B;을 클릭합니다.
1. **MCP 환경 설정** 영역의 **승인된 리디렉션 URL** 옆에 있는 **URL 관리**&#x200B;를 클릭합니다.
1. 통합을 식별하려면 **레이블**&#x200B;을(를) 입력하십시오.
1. 콜백 **URL**&#x200B;을(를) 입력하십시오.
1. **추가를 클릭합니다**.
1. **저장**&#x200B;을 클릭합니다.
1. URL을 제거하려면 **URL 관리**&#x200B;를 열고 항목을 제거한 다음 **저장**&#x200B;을 클릭하세요. 이는 연관된 통합이 중단되거나 손상될 때 필요할 수 있습니다.

>[!IMPORTANT]
>
>콜백 URL은 모든 URL 매개 변수를 포함하여 정확히 일치해야 합니다. Workfront은 사용자 지정 콜백 URL에 대해 와일드카드 또는 접두사 일치를 지원하지 않습니다.

+++

