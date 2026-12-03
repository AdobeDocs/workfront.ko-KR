---
title: 2027년 1분기 재무 관리 개선 사항
description: 2027년 1분기 재무 관리 개선 사항
author: Becky
feature: Product Announcements
recommendations: noDisplay, noCatalog
source-git-commit: 9a7d78f5d4d248a7335e9ae53e72c42b5eb2a9f0
workflow-type: tm+mt
source-wordcount: '366'
ht-degree: 0%
---

# 2027년 1분기 재무 관리 개선 사항

이 페이지에서는 미리보기 환경에 대한 2027년 1분기 릴리스의 Financial Management 개선 사항에 대해 설명합니다. 이러한 개선 사항은 언급된 대로 프로덕션 환경에서 사용할 수 있습니다.

2027년 1분기 릴리스 주기에 이 시점에서 사용할 수 있는 모든 변경 사항 목록은 [2027년 1분기 릴리스 개요](/help/quicksilver/product-announcements/product-releases/27-q1-release-activity/27-q1-release-overview.md)를 참조하십시오.

## 사용자에 대한 일자 유효 작업 역할

>[!NOTE]
>
>미리 보기: 2026년 12월 3일
>프로덕션 빠른 릴리스: 2026년 12월 17일
>모두를 위한 프로덕션: 2027년 1월 21일

이제 사용자에게 서로 다른 기간에 대해 서로 다른 작업 역할을 제공할 수 있습니다. 사용자 프로필을 편집할 때 **날짜별 역할 정의**&#x200B;를 클릭하고 기본 역할 및 기타 역할을 선택한 다음 각 역할에 대한 할당 비율을 입력하고 역할이 활성화된 날짜를 선택합니다. 미래의 시작 날짜를 설정하고 사용자의 이전 역할을 보고 날짜 정의를 제거할 수 있습니다.

Workfront은 재무 정보를 계산할 때 작업 날짜에 활성 상태인 작업 역할을 사용합니다. 예를 들어, 사용자가 주니어 Designer에 있을 때 기록한 시간은 사용자가 Designer으로 승진한 후에도 주니어 Designer 요금으로 원가계산되고 청구됩니다. 유효 일자 작업 역할은 리소스 플래너의 실제 비용 및 수익, 계획된 비용 및 수익, 스태핑 계획 및 시간당 비용에 사용됩니다.

사용자 프로필에 직접 설정된 비용 요금 또는 청구 요금이 작업 역할 요금보다 우선합니다.

자세한 내용은 [사용자 프로필 편집](/help/quicksilver/administration-and-setup/add-users/create-and-manage-users/edit-a-users-profile.md) 및 [수익 및 비용 계층 구조 개요](/help/quicksilver/manage-work/projects/project-finances/overview-revenue-cost-hierarchy.md)를 참조하십시오.

<!--

## Apply markup to billable expenses

>[!NOTE]
>
>Preview: December 3, 2026
>Production fast release: December 17, 2026
>Production for everyone: January 21, 2027

You can now apply markup to billable expenses. When an expense is marked as Billable, the billable amount, based on the calculation strategy you select, is added to the Planned Revenue and Actual Revenue of the project, and the markup is applied when you bill clients.

You can select one of the following calculation strategies:

* Pass-through: The cost is billed to the client with no markup.
* Flat amount: A set amount is billed to the client, regardless of the cost.
* Markup percent: The cost is increased by the specified percent, and the increased amount is billed to the client.
* Markup fixed: The cost is increased by the specified amount, and the increased amount is billed to the client.

Administrators can add expense types, with markup, to a rate card. When the rate card is attached to a project, the expense types and their markup are applied to the project. You can also set the calculation strategy and billing rate on individual project and task expenses, which overrides the markup from the rate card.

For more information, see [Overview of billable expenses, revenue, and markup](/help/quicksilver/manage-work/projects/project-finances/expense-markup-overview.md), [Manage project expenses](/help/quicksilver/manage-work/projects/project-finances/manage-project-expenses.md), and [Manage rate cards](/help/quicksilver/administration-and-setup/manage-enterprise-operations/manage-rate-cards.md).

-->

## 환율 비활성화

>[!NOTE]
>
>미리 보기: 2026년 12월 3일
>프로덕션 빠른 릴리스: 2026년 12월 17일
>모두를 위한 프로덕션: 2027년 1월 21일

시스템 관리자는 이제 환율 목록에서 통화를 비활성화할 수 있습니다.

삭제하는 대신 통화를 비활성화하면 나중에 다시 활성화할 수 있습니다.

비활성화된 통화는 목록 옵션으로 표시되지 않습니다. 예를 들어 비활성화된 통화는 프로젝트의 기본 통화로 설정할 수 없습니다. 비활성화 전에 프로젝트가 해당 통화 및 환율로 설정된 경우 통화는 프로젝트에 유지됩니다.

자세한 내용은 [환율 설정](/help/quicksilver/administration-and-setup/manage-workfront/exchange-rates/set-up-exchange-rates.md)을 참조하세요.
