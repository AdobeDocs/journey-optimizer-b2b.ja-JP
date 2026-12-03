---
title: web エンゲージメントダッシュボード
description: ページビュー分析、地域的なインサイト、業界セグメンテーションなど、web訪問者の行動を分析し、コンテンツ戦略に活用できます。
feature: Dashboards, Landing Pages
level: Beginner
role: User
exl-id: 9d067d68-fd35-4b1e-9f23-7fbb6c33ad75
autotag-review: 2026-03-30T22:41:52.137Z
TQID: 'https://experienceleague.adobe.com/Uq-9dwXH-k9Y0jmVDXoSfI29i-8gw384J8dXTG07EZk'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: f979fe0e-02fe-4599-b492-7b3df1d4e7dc
    internal-label: Intelligent Insights
  - id: 7da10825-0f0b-5df3-8450-465ae8d76951
    internal-label: Dashboards
  - id: e666e996-b2cf-4c45-8fc2-1c625212abab
    internal-label: Content management
subfeature_v2:
  - id: a96755d6-1f54-4f3f-a971-d31f83705ab7
    internal-label: Landing pages
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
source-git-commit: 33d5362f38ad8230c124c787ec99f70ce63447c4
workflow-type: tm+mt
source-wordcount: '605'
ht-degree: 9%
---
# web エンゲージメントダッシュボード

[!DNL Adobe Journey Optimizer B2B Edition]のWeb エンゲージメント ダッシュボードを使用して、訪問者がweb ページとどのようにインタラクションしているかを把握します。 ページビュー、既知および未知の訪問者からのビューの共有、アカウント地域と業界別のアクティビティを確認できます。

_Web エンゲージメントダッシュボード_&#x200B;にアクセスするには、左側のナビゲーションで&#x200B;**[!UICONTROL ダッシュボード]**&#x200B;項目を選択します。 次に、ページ上部の「**[!UICONTROL Web エンゲージメント]**」タブを選択します。

![Web エンゲージメントダッシュボード &#x200B;](./assets/web-engagement-dashboard.png){width="700" zoomable="yes"}

## ダッシュボード母集団 {#dashboard-population}

ダッシュボードでは、同じ訪問者によるリピート表示を含め、ページビュー数をカウントします。 ページビューの合計は、ユニーク訪問者の数ではなく、アクティビティ数です。 既知の訪問者と未知の訪問者の割合は、各グループのページビューの割合を表しています。

アカウントの地域と業界のグラフには、アクティブなアカウントの関連付けが必要です。 [&#x200B; トップページビュー](#top-page-views)に表示されているすべてのビューが含まれていない場合があります。

異なるアカウント、購買グループ、および一致するアクティビティを持つユーザーをカウントする[&#x200B; エンゲージメント概要ダッシュボード &#x200B;](./engagement-dashboard.md)とは異なり、このダッシュボードはweb アクティビティの量を測定します。 2つのダッシュボードはエンゲージメントの異なる側面を測定するため、合計は直接比較できません。

## データのフィルタリング {#filter-data}

左上の&#x200B;_フィルター_ （![&#x200B; フィルターアイコン &#x200B;](../assets/do-not-localize/icon-filter.svg)）アイコンをクリックして、表示されたデータを次のいずれかの属性を使用してフィルタリングします。

* **[!UICONTROL アカウント領域]** - アカウントに関連付けられている1つ以上の選択された地域でデータをフィルタリングします。
* **[!UICONTROL アカウント業界]** - アカウントに関連付けられている1つ以上の選択された業界分類でデータをフィルタリングします。
* **[!UICONTROL 日付範囲]** – 選択した日付範囲でデータをフィルタリングします。 デフォルトの範囲は現在の日付です。

![表示されたデータを属性でフィルタリング &#x200B;](./assets/web-engagement-dashboard-filters-dialog.png){width="500"}

データのフィルタリングに使用する各属性の値の数をSelectし、**[!UICONTROL 適用]**&#x200B;をクリックします。

## [!UICONTROL 上位ページビュー] {#top-page-views}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_top_page_views"
>title="上位ページビュー数"
>abstract="Web サイト上で最も頻繁に表示されたページです。最もトラフィックが多いコンテンツを特定するのに役立ちます。"

次の表は、最も閲覧されたweb ページの上位10件を示しており、訪問者に最も人気のあるコンテンツを特定するのに役立ちます。 データには次のものが含まれます。

| 列 | 説明 |
| ------ | ----------- |
| ページ名 | Web ページの名前またはタイトル。 |
| 合計ビュー数 | 同じ訪問者による再表示を含め、ページが表示された合計回数。 |
| 既知の訪問者（%） | 既知の（特定された）訪問者に起因するページビューの割合。 |
| 未知の訪問者（%） | 未知（匿名）の訪問者に起因するページビューの割合。 |

![&#x200B; トップページビューテーブル &#x200B;](./assets/web-engagement-dashboard-top-page-views.png){width="650" zoomable="yes"}

## [!UICONTROL アカウント地域別ページビュー] {#page-views-by-region}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_region"
>title="アカウント地域別ページビュー数"
>abstract="アクティブに関連付けられたアカウントの地理的地域別のページビュー数。"

このビジュアライゼーションは、アクティブなアカウント関連付けを持つビューのアカウント領域別のページビュー数を表示します。 地域ごとのweb アクティビティの比較に使用できます。 グラフの棒にカーソルを合わせると、次の詳細が表示されます。

* アカウント地域の名前
* ページビュー数

![アカウント地域別ページビュー](./assets/web-engagement-dashboard-page-views-by-account-region.png){width="500" zoomable="yes"}

## [!UICONTROL アカウント業種別ページビュー数] {#page-views-by-industry}

>[!CONTEXTUALHELP]
>id="ajo-b2b_web_engagement_page_views_by_industry"
>title="アカウント業種別ページビュー数"
>abstract="アクティブに関連付けられたアカウントの業界分類別のページビュー数。"

このビジュアライゼーションは、アクティブなアカウント関連付けを持つビューについて、アカウント業界別のページビュー数を表示します。 このツールを使用して、業界全体のweb アクティビティを比較します。 グラフの棒にカーソルを合わせると、次の詳細が表示されます。

* アカウント業界の名前
* ページビュー数

![アカウント業種別ページビュー数](./assets/web-engagement-dashboard-page-views-by-account-industry.png){width="500" zoomable="yes"}

## データの活用 {#engage-with-data}

データにエンゲージするには、_詳細_ （**...**）を使用します 各グラフの右上にあるメニューで、**[!UICONTROL 詳細を表示]**&#x200B;を選択して、拡張データとインサイトを表示します。

表示されるポップアップには、データの分類を示すグラフと表が含まれます。

データをダウンロードするには、データテーブルの右上にある「**[!UICONTROL CSVをダウンロード]**」をクリックします。

![&#x200B; トップページビューテーブル詳細ポップアップを表示 – 「CSVをダウンロード」をクリック &#x200B;](./assets/web-engagement-dashboard-top-page-views-view-more.png){width="700" zoomable="yes"}
