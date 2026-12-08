---
title: XDM フィールド管理
description: XDM フィールド管理を使用して、Journey Optimizer B2B Edition で使用できるデータを制御します。
feature: Data Management, Integrations
role: User
exl-id: 4f0f2c79-3831-47ab-b5ed-d5534be000d5
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: f2da1b69-6919-4386-a5d2-9c7b5c9033db
    internal-label: Data management
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b23e006f-0a29-4f1d-8fd0-77aa56f3d12b
    internal-label: Data modeling
  - id: e0eb8757-182f-49f3-94a4-1587d16f5094
    internal-label: Personalization
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
autotag-review: 2026-03-27T22:30:01.860Z
TQID: https://experienceleague.adobe.com/csxH8-xWFB4SJT7s5Omra8tNnz4VsiJuNr3Ujzt-YC4
source-git-commit: d2a9548d3dd6c9b5e7b372399585d9586afe2091
workflow-type: tm+mt
source-wordcount: '1327'
ht-degree: 61%
---
# XDM フィールド管理

エクスペリエンスデータモデル（XDM）フィールドは、[!DNL Journey Optimizer B2B Edition] アプリケーションにデータを提供するスキーマ要素です。 XDM フィールドを、ジャーニーノードや購入グループでのフィルターおよび制約として、またメールのパーソナライゼーションや条件付きコンテンツなどのコンテンツ機能に使用します。

スキーマは、標準のXDM プロファイルに基づいてフィールドを定義します。 標準XDM設定には、個人プロファイル、ビジネスアカウント、エクスペリエンスイベントが含まれます。 リレーショナルスキーマは、従来のリレーショナルデータベースと同様に、構造化データをモデル化できるフィールドも定義します。

Adobe Experience Platform（AEP）スキーマには、通常、複雑な階層に多数のフィールドが含まれています。 XDM スキーマツリーをたどるには時間がかかります。 XDM フィールド管理は、ジャーニー、購入グループ、パーソナライゼーションに関連するフィールドのみを表示することで、フィールド選択を効率化します。  管理者は、Journey Optimizer B2B Edition で使用できるようにこれらのフィールドを有効にし、読み取り専用にするか編集可能にするかを設定します。

XDMを理解し、データエンジニアまたはB2B カスタマーデータプラットフォーム（CDP）データモデリング関係者と協力する管理者は、次の手順を使用して[!DNL Journey Optimizer B2B Edition]のXDM フィールドを設定します。

## XDM設定へのアクセス

1. 左側のナビゲーションで **[!UICONTROL 管理]**/**[!UICONTROL 設定]** を選択します。

1. 中間パネルで「**[!UICONTROL XDM設定]**」をクリックします。

   * 「**[!UICONTROL 標準]**」タブと「**[!UICONTROL リレーショナル]**」タブを使用して新しいフィールドを追加し、Journey Optimizer B2B editionで使用できるようにします。

   * 「**[!UICONTROL イベント]**」タブを使用して、ジャーニーイベントノードに使用する [&#x200B; 特定のAEP エクスペリエンスイベントとその関連フィールドを選択 &#x200B;](./configure-aep-events.md) します。

## サポートされるフィールドタイプと制限 {#field-types-limits}

[!DNL Journey Optimizer B2B Edition]は、選択した各XDM フィールドを互換性のあるフィールドタイプにマッピングします。 ターゲットタイプは、XDM スキーマよりも厳しい制限を持つことができます。 例えば、XDM文字列フィールドにはデフォルトの長さの制限はありませんが、[!DNL Journey Optimizer B2B Edition]は文字列値を255または2,000文字に制限しています。

次の表に、サポートされているXDM タイプとその値に適用される制限を示します。

| XDM タイプ | Journey Optimizer B2B Edition type | 制限 |
| --- | --- | --- |
| 文字列 | 文字列 | [既定のXDM フィールド &#x200B;](./field-mapping.md)の場合は255文字。 その他の管理フィールドには2,000文字。 |
| 数字（ダブル） | 浮動 | 小数点以下の値は四捨五入できます。 |
| 整数、long、short、byte | 整数 | -2,147,483,648～2,147,483,647 |
| ブール | ブール | `true` または `false` |
| 日付 | 日付 | 1000 ～ 9999年 |
| 日時 | 日時 | 1000 ～ 9999年 |

オブジェクト、マップ、配列の型はサポートされていません。 列挙フィールドでは、基になる型の制限が使用されます。 例えば、文字列の列挙フィールドでは、文字列制限が使用されます。

ユーザーのカスタム文字列属性の場合、2,000文字を超える値はトリミングされます。 アカウントと商談の同期で、エラー610で上限を超える値を拒否する。

## フィールドの選択

>[!IMPORTANT]
>
>フィールドの選択は、新しいフィールドを選択するか、不要になったフィールドの選択を解除することで、いつでも更新できます。 このスキーマを使用してジャーニーを公開すると、スキーマ構造がロックされます。 スキーマの削除や名前の変更、新しいフィールドの追加、フィールドタイプの変更はサポートされていないため、ジャーニーのエラーが発生する可能性があります。

フィールド選択を行う際は、次のガイドラインに従います。

* Selectは、[&#x200B; サポートされているフィールドタイプ &#x200B;](#field-types-limits)を持つフィールドのみを使用し、それらの値が各タイプの制限内に収まるようにします。
* 新しいフィールドを追加できるのは、ジャーニーでスキーマを使用した後だけです。
* フィールドタイプを削除、名前変更、変更すると、ジャーニー機能の問題が発生する場合があります。 スキーマを操作する場合は注意してください。
* スキーマの名前を変更または削除したり、リレーショナルスキーマのキーを変更したりしないでください。

### 標準スキーマ

「_[!UICONTROL 標準]_」タブでは、標準クラスの _管理フィールド_ および _更新可能フィールド_ を編集できます。

* 管理されたフィールドは、ジャーニー、購入グループおよびパーソナライゼーションに表示されます。
* 更新可能なフィールドは、_アカウントプロファイルを更新_ および _ユーザープロファイルを更新_ ジャーニーノードの制約として機能します。

![XDM設定を示す「標準クラス」タブ &#x200B;](./assets/xdm-standard.png){width="600" zoomable="yes"}

このリストには、次の 2 つのクラスが含まれています。

* **[!UICONTROL XDM 個人プロファイル]**
* **[!UICONTROL XDM ビジネスアカウント]**

表示されるクラス情報には、次のものが含まれます。

* 管理フィールドの数
* 更新可能なフィールドの数
* 最終更新時間

結合スキーマからフィールドを選択するには、クラス名をクリックして、管理フィールド選択ダイアログを開きます。 または、_詳細メニュー_ （**...**）をクリックします アイコンをクリックし、管理済みフィールドと更新可能フィールドのどちらかを選択します。

![&#x200B; 「詳細」メニューアイコンをクリックして、管理フィールドと更新可能フィールドを選択します &#x200B;](./assets/xdm-classes-standard-more-menu.png){width="550" zoomable="yes"}

>[!NOTE]
>
>フィールドを _更新可能_ にする前に、まず _管理_ する必要があります。 選択する _更新可能なフィールド_ は、ユーザー指定のスキーマに存在する必要があります。 システム定義フィールドを除き、スキーマに必須フィールドを含めることはできません。

#### 管理フィールド

**[!UICONTROL 管理フィールド]** を選択すると、_フィールドの選択_ ダイアログに設定可能なすべてのフィールドが表示されます。

1. XDM スキーマごとに最大100個のフィールドをSelectします。

   「_[!UICONTROL 検索]_」フィールドを使用して、表示されたリストを名前でフィルタリングします。 **[!UICONTROL 選択したフィールドのみを表示]** スライダーを使用して、現在の選択を確認します。

   ![設定可能なフィールドオプションを表示する標準XDM スキーマの管理フィールド選択ダイアログ &#x200B;](assets/xdm-standard-managed-fields.png){width="450" zoomable="yes"}

1. 「**[!UICONTROL 保存]**」をクリックして、選択を確定します。

#### 更新可能なフィールド

**[!UICONTROL アカウントプロファイルの更新]**&#x200B;または&#x200B;**[!UICONTROL 人物プロファイルの更新]** ジャーニーアクションを使用して変更するフィールドを選択するには、更新可能なフィールドを設定します。

更新可能なフィールドを設定する前に、カスタムデータセットに存在する必要があります。 カスタムデータセットワークフローの説明については、[&#x200B; データセットの作成とデータの取り込み &#x200B;](https://experienceleague.adobe.com/ja/docs/journey-optimizer-learn/tutorials/data-management/create-datasets-and-ingest-data#){target="_blank"} および **[!UICONTROL スキーマからデータセットを作成]** オプションの使用を参照してください。 このデータセットは、更新可能なフィールドを分離するために使用されます。 更新可能なすべてのフィールドは、このデータセットに含める必要があります。

>[!IMPORTANT]
>
>更新可能なフィールドのガードレール：
>
>* スキーマ – スキーマでは、B2B ユーザーのプライマリ ID （`b2b.personKey.sourceKey`）を使用する必要があります。 XDM Individual Profile クラスでは、スキーマ内の必須フィールドは、`identityMap`や`personID`などのシステム定義である必要があります。
>* データセット – 既に別の目的で使用されているデータセットを使用しないでください。 ベストプラクティスとして、更新可能なフィールドを保存するための専用のデータセットを作成します。 XDM スキーマごとに個別のデータセットを使用します。

個人プロファイル用のデータセットとビジネスアカウント用のデータセットを作成します。 設定プロセス中に新しいデータセットをそれぞれ選択します。

1. **[!UICONTROL データセット]** については、作成した新しいデータソースを選択します。

1. 選択したデータセットからフィールドを選択します。

   ![XDM スキーマ設定のデータセットから更新可能なフィールドを選択するためのダイアログ &#x200B;](./assets/xdm-select-updateable.png){width="450" zoomable="yes"}

1. 「**[!UICONTROL 保存]**」をクリックして変更を適用します。

### リレーショナルスキーマ

リレーショナルスキーマを使用すると、カスタムデータクラスを作成できます。 複数のデータセットにアクセスできるので、データのニーズに合わせてカスタマイズされたクラスを作成できます。 購入、ライセンス、イベント登録などのビジネスエンティティに対して、[&#x200B; リレーショナルスキーマ &#x200B;](https://experienceleague.adobe.com/ja/docs/experience-platform/xdm/schema/relational#)をジャーニーの決定やメールのパーソナライズに使用します。 1つのスキーマにつき、最大20個のスキーマと最大50個のフィールドを選択できます。

設定されたリレーショナルスキーマとフィールドの使用をサポートする機能は複数あります。

* [コンテンツのパーソナライゼーション](../content/personalization.md#custom-datasets)
* [ジャーニー決定（分割パス）](../journeys/split-merge-paths-nodes.md#custom-data-filtering)
* [購買グループの役割](../buying-groups/buying-groups-role-templates.md#add-the-template-roles) （B2B関係者のみ）

>[!NOTE]
>
>この機能は現在、アカウント関連および人物関連のカスタムオブジェクトのユースケースをサポートしており、今後、より標準的なオブジェクトのユースケースをサポートする予定です。

スキーマエディターを使用してリレーショナルスキーマを作成できます（左側のナビゲーションで **[!UICONTROL データ管理]**/**[!UICONTROL スキーマ]** に移動します）。

>[!BEGINSHADEBOX]

**スキーマ要件**

[で使用するスキーマを [!DNL Journey Optimizer B2B Edition]](https://experienceleague.adobe.com/ja/docs/platform-learn/tutorials/schemas/create-schemas-for-b2b-data)で作成する場合、次の設定値が必要です。

* 動作：レコード
* セグメント化：有効
* 関係タイプ：多対 1
* リファレンススキーマ：B2B アカウントまたはB2B人物
* 必須フィールド：プライマリキー、外部キー、バージョン記述子
* 関連データセット：スキーマに定義され、マッピングされている

>[!ENDSHADEBOX]

[!DNL Journey Optimizer B2B Edition] で使用するリレーショナルスキーマフィールドを選択する手順は次のとおりです。

1. 「**[!UICONTROL リレーショナル]**」タブを選択して、スキーマを表示します。

   ![Adobe Journey Optimizer B2B editionのビジネスエンティティフィールドを示す、スキーマエディターの「リレーショナルスキーマ」タブ &#x200B;](assets/xdm-relational.png){width="600" zoomable="yes"}

1. 「**[!UICONTROL リレーショナル XDM スキーマを選択]**」をクリックします。

   >[!NOTE]
   >
   >このベータ版機能リリースでは、_アカウントおよび人物の多対 1 カスタムオブジェクト_ のみがサポートされています。

1. リレーショナルスキーマを選択して、「**[!UICONTROL 次へ]**」をクリックします。

   ![&#x200B; ダイアログでのリレーショナルスキーマの選択 &#x200B;](./assets/xdm-classes-relational-select-schema-dialog.png){width="500" zoomable="yes"}

1. 名前空間を入力するか、デフォルトの名前空間を使用します。 「**[!UICONTROL 次へ]**」をクリックします。

   名前空間は1回のみ設定でき、このアクションを元に戻すことはできません。

   ![&#x200B; 名前空間を作成ダイアログのデフォルトの名前空間 &#x200B;](./assets/xdm-classes-relational-create-namespace.png){width="400" zoomable="yes"}

1. リレーショナルスキーマフィールドを確認します。

   _情報_ ![&#x200B; 情報アイコン &#x200B;](../assets/do-not-localize/icon-info-light.svg) アイコンをクリックして、フィールドメタデータを表示します。

1. ジャーニーおよびパーソナライゼーション用に有効にするフィールドを選択します。

   プラットフォームは、次の必須フィールドを自動的に選択します。

   * 外部キー
   * プライマリキー
   * バージョン記述子

   「_[!UICONTROL 検索]_」フィールドを使用して、表示されたリストを名前でフィルタリングします。 **[!UICONTROL 選択したフィールドのみを表示]** スライダーを使用して、現在の選択を確認します。

   ![&#x200B; ダイアログでリレーショナルスキーマのフィールドを選択 &#x200B;](./assets/xdm-classes-relational-select-schema-fields.png){width="500" zoomable="yes"}

1. 「**[!UICONTROL 保存]**」をクリックします。
