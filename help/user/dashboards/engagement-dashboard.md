---
title: エンゲージメント概要ダッシュボード
description: エンゲージメント概要ダッシュボードでは、アカウント、購買グループ、人物のアクティビティとフィルターがエンゲージ済みカウントとエンゲージされていないカウントをどのように決定するかを把握できます。
feature: Dashboards, Engagement
role: User
exl-id: 46363ed8-755a-4368-b53c-0b3629b64934
autotag-review: 2026-03-30T22:44:41.871Z
TQID: 'https://experienceleague.adobe.com/kPDEmNYLphx3OIt8Q7LmK3Ofjsj9Gl8giNQ2aTh9H-0'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: afadf741-c5fe-42cd-8013-23bb6ff2d1bc
    internal-label: Buying Groups
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
subfeature_v2:
  - id: d5e018de-9479-48a8-96a8-176c73166631
    internal-label: Engagement
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
source-git-commit: 0bc88b797fe052d0e103d556c3dbacf1c651f558
workflow-type: tm+mt
source-wordcount: '693'
ht-degree: 5%
---
# エンゲージメント概要ダッシュボード

[!DNL Adobe Journey Optimizer B2B Edition]のエンゲージメント概要ダッシュボードを使用して、アカウント、購買グループ、人物をまたいでエンゲージメントを監視します。 ドーナツチャートはエンゲージメントの状況を要約し、折れ線チャートは時間の経過による変化を示します。

_エンゲージメントダッシュボード_&#x200B;にアクセスするには、左側のナビゲーションで&#x200B;**[!UICONTROL ダッシュボード]**&#x200B;項目を選択します。 次に、ページ上部の「**[!UICONTROL エンゲージメント]**」タブを選択します。

<!-- To generate a shareable PDF of your current view, click **[!UICONTROL Export]** at the top-right corner of the page. To engage with the data, use the action menu in the top-right corner. -->

![&#x200B; エンゲージメントダッシュボード &#x200B;](./assets/engagement-dashboard.png){width="800" zoomable="yes"}

## ダッシュボードの母集団ルール {#dashboard-population}

ダッシュボードでは、選択した日付範囲と属性フィルターに一致するアクティビティを持つ個別のアカウント、購入グループ、人物がカウントされます。 削除されたレコードを除外し、関連するアクティブな関係を必要とします。

一致するレコードは次のように分類されます。

* **[!UICONTROL エンゲージメント]**：選択したレポート期間中に、少なくとも1つの適格なインバウンドエンゲージメントアクティビティを含むレコード。
* **[!UICONTROL エンゲージメントなし]**：一致するアクティビティを持つレコードですが、その期間中に適格なインバウンドエンゲージメントアクティビティはありません。

[!UICONTROL &#x200B; エンゲージしていない]件のカウントには、データベース内のすべての非アクティブ レコードが含まれていません。 選択した日付範囲とフィルターに一致するアクティビティがレコードに含まれている必要があります。

これらの分類は、[&#x200B; エンゲージメントスコア &#x200B;](../buying-groups/engagement-scores.md)とは異なり、加重活動と役割を使用して数値スコアを計算します。 ダッシュボードでは、数値スコアのしきい値ではなく、レポート期間中に適格アクティビティが使用されます。

ページビューをカウントする[Web エンゲージメントダッシュボード &#x200B;](./web-engagement-dashboard.md)とは異なり、このダッシュボードでは、一致するアクティビティを持つ個別のレコードがカウントされます。 2つのダッシュボードはエンゲージメントの異なる側面を測定するため、合計は直接比較できません。

## アカウント別エンゲージメント / 購買グループ / 人物別 {#engagement-accounts-buying-groups-people}

円グラフは、一致するアカウント、購買グループ、または人物を[!UICONTROL &#x200B; エンゲージ &#x200B;]と[!UICONTROL &#x200B; エンゲージしていない] カテゴリーに分割します。 中央の図には、そのグラフに一致するレコードの合計数が表示されます。

![&#x200B; アカウント別および人物別のエンゲージメント &#x200B;](assets/engagement-accounts.png){width="500"}

## アカウント/購買グループ/長期的なエンゲージメント {#engagement-over-time}

折れ線グラフには、一致するアカウント、購買グループ、人物の数が経時的に表示されます。 別々の行には、[!UICONTROL &#x200B; エンゲージ済み]および[!UICONTROL &#x200B; エンゲージなし] レコードが表示されます。 特定の日付のカウントを表示するには、行にカーソルを合わせます。

![&#x200B; アカウント別およびユーザー別の時間のエンゲージメント &#x200B;](assets/engagement-accounts-over-time.png){width="500"}

## データのフィルタリング {#filter-data}

表示されるデータは、日付範囲と属性でフィルタリングできます。

### 日付範囲フィルター {#date-range-filter}

右上の&#x200B;_[!UICONTROL 日付範囲フィルター]_&#x200B;を使用して、日付範囲に従ってデータをフィルタリングします。

![日付範囲で表示データをフィルタリング &#x200B;](./assets/engagement-date-filter.png){width="380"}

**[!UICONTROL カスタム]**&#x200B;範囲の場合は、_カレンダー_ （![&#x200B; カレンダーアイコン &#x200B;](../assets/do-not-localize/icon-calendar.svg)）アイコンをクリックして、開始日と終了日を指定します。 終了日は、デフォルトで現在の日付になります。

![表示されたデータを属性でフィルタリング &#x200B;](./assets/engagement-date-filter-custom.png){width="380"}

### 属性フィルター {#attribute-filter}

左上の&#x200B;_フィルター_ （![&#x200B; フィルターアイコン &#x200B;](../assets/do-not-localize/icon-filter.svg)）アイコンをクリックして、次のいずれかの属性を使用して、表示されたデータをフィルタリングします。

* ソリューションに対する関心
* エンゲージメントタイプ
* 地域
* 業界
* 購買グループメンバーの役割

![表示されたデータを属性でフィルタリング &#x200B;](./assets/engagement-dashboard-filters.png){width="500"}

データのフィルタリングに使用する各属性の値の数をSelectし、**[!UICONTROL 適用]**&#x200B;をクリックします。

## データの活用 {#engage-with-data}

データを使用するには、各グラフの右上にある&#x200B;_詳細_ （**...**）メニューを使用します。

![&#x200B; エンゲージメントダッシュボードデータ – アクションメニュー](assets/engagement-action-menu.png){width="300"}

### ドリルスルー {#drill-through}

円グラフの場合、個々のグループエンゲージメントデータを詳細に分析するには、**[!UICONTROL ドリルスルー]**&#x200B;を選択します。

ダッシュボードに適用されたグローバルフィルター（日付範囲と属性）は引き継がれます。 左上の&#x200B;_フィルター_ （![&#x200B; フィルターアイコン &#x200B;](../assets/do-not-localize/icon-filter.svg)）アイコンをクリックして、[&#x200B; ドリルスルー表示の属性フィルター](#filter-data)を変更します。 右上の日付範囲セレクターを使用して、ドリルスルー表示の日付範囲[&#128279;](#date-range-filter)を変更します。

![&#x200B; ドリルスルーしてグラフデータにアクセス &#x200B;](./assets/engagement-buying-groups-drill-through.png){width="700" zoomable="yes"}

| アカウント別のエンゲージメント | 購買グループ別のエンゲージメント | 顧客別のエンゲージメント |
| ---------------------- | --------------------------- | -------------------- |
| <li>アカウント名 <li>ステータス <li>エンゲージメント済みの人数（数値）<li>エンゲージメント活動（数値） <li>最終エンゲージメント（日付） | <li>購買グループ <li>アカウント <li>ソリューションに対する関心 <li>ステータス <li>エンゲージメント活動（数値） | <li>名前 <li>ステータス <li>Email （address） <li>エンゲージメント活動（数値） <li>最終エンゲージメント（日付） |

右上の&#x200B;_詳細_ メニューアイコン （**...**）をクリックし、**[!UICONTROL 詳細を表示]** ～ [拡張データとインサイトを表示](#view-more)を選択できます。

### さらに表示 {#view-more}

拡張データとインサイトについては、**[!UICONTROL 詳細を表示]**&#x200B;を選択してください。

![&#x200B; アカウント別および人物別のエンゲージメント &#x200B;](./assets/engagement-buying-groups-time-view-more.png){width="700" zoomable="yes"}

グラフに応じて、次の拡張データがあります。

| アカウント別/購買グループ別/人物別のエンゲージメント | アカウント/購買グループ/時間の経過とともにエンゲージした人物 |
| ----------------------------------------------- | -------------------------------------------------- |
| <li>エンゲージ済み <li>未エンゲージ | <li>日付 <li>アカウント/購買グループ/人物（数値） <li>エンゲージメント/非エンゲージメント |

拡張データをコピーするには、右上の「**[!UICONTROL CSVをダウンロード]**」をクリックします。
