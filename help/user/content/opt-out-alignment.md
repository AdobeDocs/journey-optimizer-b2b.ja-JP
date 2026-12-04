---
title: メールオプトアウトを[!DNL Marketo Engage]に合わせる
description: '[!DNL Journey Optimizer B2B Edition]、[!DNL Experience Platform]、実稼動[!DNL Marketo Engage] インスタンス間でメールの購読解除を調整する方法について説明します。'
feature: Setup, Channels
role: Admin, User
autotag-review: '2026-10-06T17:03:28.864Z'
TQID: 'https://experienceleague.adobe.com/u8z1-RuRtIAz1Ejr2hE5hT7-h4BziipgnhVYar50Bzo'
product_v2:
  - id: aacce07f-424e-489e-8d02-a4fb2f4211bd
    internal-label: Journey Optimizer B2B Edition
feature_v2:
  - id: 4515ee43-e3ce-55db-9ba1-60b2b42b9d75
    internal-label: Privacy
  - id: a4b836d9-ffdd-4df3-a62a-f78b830cf059
    internal-label: Journeys
  - id: d77af7eb-afc3-53f3-a50c-dabc0d05ecfd
    internal-label: Channels
  - id: f01b5556-e951-40ba-8625-2e3001864f2b
    internal-label: Communication channels
subfeature_v2:
  - id: ff0c35fa-aa7e-4050-a37c-198fcacd09e6
    internal-label: Email channel
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
topic_v2:
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
source-git-commit: bf630917cb9c6c5542dcbde3f9fd5707c87ca636
workflow-type: tm+mt
source-wordcount: '1219'
ht-degree: 1%
---
# メールオプトアウトを[!DNL Marketo Engage]に合わせる {#align-opt-outs}

実稼動[!DNL Marketo Engage] インスタンスも使用する場合は、[!DNL Journey Optimizer B2B Edition]、[!DNL Experience Platform]、[!DNL Marketo Engage]をまたいでメールのオプトアウト（登録解除）を調整できます。 ひとつのシステムで購読を解除した人は、そのすべてが抑制されます。 実稼動[!DNL Marketo Engage] インスタンスはオプションなので、このページはインスタンスを使用する場合にのみ適用されます。 [!DNL Journey Optimizer B2B Edition]が送信時に同意を評価する方法について詳しくは、[同意設定](./channels-consent-preferences.md)を参照してください。

## 関連システム {#align-systems}

| システム | オプトアウトの調整における役割 |
| --- | --- |
| [!DNL Experience Platform] ([!DNL Real-Time CDP]) | [!DNL Journey Optimizer B2B Edition]のプロファイル ストアと信頼できる唯一の情報源。 すべてのソースが更新する同意属性が保持されます。 |
| [!DNL Journey Optimizer B2B Edition] | メールを送信し、メールの登録解除イベントを通じて登録解除をキャプチャします。 |
| [!DNL Marketo Engage] インスタンスが[!DNL Journey Optimizer B2B Edition]用にプロビジョニングされました | [!DNL Journey Optimizer B2B Edition]のメール配信とワークフローを強化するバックグラウンド インスタンス。 顧客向けではなく、直接使用することもありません。 |
| 実稼動[!DNL Marketo Engage] インスタンス | プライマリ [!DNL Marketo Engage] インスタンス。 [!DNL Journey Optimizer B2B Edition]からトリガーされたアクションを実行できますが、[!DNL Journey Optimizer B2B Edition]とデータを共有しません。 そのデータは、ソース接続として設定した場合にのみ[!DNL Experience Platform]に到達します。 |

次の図は、このページで後述する各整列オプションについて、これらのシステム間でオプトアウトがどのように移動するかを示しています。

![3つのオプションが、ジャーニーの電子メール、[!DNL Marketo Engage]および[!DNL Experience Platform]をまたいで電子メールの同意を調整します。](./assets/opt-out-alignment-overview.svg){width="800" zoomable="yes"}

## 同意の保存方法 {#align-consent-storage}

すべてのソースは、[!DNL Experience Platform] プロファイルの単一の同意属性（オプトインまたはオプトアウト）を更新します。 [!DNL Journey Optimizer B2B Edition]と[!DNL Marketo Engage]は両方とも同じ属性に書き込みます。 別に、[!DNL Journey Optimizer B2B Edition]と[!DNL Marketo Engage]の両方で、ユーザーがメールを通じてオプトアウトすると、購読解除イベントが生成されます。

| システム | フィールド | 値 |
| --- | --- | --- |
| [!DNL Experience Platform] （[!DNL Journey Optimizer B2B Edition]の信頼できる唯一の情報源） | `consents.marketing.email.val` | `n` （オプトアウト）または値なし |
| [!DNL Marketo Engage] | `unsubscribed` | `TRUE` / `FALSE` |

[!DNL Marketo Engage] ソース接続は`unsubscribed`を`consents.marketing.email.val`にマッピングします。 `TRUE`は`n`になります。 `FALSE`は値を返しません。[!DNL Journey Optimizer B2B Edition]はオプトインとして扱われます。

>[!CAUTION]
>
>フィールドでは、異なる値の形式と意味が使用されます。 例えば、[!DNL Marketo Engage] `unsubscribed = TRUE`ではオプトアウトした人物を意味し、[!DNL Experience Platform] `val = n`ではオプトアウトした人物を意味します。 値を注意深くマッピングします。
>
>[!DNL Journey Optimizer B2B Edition]と[!DNL Marketo Engage]は同じ同意属性に書き込むため、属性だけで同期すると、前回の更新で以前の更新が上書きされ、フィードバックループが作成される可能性があります。 次のオプションは、登録解除イベントまたは単一のオリジンから同期することで、これを回避します。

## 同期スケジュール {#align-sync-schedule}

[!DNL Journey Optimizer B2B Edition]と[!DNL Experience Platform]は、非対称スケジュールでバックグラウンドで同意を同期します：

* [!DNL Journey Optimizer B2B Edition] ～ [!DNL Experience Platform]：約4時間ごと
* [!DNL Experience Platform] ～ [!DNL Journey Optimizer B2B Edition]：約24時間ごと

ソース接続を通じて[!DNL Experience Platform]に入る[!DNL Marketo Engage] データは、約15分ごとにストリーミングされます。

>[!NOTE]
>
>このページの待ち時間は、テスト中に観察されたおおよその値です。 これらはSLAの義務ではありません。

## 整列オプション {#align-options}

次のオプションでは、同期の両方の方向について説明します。 オプション 1および2は、[!DNL Journey Optimizer B2B Edition]から[!DNL Marketo Engage]までのオプトアウトを送信します。 オプション 3は、[!DNL Marketo Engage]から[!DNL Journey Optimizer B2B Edition]までのオプトアウトを送信し、オプトインもサポートします。

| | 選択肢1:ジャーニーの行動 | オプション 2：オーディエンスのアクティベーション | オプション 3: [!DNL Marketo Engage]登録解除ページ |
| --- | --- | --- | --- |
| 方向 | [!DNL Journey Optimizer B2B Edition] ～ [!DNL Marketo Engage] | [!DNL Journey Optimizer B2B Edition] ～ [!DNL Marketo Engage] | [!DNL Marketo Engage] ～ [!DNL Journey Optimizer B2B Edition] |
| 登録解除がキャプチャされる場所 | [!DNL Journey Optimizer B2B Edition] | [!DNL Journey Optimizer B2B Edition] | [!DNL Marketo Engage] |
| おおよその待ち時間 | 約30分 | 約24～48時間 | 約24時間 |

### 選択肢1:ジャーニーの行動 {#align-option-journey}

[!DNL Journey Optimizer B2B Edition]人のジャーニーが登録解除イベントをリッスンし、[!DNL Marketo Engage] キャンペーンを直接呼び出します。 このオプションは最速で、ほぼリアルタイムの抑制を提供します。 変更は、既存の[!DNL Marketo Engage] ソース接続を通じて[!DNL Experience Platform]に戻ります。

![&#x200B; ユーザージャーニーが[!DNL Marketo Engage] キャンペーンをリクエストして、メールの購読解除と同意の同期を記録します。](./assets/opt-out-option-1-journey-action.svg){width="800" zoomable="yes"}

**データフロー：**

1. [!DNL Journey Optimizer B2B Edition] メールを通じて購読を解除したユーザー。 これにより、`mailingKey.sourceType`の範囲の`directMarketing.emailUnsubscribed` イベントが生成されます。
1. ユーザージャーニーはイベントをリッスンし、**キャンペーンをリクエスト** アクションを実行します。
1. 実稼動[!DNL Marketo Engage] インスタンスのトリガーキャンペーンでは、`unsubscribed`から`TRUE`に設定する&#x200B;**Change Data Value** フローステップが実行されます。
1. 更新プログラムは、[!DNL Marketo Engage] ソース接続を通じて[!DNL Experience Platform]に戻ります。

購読解除は、[!DNL Journey Optimizer B2B Edition]から（約4時間）バックグラウンド同期を通じて直接[!DNL Experience Platform]に到達します。

**遅延：**&#x200B;約30分 これには、[!DNL Journey Optimizer B2B Edition] ～ [!DNL Marketo Engage] （ほぼリアルタイム）、[!DNL Marketo Engage] スマートキャンペーン、[!DNL Marketo Engage] ～ [!DNL Experience Platform] （約15分）が含まれます。

**設定した内容：**

* [!DNL Journey Optimizer B2B Edition]では、実稼動[!DNL Marketo Engage] インスタンスとの統合、`emailUnsubscribed`のXDM イベント設定（`mailingKey.sourceType`を含む）、**キャンペーンの要求** アクションを持つ個人ジャーニーが表示されます。
* [!DNL Marketo Engage]内：**Change Data Value**&#x200B;を実行する&#x200B;**Request Campaign**&#x200B;でトリガーキャンペーンを持つ運用プログラム。

**特典：**

* 3つのオプションの中で最も速い。
* `sourceType`によって範囲が指定されているため、[!DNL Journey Optimizer B2B Edition]から送信された購読解除のみが反映されます。

**考慮事項：** ジャーニーアクションと受信スマートキャンペーンを構築して管理する必要があります。

### オプション 2：オーディエンスのアクティベーション {#align-option-audience}

[!DNL Experience Platform]さんが登録解除イベントからオーディエンスを作成し、[!DNL Marketo Engage]にアクティベートします。 ロジックは[!DNL Experience Platform]にあります。 オプトインをサポートするには、時間ベースの基準が必要です。

![[!DNL Experience Platform]は[!DNL Marketo Engage]に対して購読解除オーディエンスをアクティブ化します。キャンペーンでは、オプトアウトが記録されます。](./assets/opt-out-option-2-audience-activation.svg){width="800" zoomable="yes"}

**データフロー：**

1. ユーザーが[!DNL Journey Optimizer B2B Edition]電子メールを通じて購読を解除すると、購読解除イベントが[!DNL Experience Platform]に送信されます。
1. [!DNL Experience Platform]では、オプトインに時間ベースの基準を使用して、登録解除イベントにオーディエンスが構築されます。
1. オーディエンスは、[!DNL Marketo Engage]宛先を通じて[!DNL Marketo Engage]にアクティブ化されます。
1. [!DNL Marketo Engage] スマートキャンペーンは、オーディエンスメンバーシップを読み取り、`unsubscribed`を`TRUE`に設定します。

**遅延：**&#x200B;約24 ～ 48時間。 これには、[!DNL Journey Optimizer B2B Edition] ～ [!DNL Experience Platform] （約4時間）、[!DNL Experience Platform] バッチセグメンテーション （24時間ごと）、アクティベーション （約2時間）、[!DNL Marketo Engage] スマートキャンペーン、[!DNL Marketo Engage] ～ [!DNL Experience Platform] （約15分）が含まれます。

**設定した内容：**

* [!DNL Experience Platform]の場合：登録解除イベントに基づくオーディエンス（共有された同意属性ではない）、オプトインの時間ベースの基準、アクティベーション付きの[!DNL Marketo Engage]宛先。
* [!DNL Marketo Engage]内：オーディエンスメンバーシップを読み取り、**データ値の変更**&#x200B;を実行するスマートキャンペーン。

**特典：**

* 共有属性ではなくイベントにもとづいて構築されているため、フィードバックループを回避できます。
* 時間ベースの基準により、オプトインしたオーディエンスが登録解除された場合、そのオーディエンスは除外されます。

**考慮事項：**

* バッチ セグメンテーション スケジュールに依存するため、他のオプションよりも時間がかかります。
* 整列するシステムが増えています（[!DNL Journey Optimizer B2B Edition] ～ [!DNL Experience Platform]、[!DNL Experience Platform] ～ [!DNL Marketo Engage]、[!DNL Marketo Engage] ～ [!DNL Experience Platform]）。

### オプション 3: [!DNL Marketo Engage]登録解除ページ {#align-option-marketo-page}

[!DNL Journey Optimizer B2B Edition]の登録解除ページを使用する代わりに、実稼動インスタンスで[!DNL Marketo Engage]の登録解除ページを使用します。 ユーザーが購読を解除すると、[!DNL Marketo Engage]はそのユーザーの`unsubscribed` フィールドを`TRUE`に設定します。 [!DNL Marketo Engage] ソース接続は、個人レコードを[!DNL Experience Platform]に同期し、フィールドを同意属性にマッピングします。 バックグラウンド同期は、変更を[!DNL Journey Optimizer B2B Edition]に渡します。

![[!DNL Marketo Engage]さんが、ジャーニーの電子メールを除外するために[!DNL Experience Platform] プロファイルの更新を登録解除します。](./assets/opt-out-option-3-marketo-unsubscribe-page.svg){width="800" zoomable="yes"}

**データフロー：**

1. [!DNL Marketo Engage]の購読解除ページ （またはweb フォームまたはCRMの更新）を通じて、購読解除を行います。 [!DNL Marketo Engage]は、人物レコードに`unsubscribed`から`TRUE`を設定します。
1. [!DNL Marketo Engage] ソース接続は、人物レコードを[!DNL Experience Platform]に同期し、`unsubscribed`を`consents.marketing.email.val`にマッピングします（`n`に設定）。
1. バックグラウンド同期は、更新された同意属性を[!DNL Experience Platform]から[!DNL Journey Optimizer B2B Edition]に渡します。
1. この人物は[!DNL Journey Optimizer B2B Edition]で抑制されています。

**遅延：**&#x200B;約24時間。 これには、[!DNL Marketo Engage] ～ [!DNL Experience Platform] （約15分）および[!DNL Experience Platform] ～ [!DNL Journey Optimizer B2B Edition] （約24時間）が含まれます。

**設定するもの：**&#x200B;既存の[!DNL Marketo Engage]の購読解除オプション（電子メール、web フォーム、またはCRM）と、[!DNL Experience Platform]の既存の[!DNL Marketo Engage] ソース接続。

**特典：**

* 既存のソース接続を再利用するため、新しい設定はほとんど必要ありません。
* 購読解除とオプトインの両方に1つのパスを提供します。

**考慮事項：**

* [!DNL Marketo Engage]件の登録解除ページで発生した登録解除は、[!DNL Journey Optimizer B2B Edition]件の電子メールレポートには含まれません。
* [!DNL Journey Optimizer B2B Edition]の適用には、[!DNL Experience Platform]からのバックグラウンド同期のため、約24時間かかります。

## オプトインレコメンデーション {#align-opt-in}

[!DNL Marketo Engage] ルートでオプトインを維持します。 再同意は[!DNL Marketo Engage]から開始され、[!DNL Journey Optimizer B2B Edition]に構築された個別のプリファレンスセンターではなく、オプション 3と同じソース接続パスを経由します。

![[!DNL Marketo Engage]個のオプトインにより、[!DNL Experience Platform]個のプロファイルが更新され、ジャーニーメールの利用条件が復元されます。](./assets/opt-in-marketo-route.svg){width="700" zoomable="yes"}

1. [!DNL Marketo Engage] web フォームを使用してオプトインするか、営業担当者がCRMのレコードを更新します。
1. [!DNL Marketo Engage] ソース接続は、人物レコードを[!DNL Experience Platform]に同期します。 `unsubscribed`が`FALSE`に設定されている場合、同意属性はクリアされ、ユーザーはオプトインとして扱われます。
1. ユーザーは、再び[!DNL Journey Optimizer B2B Edition]から電子メールを受信する資格があります。

このルートでは、既存の設定を再利用し、再同意のために単一のオリジンを保持し、上書きやフィードバックループのリスクが発生する複数のシステムからの共有同意属性の書き込みを回避します。 オプション 2を使用する場合は、オプトインしたユーザーが登録解除オーディエンスから離脱するように、オーディエンスの時間ベースの基準も使用します。
