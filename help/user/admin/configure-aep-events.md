---
title: Select エクスペリエンスイベントとフィールド
description: Select Experience Platformのイベントとフィールドを使用して、顧客の行動にもとづいてジャーニーをリアルタイムで決定し、トリガーを絞る。
feature: Setup, Integrations
role: Admin
solution: Journey Optimizer B2B Edition, Experience Platform
exl-id: a7696d03-f4c4-4f64-8ef2-b15e59b59770
autotag-review: 2026-03-27T22:58:08.848Z
TQID: 'https://experienceleague.adobe.com/vmRXmmc19LjpJf6EQ0BipW8oXn5GdKT3r-boHLd-XmQ'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
feature_v2:
  - id: c8f3fb27-3167-48ac-a66a-fa4bc3f58dda
    internal-label: Integrations
  - id: d6e625c1-468f-4d73-9f32-fd1edb87f96b
    internal-label: Administration
subfeature_v2:
  - id: f6df9def-cdf7-4728-9ec8-3f65716828c7
    internal-label: Setup
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 1d739148fbf05e510451628fe49892c016211d1b
workflow-type: tm+mt
source-wordcount: '1650'
ht-degree: 13%
---
# Select エクスペリエンスイベントとフィールド

管理者は、Experience Event結合スキーマ内の特定のAdobe Experience Platform（AEP） [Experience Events](https://experienceleague.adobe.com/ja/docs/experience-platform/xdm/classes/experienceevent){target="_blank"}とその関連フィールドを選択できます。 選択後、ユーザーはそれらのエクスペリエンスイベントをリッスンするように決定ルールを設定して、ほぼリアルタイムのイベントデータにもとづいて、動的かつターゲットを絞ったキャンペーンアクションを有効にできます。

![ビデオ](../../assets/do-not-localize/icon-video.svg){width="30"} [概要ビデオを視聴](#overview-video)
>[!PREREQUISITES]
>
>Journey Optimizer B2B EditionでExperience Eventsとフィールドを使用するには、プロファイル対応のExperience Event スキーマが必要です。 詳しくは、Experience Platform チュートリアルの「[&#x200B; リアルタイム顧客プロファイルを有効にする](https://experienceleague.adobe.com/ja/docs/platform-learn/getting-started-for-data-architects-and-data-engineers/enable-profiles){target="_blank"}」を参照してください。

ジャーニーでAEP Experience Eventsを使用するには、次の2つの手順を実行します。

1. 管理者[は、Journey Optimizer B2B Edition設定にAEP Experience Eventsとフィールド &#x200B;](#add-an-event)を追加します。

1. ジャーニーでは、マーケターは設定されたイベントを2つの方法のいずれかで使用します。

   * _Listen for an event_ ノードを追加し、[は、ジャーニー中のリアルタイムのイベントアクティビティに基づいて、トリガージャーニーの進行状況にExperience Event](../journeys/listen-for-event-nodes.md#experience-events-account-people)を選択します。
   * _パスを人物_ ノードで分割し、**[!UICONTROL イベント履歴]** フォルダーからイベント [&#128279;](../journeys/split-merge-paths-nodes.md#experience-event-history-filtering)で フィルターへのパスを設定します。

>[!BEGINSHADEBOX]

## ガイドラインと制限事項 {#guidelines-and-limitations}

自社の目標を達成するイベントを選択する際には、次の点を考慮してください。

* 1つのイベントにつき、最大50件のイベントと100件のフィールドを選択できます。

* ジャーニーは、Web SDKやHTTP APIなどのExperience Platform ストリーミング機能を使用して取り込まれたエクスペリエンスイベントをリッスンできます。

* 過去のエクスペリエンスイベントのデータは、Journey Optimizer B2B Edition データベースにイベントが存在する場合に、個人に対して蓄積されます。 イベントタイプが最初に設定されたときに既に存在するユーザーの場合、バックフィルは設定時に開始されます。 新しい人の場合、蓄積は最初にその人が追加されたときに始まります（以前の履歴は過去にさかのぼって利用できません）。

* 現在、蓄積されたイベント履歴に対する削除メカニズムはありません。 長期的なリテンション方針は変更される可能性があります。

* エクスペリエンスイベントを使用してジャーニーを公開する場合、さらにフィールドを追加できますが、以前に選択したフィールドを削除することはできません。

* 複数のジャーニーでエクスペリエンスイベントを参照するか、同じジャーニーで複数回使用できます。

>[!NOTE]
>
>_[!UICONTROL Standard]_、_[!UICONTROL Relational]_、または&#x200B;_[!UICONTROL Events]_&#x200B;のXDM フィールドを選択する場合、サポートされるのはスカラーのデータタイプのみです。 配列、マップ、オブジェクトは使用できません。 サポートされているデータタイプとその値の制限については、[&#x200B; サポートされているフィールドタイプと制限](./xdm-field-management.md#field-types-limits)を参照してください。

>[!ENDSHADEBOX]

## エクスペリエンスイベントの管理 {#manage-experience-events}

1. 左側のナビゲーションで、**[!UICONTROL 管理]** > **[!UICONTROL 設定]**&#x200B;を選択します。

1. 中間パネルの「**[!UICONTROL XDM設定]**」をクリックし、「**[!UICONTROL イベント]**」タブをクリックして、使用可能なイベントのリストを表示します。

   ![選択したエクスペリエンスイベントにアクセス &#x200B;](./assets/configurations-xdm-classes-events.png){width="800" zoomable="yes"}

   リストは、_[!UICONTROL 最終更新]_&#x200B;列に従って表示され、デフォルトでは最も最近更新されたイベントが上部に表示されます。

   このページから、ジャーニーで使用するイベントを[選択](#add-an-event)および[編集](#edit-an-event)できます。

   選択したイベントの詳細にアクセスするには、イベント名をクリックします。

### イベントリストのフィルタリング {#filter-the-event-list}

_[!UICONTROL 検索]_ フィールドにテキストを入力して、イベント名と一致するイベントの表示をフィルタリングします。

![選択したイベントのリストを名前](./assets/configurations-xdm-classes-events-search.png){width="600" zoomable="yes"}でフィルタリング

### イベントの追加 {#add-an-event}

ジャーニー内の&#x200B;_イベントをリッスンする_ ノードでエクスペリエンスイベントを使用できるようにするには、イベントとサポートされているフィールドを選択します。

1. 右上の「**[!UICONTROL Select experience event]**」をクリックします。

   イベント詳細ページが表示されます。 このページから、イベントタイプとフィールドを選択できます。

   ![新しいイベントのイベントの詳細](./assets/configurations-xdm-classes-events-select-new.png){width="700" zoomable="yes"}

1. イベントタイプを選択します。

   * **[!UICONTROL Select イベントタイプ]**&#x200B;をクリックします。

   * ダイアログで、イベントタイプを選択します。

     「_[!UICONTROL 検索]_」フィールドを使用して、表示されたリストを名前でフィルタリングします。 **[!UICONTROL 選択したフィールドのみを表示]** スライダーを使用して、現在の選択を確認します。

     ![Select イベントタイプダイアログ &#x200B;](./assets/configurations-xdm-classes-select-event-type-dialog.png){width="450" zoomable="yes"}

   * 「**[!UICONTROL 選択]**」をクリックします。

1. イベントタイプの1つ以上のフィールドを選択します。

   * **[!UICONTROL Select フィールド]**&#x200B;をクリックします。

   * ダイアログで、一致するイベントの制約として使用するフィールドを選択します。

     「_[!UICONTROL 検索]_」フィールドを使用して、表示されたリストを名前でフィルタリングします。 **[!UICONTROL 選択したフィールドのみを表示]** スライダーを使用して、現在の選択を確認します。

     ![Select フィールド ダイアログ &#x200B;](./assets/configurations-xdm-classes-select-fields-dialog.png){width="450" zoomable="yes"}

   * 「**[!UICONTROL 選択]**」をクリックします。

1. イベントの詳細ページで、**[!UICONTROL 保存]**&#x200B;をクリックします。

「_[!UICONTROL イベント]_」タブのリストに、保存されたイベントが表示されます。

### イベントの編集 {#edit-an-event}

フィールドを変更するには、イベントの詳細を編集します。

1. イベント名をクリックするか、_詳細メニュー_ （**...**）アイコンをクリックして、**[!UICONTROL 編集]**&#x200B;を選択します。

   ![詳細メニューアイコンをクリック &#x200B;](./assets/configurations-xdm-classes-events-more-menu.png){width="500" zoomable="yes"}

1. 「**[!UICONTROL フィールドを編集]**」をクリックして、_[!UICONTROL Select フィールド]_ ダイアログを開き、さらにフィールドを追加します。

   このイベントを使用するジャーニーが公開された後に以前に選択したフィールドを削除することはできません。

1. **[!UICONTROL Select]**&#x200B;をクリックして、選択内容を保存します。

### イベントの削除 {#remove-an-event}

エクスペリエンスイベントがジャーニー内の&#x200B;_イベントのリッスン_ ノードで使用されないようにするには、イベントを削除します。 _スケジュール済み_、_ライブ_、または&#x200B;_完了_ ステータスのジャーニーが使用している場合、イベントを削除することはできません。

1. イベント名の横にある&#x200B;_詳細メニュー_ （**...**）アイコンをクリックし、**[!UICONTROL 削除]**&#x200B;を選択します。

1. 確認ダイアログで、**[!UICONTROL 削除]**&#x200B;をクリックします。

   ![&#x200B; イベントの削除を確認](./assets/configurations-xdm-events-remove.png){width="500" zoomable="yes"}

## イベントとフィールド {#events-and-fields}

[!DNL Journey Optimizer B2B Edition]の場合、特定の人物レベルのアクティビティは[!DNL Experience Platform]個のエクスペリエンスイベントとしてキャプチャされます。 これらのイベントは、XDM Experience Event スキーマを使用し、ジャーニー固有のフィールドグループを含むシステムデータセットに保存されます。 これらのイベントは、[!UICONTROL Journey Optimizer B2B Edition]で他のエクスペリエンスイベントと同様に使用できます。

各イベントは、ジャーニー&#x200B;_イベントのリッスン_ ノード（イベントに基づく決定）で使用できる、定義されたフィールドセットを公開します。 これらのジャーニーノードで使用するイベントとフィールドを決定するには、使用可能なイベントタイプとそのフィールドを確認します。

### メール送信済み {#email-sent}

このイベントは、マーケティングメールが個人に送信された日時を追跡します。

イベントタイプ：`directMarketing.emailSent`

+++フィールド

| 表示名 | パス |
| ------------ | ---- |
| 識別子 | `_id` |
| イベントタイプ | `eventType` |
| タイムスタンプ | `timestamp` |
| 顧客 ID | `personID` |
| 人物ソース ID | `personKey.sourceID` |
| 人物のソースタイプ | `personKey.sourceType` |
| 人物ソースインスタンス ID | `personKey.sourceInstanceID` |
| 人物ソースキー | `personKey.sourceKey` |
| メールソース ID | `directMarketing.emailSent.mailingKey.sourceID` |
| メールソースタイプ | `directMarketing.emailSent.mailingKey.sourceType` |
| メールソースインスタンス ID | `directMarketing.emailSent.mailingKey.sourceInstanceID` |
| メールソースキー | `directMarketing.emailSent.mailingKey.sourceKey` |
| 郵送先名 | `directMarketing.emailSent.mailingName` |
| ジャーニー ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ノード ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### メール到着 {#email-delivered}

このイベントは、メールがユーザーのメールサービスに正常に配信された時点を追跡します。

イベントタイプ：`directMarketing.emailDelivered`

+++フィールド

| 表示名 | パス |
| ------------ | ---- |
| 識別子 | `_id` |
| イベントタイプ | `eventType` |
| タイムスタンプ | `timestamp` |
| 顧客 ID | `personID` |
| 人物ソース ID | `personKey.sourceID` |
| 人物のソースタイプ | `personKey.sourceType` |
| 人物ソースインスタンス ID | `personKey.sourceInstanceID` |
| 人物ソースキー | `personKey.sourceKey` |
| メーリングソース ID | `directMarketing.mailingKey.sourceID` |
| メーリングソースタイプ | `directMarketing.mailingKey.sourceType` |
| メーリングソースインスタンス ID | `directMarketing.mailingKey.sourceInstanceID` |
| 郵送元キー | `directMarketing.mailingKey.sourceKey` |
| 郵送先名 | `directMarketing.mailingName` |
| ジャーニー ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ノード ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### メール開封済み {#email-opened}

このイベントは、オーディエンスがマーケティングメールを開封したタイミングを追跡します。

イベントタイプ：`directMarketing.emailOpened`

+++フィールド

| 表示名 | パス |
| ------------ | ---- |
| 識別子 | `_id` |
| イベントタイプ | `eventType` |
| タイムスタンプ | `timestamp` |
| 顧客 ID | `personID` |
| 人物ソース ID | `personKey.sourceID` |
| 人物のソースタイプ | `personKey.sourceType` |
| 人物ソースインスタンス ID | `personKey.sourceInstanceID` |
| 人物ソースキー | `personKey.sourceKey` |
| メーリングソース ID | `directMarketing.mailingKey.sourceID` |
| メーリングソースタイプ | `directMarketing.mailingKey.sourceType` |
| メーリングソースインスタンス ID | `directMarketing.mailingKey.sourceInstanceID` |
| 郵送元キー | `directMarketing.mailingKey.sourceKey` |
| 郵送先名 | `directMarketing.mailingName` |
| モバイルデバイスである | `device.isMobileDevice` |
| デバイスモデル | `device.model` |
| ユーザーエージェント | `environment.browserDetails.userAgent` |
| オペレーティングシステム | `environment.operatingSystem` |
| ジャーニー ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ノード ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### 電子メールのクリック数 {#email-clicked}

このイベントは、オーディエンスがマーケティングメール内のリンクをクリックしたときに追跡されます。

イベントタイプ：`directMarketing.emailClicked`

+++フィールド

| 表示名 | パス |
| ------------ | ---- |
| 識別子 | `_id` |
| イベントタイプ | `eventType` |
| タイムスタンプ | `timestamp` |
| 顧客 ID | `personID` |
| 人物ソース ID | `personKey.sourceID` |
| 人物のソースタイプ | `personKey.sourceType` |
| 人物ソースインスタンス ID | `personKey.sourceInstanceID` |
| 人物ソースキー | `personKey.sourceKey` |
| メーリングソース ID | `directMarketing.mailingKey.sourceID` |
| メーリングソースタイプ | `directMarketing.mailingKey.sourceType` |
| メーリングソースインスタンス ID | `directMarketing.mailingKey.sourceInstanceID` |
| 郵送元キー | `directMarketing.mailingKey.sourceKey` |
| 郵送先名 | `directMarketing.mailingName` |
| リンク URL | `directMarketing.linkURL` |
| モバイルデバイスである | `device.isMobileDevice` |
| モデル | `device.model` |
| ユーザーエージェント | `environment.browserDetails.userAgent` |
| オペレーティングシステム | `environment.operatingSystem` |
| ジャーニー ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ノード ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### バウンスメール {#email-bounced}

このイベントは、個人へのメールがバウンスしたときに追跡されます。

イベントタイプ：`directMarketing.emailBounced`

+++フィールド

| 表示名 | パス |
| ------------ | ---- |
| 識別子 | `_id` |
| イベントタイプ | `eventType` |
| タイムスタンプ | `timestamp` |
| 顧客 ID | `personID` |
| 人物ソース ID | `personKey.sourceID` |
| 人物のソースタイプ | `personKey.sourceType` |
| 人物ソースインスタンス ID | `personKey.sourceInstanceID` |
| 人物ソースキー | `personKey.sourceKey` |
| メーリングソース ID | `directMarketing.mailingKey.sourceID` |
| メーリングソースタイプ | `directMarketing.mailingKey.sourceType` |
| メーリングソースインスタンス ID | `directMarketing.mailingKey.sourceInstanceID` |
| 郵送元キー | `directMarketing.mailingKey.sourceKey` |
| 郵送先名 | `directMarketing.mailingName` |
| メール | `directMarketing.email` |
| 電子メールバウンスコード | `directMarketing.emailBouncedCode` |
| 電子メールバウンスの詳細 | `directMarketing.emailBouncedDetails` |
| ジャーニー ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ノード ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### ソフトバウンスメール {#email-bounced-soft}

このイベントは、メールからユーザーへのソフトバウンスを追跡します。

イベントタイプ：`directMarketing.emailBouncedSoft`

+++フィールド

| 表示名 | パス |
| ------------ | ---- |
| 識別子 | `_id` |
| イベントタイプ | `eventType` |
| タイムスタンプ | `timestamp` |
| 顧客 ID | `personID` |
| 人物ソース ID | `personKey.sourceID` |
| 人物のソースタイプ | `personKey.sourceType` |
| 人物ソースインスタンス ID | `personKey.sourceInstanceID` |
| 人物ソースキー | `personKey.sourceKey` |
| メーリングソース ID | `directMarketing.mailingKey.sourceID` |
| メーリングソースタイプ | `directMarketing.mailingKey.sourceType` |
| メーリングソースインスタンス ID | `directMarketing.mailingKey.sourceInstanceID` |
| 郵送元キー | `directMarketing.mailingKey.sourceKey` |
| 郵送先名 | `directMarketing.mailingName` |
| メール | `directMarketing.email` |
| 電子メールバウンスコード | `directMarketing.emailBouncedCode` |
| 電子メールバウンスの詳細 | `directMarketing.emailBouncedDetails` |
| ジャーニー ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ノード ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### メール購読解除 {#email-unsubscribed}

このイベントは、オーディエンスがマーケティングメールの購読を解除したタイミングを追跡します。

イベントタイプ：`directMarketing.emailUnsubscribed`

+++フィールド

| 表示名 | パス |
| ------------ | ---- |
| 識別子 | `_id` |
| イベントタイプ | `eventType` |
| タイムスタンプ | `timestamp` |
| 顧客 ID | `personID` |
| 人物ソース ID | `personKey.sourceID` |
| 人物のソースタイプ | `personKey.sourceType` |
| 人物ソースインスタンス ID | `personKey.sourceInstanceID` |
| 人物ソースキー | `personKey.sourceKey` |
| メーリングソース ID | `directMarketing.mailingKey.sourceID` |
| メーリングソースタイプ | `directMarketing.mailingKey.sourceType` |
| メーリングソースインスタンス ID | `directMarketing.mailingKey.sourceInstanceID` |
| 郵送元キー | `directMarketing.mailingKey.sourceKey` |
| 郵送先名 | `directMarketing.mailingName` |
| ジャーニー ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ノード ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

### Web ページにアクセス {#visit-web-page}

このイベントタイプは、ヒットをページビューとしてマークするための標準的な方法です。

イベントタイプ：`web.webpagedetails.pageViews`

+++フィールド

| 表示名 | パス |
| ------------ | ---- |
| 識別子 | `_id` |
| イベントタイプ | `eventType` |
| タイムスタンプ | `timestamp` |
| 顧客 ID | `personID` |
| 人物ソース ID | `personKey.sourceID` |
| 人物のソースタイプ | `personKey.sourceType` |
| 人物ソースインスタンス ID | `personKey.sourceInstanceID` |
| 人物ソースキー | `personKey.sourceKey` |
| Web ページソース ID | `web.webPageDetails.webPageKey.sourceID` |
| web ページのソースタイプ | `web.webPageDetails.webPageKey.sourceType` |
| Web ページソースインスタンス ID | `web.webPageDetails.webPageKey.sourceInstanceID` |
| Web ページソースキー | `web.webPageDetails.webPageKey.sourceKey` |
| Web ページ名 | `web.webPageDetails.name` |
| web ページ URL | `web.webPageDetails.URL` |
| web ページクエリパラメーター | `web.webPageDetails.queryParameters` |
| Web ページ ID | `web.webPageDetails.webPageID` |
| ユーザーエージェント | `environment.browserDetails.userAgent` |
| リファラー URL | `web.webReferrer.URL` |

+++

### フォームに入力 {#form-filled-out}

このイベントは、オーディエンスがweb ページのフォームに入力したときに追跡されます。

イベントタイプ：`web.formFilledOut`

+++フィールド

| 表示名 | パス |
| ------------ | ---- |
| 識別子 | `_id` |
| イベントタイプ | `eventType` |
| タイムスタンプ | `timestamp` |
| 顧客 ID | `personID` |
| 人物ソース ID | `personKey.sourceID` |
| 人物のソースタイプ | `personKey.sourceType` |
| 人物ソースインスタンス ID | `personKey.sourceInstanceID` |
| 人物ソースキー | `personKey.sourceKey` |
| Web フォームソース ID | `web.fillOutForm.webFormKey.sourceID` |
| Web フォームのソースの種類 | `web.fillOutForm.webFormKey.sourceType` |
| Web フォームソースインスタンス ID | `web.fillOutForm.webFormKey.sourceInstanceID` |
| Web フォームのソースキー | `web.fillOutForm.webFormKey.sourceKey` |
| Web フォーム ID | `web.fillOutForm.webFormID` |
| Web フォーム名 | `web.fillOutForm.webFormName` |
| web ページクエリパラメーター | `web.webPageDetails.queryParameters` |
| Web ページ ID | `web.webPageDetails.webPageID` |
| ユーザーエージェント | `environment.browserDetails.userAgent` |
| リファラー URL | `web.webReferrer.URL` |

+++

### Web リンクをクリックしました {#web-link-clicked}

Web SDKがリンクのクリックを自動的に記録したことを示すイベント信号。

イベントタイプ：`web.webinteraction.linkClicks`

+++フィールド

| 表示名 | パス |
| ------------ | ---- |
| 識別子 | `_id` |
| イベントタイプ | `eventType` |
| タイムスタンプ | `timestamp` |
| 顧客 ID | `personID` |
| 人物ソース ID | `personKey.sourceID` |
| 人物のソースタイプ | `personKey.sourceType` |
| 人物ソースインスタンス ID | `personKey.sourceInstanceID` |
| 人物ソースキー | `personKey.sourceKey` |
| Web インタラクションソース ID | `web.webInteraction.webInteractionKey.sourceID` |
| Web インタラクションのソースタイプ | `web.webInteraction.webInteractionKey.sourceType` |
| Web インタラクションソースインスタンス ID | `web.webInteraction.webInteractionKey.sourceInstanceID` |
| Web インタラクションソースキー | `web.webInteraction.webInteractionKey.sourceKey` |
| Web インタラクションリンク ID | `web.webInteraction.linkID` |
| Web インタラクションリンク URL | `web.webInteraction.linkURL` |
| web ページクエリパラメーター | `web.webPageDetails.queryParameters` |
| Web ページ ID | `web.webPageDetails.webPageID` |
| ユーザーエージェント | `environment.browserDetails.userAgent` |
| リファラー URL | `web.webReferrer.URL` |

+++

### 注目のアクション {#interesting-moment}

このイベントは、興味深い瞬間が人のために記録されたときに追跡されます。

イベントタイプ：`leadOperation.interestingMoment`

+++フィールド

| 表示名 | パス |
| ------------ | ---- |
| 識別子 | `_id` |
| イベントタイプ | `eventType` |
| タイムスタンプ | `timestamp` |
| 顧客 ID | `personID` |
| 人物ソース ID | `personKey.sourceID` |
| 人物のソースタイプ | `personKey.sourceType` |
| 人物ソースインスタンス ID | `personKey.sourceInstanceID` |
| 人物ソースキー | `personKey.sourceKey` |
| モーメント日 | `leadOperation.interestingMoment.date` |
| モーメントの説明 | `leadOperation.interestingMoment.description` |
| モーメントソース | `leadOperation.interestingMoment.source` |
| モーメントタイプ | `leadOperation.interestingMoment.type` |
| ジャーニー ID | `_experience.journeyOrchestration.stepEvents.journeyID` |
| ノード ID | `_experience.journeyOrchestration.stepEvents.nodeID` |

+++

## 概要動画

>[!VIDEO](https://video.tv.adobe.com/v/3448684/?captions=jpn&learn=on)
