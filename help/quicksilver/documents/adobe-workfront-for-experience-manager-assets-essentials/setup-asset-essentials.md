---
product-area: documents;workfront-integrations
navigation-topic: adobe-workfront-for-experince-manager-asset-essentials
title: Experience Manager Assets Essentials 통합 구성
description: Experience Manager Assets Essentials의 콘텐츠와 작업을 연결합니다.
author: Courtney
feature: Digital Content and Documents, Workfront Integrations and Apps
exl-id: abaa76e2-bbf1-47d0-8bdc-4e950df4f7ea
TQID: 'https://experienceleague.adobe.com/4ZNz4MKc5hvipk8bFpnPZIuWMrDLHjH-UdNiaJuY5WA'
product_v2:
  - id: c4a86a5d-6562-4fc6-aa00-bfa25833aed9
    internal-label: Workfront
feature_v2:
  - id: d968a1bc-9a90-4926-a531-bcf272c32aad
    internal-label: Administration
  - id: f48b5020-b9cd-4d99-bc6e-42c35e90c1f8
    internal-label: Integrations
  - id: a1f87682-0525-5459-aa06-3560bb4c3b2a
    internal-label: Workfront Integrations and Apps
  - id: e14a7f57-c82c-4874-a495-5d036cbbdc3d
    internal-label: Resource management
subfeature_v2:
  - id: b70a979b-965d-47a9-a360-e7ec2a19b8c1
    internal-label: Digital content and documents
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0019ae4d6ee6cb5679c78285bd905e5007d6fa45
workflow-type: tm+mt
source-wordcount: '689'
ht-degree: 3%
---
# Experience Manager Assets Essentials 통합 구성하기

Experience Manager Assets Essentials의 콘텐츠와 작업 연결&#x200B;:

* Adobe Workfront에서 Experience Manager Assets Essentials로 에셋 및 메타데이터 &#x200B; 푸시
* Experience Manager Assets Essentials의 에셋을 Workfront의 프로젝트 및 작업에 &#x200B; 연결
* Experience Manager Assets Essentials로 푸시된 에셋의 워크플로우 버전 관리 촉진

>[!NOTE]
>
>여러 Experience Manager Assets 저장소를 조직 ID를 통해 하나의 Workfront 환경에 연결하거나 여러 Workfront 환경을 하나의 Experience Manager Assets 저장소에 연결할 수도 있습니다. 설정하려는 각 통합에 대해 이 문서의 구성 지침을 따르십시오.<br>
>이 기능은 새 문서 영역에서 사용할 수 없습니다.

## 액세스 요구 사항

+++ 이 문서의 기능에 대한 액세스 요구 사항을 보려면 확장하십시오.

<table>
  <tr>
   <td><strong>Adobe Workfront 패키지</strong>
   </td>
   <td>Any
   </td>
  </tr>
  <tr>
   <td><strong>Adobe Workfront 라이선스</strong>
   </td>
   <td>
   <p>표준</p>
   <p>플랜</p>
   </td>
  </tr>
  <tr>
   <td><strong>추가 제품</strong>
   </td>
   <td>Experience Manager Assets as a Cloud Service 또는 Assets Essentials가 있어야 하며 제품에 사용자로 추가되어야 합니다.
   </td>
  </tr>
  <tr>
   <td><strong>Experience Manager 권한</strong>
   </td>
   <td>Experience Manager 통합에서 대상 폴더에 대한 쓰기 액세스 권한이 있어야 합니다.
   </td>
  </tr>
  <tr>
   <td><strong>액세스 수준 구성</strong>
   </td>
   <td>Experience Manager 통합을 구성하려면 Workfront 관리자여야 합니다. 구성 후 Standard 또는 Plan 라이선스가 있는 사용자는 개별 프로젝트에 연결된 폴더를 설정할 수 있습니다.
   </td>
  </tr>
</table>

이 표의 정보에 대한 자세한 내용은 [Workfront 설명서의 액세스 요구 사항](/help/quicksilver/administration-and-setup/add-users/access-levels-and-object-permissions/access-level-requirements-in-documentation.md)을 참조하십시오.



+++

## 통합 설정

{{step-1-to-setup}}

1. 왼쪽 패널에서 **문서** ![문서 아이콘](assets/document-icon.png)을 선택한 다음 **Experience Manager Assets**&#x200B;을 선택합니다.
1. **Experience Manager 통합 추가**&#x200B;를 클릭합니다.

**Experience Manager Assets** 상자가 열립니다.

1. 다음을 지정합니다.

   <table>
   <tr>
      <td><strong>이름</strong>
      </td>
      <td>문서 영역의 새로 추가 단추에 표시할 이름을 입력합니다.
      </td>
   </tr>
   <tr>
      <td><strong>탐색 URL</strong>
      </td>
      <td>탐색 URL이 자동으로 채워집니다. 이 URL은 빠른 액세스를 위해 메인 메뉴에서 조직의 Assets Essentials 인스턴스에 연결하는 데 사용됩니다.
      </td>
   </tr>
   <tr>
      <td>
      <strong>Experience Manager Assets 저장소</strong>
      </td>
      <td>
      시스템이 조직 ID와 연결된 Experience Manager 저장소를 자동으로 채웁니다.
      </td>
   </tr>
   </table>

1. **저장**&#x200B;을 클릭하거나 이 문서의 [메타데이터 설정(선택 사항)](#set-up-metadata-optional) 섹션으로 이동하십시오.


## 메타데이터 설정(선택 사항)

Workfront 개체 데이터를 Experience Manager Assets의 에셋 미디어 필드에 매핑합니다. 메타데이터는 에셋이 Workfront에서 처음으로 전달될 때 매핑됩니다.


### 전제 조건

시작하기 전에 다음을 수행해야 합니다

* [Experience Manager Assets과 Experience Manager Assets 간의 에셋 메타데이터 매핑 구성](https://experienceleague.adobe.com/ko/docs/experience-manager-cloud-service/content/assets/integrations/configure-asset-metadata-mapping)에 설명된 대로 Adobe Workfront Essentials에서 메타데이터 스키마를 구성합니다.
* (선택 사항) Workfront에서 사용자 정의 양식 필드를 구성합니다. Workfront에는 사용할 수 있는 많은 내장 사용자 정의 필드가 있습니다. 하지만 자신만의 사용자 지정 필드를 만들 수도 있습니다. 자세한 내용은 [사용자 정의 양식 만들기](/help/quicksilver/administration-and-setup/customize-workfront/create-manage-custom-forms/form-designer/design-a-form/design-a-form.md)를 참조하십시오.

## 지원되는 Workfront 및 Experience Manager Assets 필드

### AEM 키워드

Workfront 지원 필드를 Experience Manager Assets Essentials의 키워드에 매핑할 수 있습니다.

필드를 키워드에 연결하려면 메타데이터 매핑 영역의 Experience Manager Assets 필드 드롭다운에서 `xcm:keywords`을(를) 선택합니다.

여러 한 줄 텍스트 필드를 키워드에 매핑하려면 메타데이터 매핑의 Workfront 쪽에 쉼표로 구분된 키워드 값 목록을 입력하고 Experience Manager Assets 쪽에 `xcm:keywords`을(를) 입력하십시오. 각 필드 값은 별도의 키워드에 매핑됩니다. 계산된 필드를 사용하여 여러 Workfront 필드를 쉼표로 구분된 단일 텍스트 필드로 결합할 수 있습니다.

<!--
Look for essentials article
For more information on keywords in Experience Manager Assets, including how to create and manage keywords, see [Administering Tags]( https://experienceleague.adobe.com/docs/experience-manager-64/administering/contentmanagement/tags.html?lang=ko).
-->


### 자산

메타데이터는 에셋이 Workfront에서 처음으로 전달될 때 매핑됩니다. 기본 제공 필드 또는 사용자 지정 필드가 있는 문서는 에셋을 Experience Manager Assets Essentials로 처음 전송할 때 지정된 필드에 자동으로 매핑됩니다.

1. **Workfront 필드** 열에서 기본 제공 또는 사용자 지정 Workfront 필드를 선택합니다.

   >[!NOTE]
   >
   >단일 Workfront 필드를 여러 Experience Manager Assets 필드에 매핑할 수 있습니다. 여러 Workfront 필드를 단일 Experience Manager Assets 필드에 매핑할 수 없습니다.

1. **Experience Manager** 필드에서 Experience Manager Assets 필드를 선택합니다.

   Workfront 필드를 Experience Manager Assets 태그에 매핑하려면 `xcm:keywords`을(를) 선택합니다.

1. 필요에 따라 1단계와 2단계를 반복합니다.
   ![메타데이터 사용](assets/metadata-assets-essentials.png)
1. **저장**&#x200B;을 클릭하거나 이 문서의 [연결된 폴더 설정(선택 사항)](#set-up-linked-folders-optional) 섹션으로 이동하십시오.


## 연결된 폴더 설정(선택 사항)

{{setup-linked-folder}}
