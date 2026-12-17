---
title: 2027년 1분기 관리자 개선 사항
description: 2027년 1분기 관리자 개선 사항
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 19024c853245ac50d6935ecb999ba611ee5db091
workflow-type: tm+mt
source-wordcount: '1179'
ht-degree: 0%
---

# 2027년 1분기 관리자 개선 사항

이 페이지에서는 미리보기 환경에 대한 2027년 1분기 릴리스의 관리자 개선 사항에 대해 설명합니다. 이러한 개선 사항은 언급된 대로 프로덕션 환경에서 사용할 수 있습니다.

2027년 1분기 릴리스 주기에 이 시점에서 사용할 수 있는 모든 변경 사항 목록은 [2027년 1분기 릴리스 개요](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md)를 참조하십시오.

## 일괄 편집에서 고급 표시 논리를 적용하는 새로운 시스템 환경 설정

>[!NOTE]
>
>미리 보기: 2026년 12월 3일
>프로덕션 빠른 릴리스: 2026년 12월 17일
>모두를 위한 프로덕션: 2027년 1월 21일
>[!BADGE 워크플로우 Prime 이상]{type=Informative}

이제 시스템 기본 설정의 새 설정을 사용하여 오브젝트를 벌크 편집할 때 고급 표시 논리가 작동할지 여부를 구성할 수 있습니다.

**일괄 편집에서 고급 표시 논리 사용**&#x200B;을 선택하면 개체를 일괄 편집하는 동안 고급 표시 논리가 평가되고 적용됩니다. 필드의 가시성과 동작은 구성된 규칙 및 조건을 기반으로 동적으로 제어됩니다.

이 옵션을 선택하지 않으면 대량 선택한 객체의 필드에 논리가 적용되지 않습니다.

이 때 옵션은 고급 디스플레이 논리에만 해당되며 다른 논리 유형에는 해당되지 않습니다.

자세한 내용은 [시스템 환경 설정 구성](/help/quicksilver/administration-and-setup/manage-workfront/security/configure-security-preferences.md) 및 [사용자 정의 양식 및 필드에 논리 규칙 추가](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md)를 참조하십시오.

## 기본 표시 논리를 고급 표시 논리로 변환

>[!NOTE]
>
>미리 보기: 2026년 12월 3일
>프로덕션 빠른 릴리스: 2026년 12월 17일
>모두를 위한 프로덕션: 2027년 1월 21일
>[!BADGE 워크플로우 Prime 이상]{type=Informative}

사용자 정의 양식의 필드에 기본 표시 논리를 적용하고 고급 논리 옵션을 켜면 기존 기본 논리가 자동으로 고급 표시 논리 공식으로 변환됩니다. 논리를 다시 만들 필요는 없습니다.

자세한 내용은 [사용자 정의 양식 및 필드에 논리 규칙 추가](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/display-skip-logic-form-designer.md)를 참조하십시오.

## 레이아웃 템플릿에서 사용자 정의 애플리케이션을 고정 페이지로 추가

>[!NOTE]
>
>미리 보기: 2026년 12월 3일
>프로덕션 빠른 릴리스: 2026년 12월 17일
>모두를 위한 프로덕션: 2027년 1월 21일

시스템 사용자는 현재 Workfront의 사용자 지정 응용 프로그램으로 이동하여 개인 고정 페이지로 설정할 수 있습니다. 이 개선 사항을 통해 관리자는 사용자 정의 애플리케이션을 레이아웃 템플릿의 고정 페이지로 추가할 수 있습니다.

사용자 지정 응용 프로그램은 레이아웃 템플릿에서 고정 페이지 옵션으로 사용하려면 먼저 별도로 만들어야 합니다.

자세한 내용은 [레이아웃 템플릿을 사용하여 고정된 페이지 사용자 지정](/help/quicksilver/administration-and-setup/customize-workfront/use-layout-templates/customize-pinned-pages.md) 및 [Adobe App Builder을 사용하여 Workfront에 대한 사용자 지정 응용 프로그램 만들기](/help/quicksilver/app-builder/app-builder.md)를 참조하십시오.

<!--

## Control MCP tools access by access level

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now control what each user can do through the Workfront MCP server by setting an MCP tools access level on each access level. Choose from No access, Read, Create, or Update/Delete. Users see, and can call, only the MCP tools their access level allows.

You can set the access for a single access level or for multiple access levels at once.

The Read-only MCP tools and Write MCP tools options in System Preferences have been replaced by MCP tools access levels.

For more information, see [Grant access to MCP tools](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-mcp-tools.md).

## Share companies

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now share companies in Adobe Workfront, the same way you share other objects such as projects and tasks. Users with permission to share companies can grant other users, teams, roles, groups, companies, or business profiles View or Manage permissions on a company. You can also set whether only invited people can access a company or everyone in the system can view it, and copy a link to a company to send to someone.

Administrators can control who can share companies by enabling the Share option for companies in an access level.

For more information, see [Share a company](/help/quicksilver/workfront-basics/grant-and-request-access-to-objects/share-a-company.md) and [Grant access to companies](/help/quicksilver/administration-and-setup/add-users/configure-and-grant-access/grant-access-companies.md).

-->

## 사용자 정의 영역 변경

>[!NOTE]
>
>미리 보기: 2026년 12월 3일
>프로덕션 빠른 릴리스: 2026년 12월 17일
>모두를 위한 프로덕션: 2027년 1월 21일

설정 의 사용자 정의 분기 영역이 날짜 및 이벤트로 이름이 변경되었습니다.

귀사에서 구입한 패키지에 따라 시스템 관리자로서 다음과 같은 경험을 할 수 있습니다.

* Workfront 패키지를 사용하는 고객의 경우 설정 의 사용자 지정 분기 영역이 날짜 및 이벤트로 이름이 변경되었습니다. 이러한 고객을 위해 해당 영역의 기능은 변경되지 않았습니다.
* Workfront 및 Planning 패키지를 사용하는 고객의 경우 사용자 정의 분기 영역의 이름을 날짜 및 이벤트로 변경한 것 외에도 다음 세 섹션이 새 영역에 추가되었습니다.
  * 사용자 정의 분기
  * 지역 공휴일
  * 사용자 정의 이벤트

이제 휴일 또는 사용자 지정 이벤트가 포함된 추가 영역에서 사용자 지정 달력을 구성할 수 있습니다. 휴일 및 사용자 지정 이벤트는 Workfront Planning의 타임라인 및 달력 보기에 표시됩니다. Workfront에서는 볼 수 없습니다.

자세한 내용은 [사용자 지정 분기, 날짜 및 이벤트 구성](/help/quicksilver/administration-and-setup/set-up-workfront/configure-system-defaults/enable-custom-quarters-projects.md)을 참조하십시오.

## 공식 상수

>[!NOTE]
>
>미리 보기: 2026년 12월 2일
>프로덕션 빠른 릴리스: TBD
>모두를 위한 프로덕션: TBD

이제 관리자는 계산된 필드에서 참조할 수 있는 전역적으로 정의된 재사용 가능한 표현식과 같은 공식 상수를 생성할 수 있습니다. **설정** > **사용자 지정 Forms** > **수식 상수**&#x200B;에서 식을 한 번 정의한 다음 계산 논리를 복제하지 않고 여러 사용자 지정 양식의 계산된 필드에서 {CONST:constantName} 구문을 사용하여 식을 참조합니다. 수식 상수는 다른 수식 상수를 참조할 수도 있습니다.

<!-- NEEDS HELP LINK: the CSV release note has an empty link "For more information, see []()." Add the article before publishing. -->

## 타임시트 프로필 및 시간 유형 목록에 대한 인터페이스 업데이트

>[!NOTE]
>
>미리 보기: 2026년 11월 19일
>프로덕션 빠른 릴리스: 2026년 11월 19일
>모두를 위한 프로덕션: 2026년 11월 19일
>[!BADGE 일정 해제]{type=Neutral}

설정 섹션에서 타임시트 프로필 및 시간 유형 목록의 모양과 느낌을 업데이트하고 고급 목록으로 전환했습니다.

자세한 내용은 [향상된 목록 사용](/help/quicksilver/workfront-basics/navigate-workfront/use-lists/enhanced-lists.md)을 참조하세요.

## Workfront Planning에서 사용 가능한 환경 프로모션

>[!NOTE]
>
>프로덕션 및 샌드박스 빠른 릴리스: 2026년 11월 12일
>모든 사용자를 위한 프로덕션, 미리보기, 샌드박스: 2026년 12월 17일
>[!BADGE 일정 해제]{type=Neutral}

>[!NOTE]
>
>Workfront Planning에 대한 환경 프로모션은 워크플로 패키지 외에 Workfront Planning 패키지를 구매한 고객만 사용할 수 있습니다. Workfront Planning을 독립형 제품으로 구입한 고객은 사용할 수 없습니다.

이제 Workfront 관리자는 Workfront Planning 작업 공간 및 해당 개체를 한 환경에서 다른 환경으로 승격할 수 있으므로 구성을 더 이상 수동으로 다시 빌드할 필요가 없습니다. 이렇게 하면 시간이 절약되고 수동 설정에서 오는 오류가 줄어듭니다.

내보낸 작업 영역에 속하지 않는 레코드, 자동화 및 필드는 상태를 올릴 수 없습니다.

이 기능을 사용하려면 Prime 또는 Ultimate 워크플로 및 계획 패키지, 표준 라이선스 및 Workfront 관리자 액세스 권한이 필요합니다.

자세한 내용은 [Workfront Planning용 환경 프로모션 사용](/help/quicksilver/planning/general/planning-environment-promotion.md)을 참조하십시오.

## 첨부된 사용자 정의 양식을 제거할 수 있는 권한

>[!NOTE]
>
>미리 보기: 2026년 10월 29일
>프로덕션 빠른 릴리스: 2026년 11월 12일
>모두를 위한 프로덕션: 2027년 1월 21일

이제 사용자 정의 양식을 공유할 때 양식에 대한 관리 액세스 권한이 있는 사용자가 첨부된 오브젝트에서 양식을 제거할 수 있는 권한을 설정할 수 있습니다.

자세한 내용은 [사용자 정의 양식 공유](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/share-access-to-a-custom-form.md)를 참조하십시오.

## 사용자 정의 필드를 중요 필드로 표시

>[!NOTE]
>
>미리 보기: 2026년 10월 29일
>프로덕션 빠른 릴리스: 2026년 12월 17일
>모두를 위한 프로덕션: 2027년 1월 21일

이제 필드 목록 또는 사용자 정의 양식 디자이너에서 사용자 정의 필드를 중요 필드로 표시할 수 있습니다. 특정 목록 및 보고서(예: 프로젝트, 작업 및 문제 목록)에서 작업하고 필터, 보기 및 그룹화를 빌드하면 이러한 필드가 **추천 필드** 섹션에서 사용 가능한 필드 목록 맨 위에 나타납니다.

기능으로 표시된 필드는 양식 디자이너의 필드 라이브러리 맨 위에도 나타납니다.

자세한 내용은 [사용자 정의 양식 만들기](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)를 참조하십시오.

## 포맷을 변경할 때 사용자 정의 필드에서 값 확인됨

>[!NOTE]
>
>미리 보기: 2026년 10월 29일
>프로덕션 빠른 릴리스: 2026년 11월 12일
>모두를 위한 프로덕션: 2027년 1월 21일

이제 기존 텍스트 사용자 지정 필드 형식을 숫자 또는 통화로 변경하면 호환되지 않는 값이 확인됩니다.

필드의 기존 값이 모두 숫자인 경우 필드 형식만 업데이트됩니다. 그러나 기존 값 중 숫자가 아닌 값이 있으면 필드를 저장할 때 호환되지 않는 값이 지워진다는 경고 메시지가 표시됩니다.

자세한 내용은 [사용자 정의 양식 만들기](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)를 참조하십시오.

## 변경 내역이 이제 캔버스 대시보드 개체를 추적합니다.

>[!NOTE]
>
>미리 보기: 2026년 10월 29일
>프로덕션 빠른 릴리스: 2026년 10월 29일
>모두를 위한 프로덕션: 2026년 10월 29일
>[!BADGE 일정 해제]{type=Neutral}

이제 변경 내역은 변경 사항을 캔버스 대시보드에 기록합니다. 대시보드 또는 보고서를 생성, 업데이트 또는 삭제한 사용자, 수행한 시간 및 변경된 사항을 확인할 수 있습니다.

캔버스 대시보드 변경 내용 추적을 시작하려면 설정 > 변경 추적 > 구성에서 **대시보드**, **보고서** 및 **보고서 구성** 개체를 구성해야 합니다.

자세한 내용은 [변경 내용 보기 및 관리](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/view-and-manage-change-history.md)를 참조하십시오.
