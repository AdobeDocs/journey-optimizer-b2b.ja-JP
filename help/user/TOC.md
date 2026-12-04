---
user-guide-title: Journey Optimizer B2B エディションのドキュメント
user-guide-description: Adobe Journey Optimizer B2B Edition の概要と、ビルトインの生成 AI と業界最先端の自動化機能を使用して、アカウントと購買グループのジャーニーを調整する方法について説明します。
source-git-commit: d6d06ea60fad744b200e8c6ab19c16efe8a23d24
workflow-type: tm+mt
source-wordcount: '480'
ht-degree: 77%
---

# Journey Optimizer B2B Edition ユーザーガイド {#user}

+ [Adobe Journey Optimizer B2B Edition ドキュメント](guide-overview.md)
+ [リリースノート](./release-notes/release-notes.md)
+ 基本を学ぶ {#get-started}
  + [Journey Optimizer B2B Edition の概要](about-journey-optimizer-b2b-edition.md)
  + 環境の設定 {#admin-setup}
    + [チェックリストを設定](./setup-ultimate.md)
    + [名前空間とスキーマ](./data/namespaces-schemas.md)
    + [XDM フィールドの選択](./admin/xdm-field-management.md)
    + [エクスペリエンスイベントとフィールド](./admin/configure-aep-events.md)
    + [ブランディングドメイン](./start/branding-domains.md)
    + [メールトラッキングと配信](./start/email-protocols.md)
    + [E メール設定](./start/email-setup.md)
    + [Marketo Engage ジャーニーのアクション](./admin/marketo-actions-connect.md)
    + [ユーザー管理](./admin/user-management.md)
  + [ユーザーのオンボーディング](./start/get-started.md)
  + [ログインとホームページ](home-page.md)
+ データ {#data}
  + [データの可用性と同期のタイミング](./data/data-availability-timing.md)
  + [書き出されたデータセット](./data/aep-exported-datasets.md)
  + [データセットクエリ](./data/aep-query-examples.md)
+ AI機能 {#ai-capabilities}
  + [概要](./ai-coworker/ai-overview.md)
  + [アクセスを有効にする](./ai-coworker/enable-ai-access.md)
  + [質問ガイダンス](./ai-coworker/question-guidance.md)
  + [インテントスコア](./ai-coworker/intent-scores.md)
  + CX Enterprise Coworker {#coworker-skills}
    + [概要](./agents/coworker-overview.md)
    + [B2B アカウントと人物向けのオーディエンススキル](./agents/audience-skills-b2b.md)
    + [B2Bジャーニーのスキル](./agents/journey-skills.md)
+ インテリジェントダッシュボード {#dashboards}
  + [Insights ダッシュボード](./dashboards/intelligent-dashboard.md)
  + [エンゲージメントダッシュボード](./dashboards/engagement-dashboard.md)
  + [web エンゲージメントダッシュボード](./dashboards/web-engagement-dashboard.md)
  + [メールパフォーマンスレポート](./dashboards/email-performance-dashboard.md)
  + [購入グループダッシュボード](./dashboards/buying-groups-dashboard.md)
  + [ジャーニーダッシュボード](./dashboards/journeys-dashboard.md)
+ ジャーニー管理 {#journeys}
  + [アカウントおよび人物のジャーニー](./journeys/journeys-overview.md)
  + [ジャーニーの作成と公開](./journeys/create-publish-journey.md)
  + {hide-from-toc}[ジャーニートラフィック制御](./journeys/journey-traffic-control.md)
  + [ジャーニーの再入場](./journeys/journey-re-entry.md)
  + {hide-from-toc}[ジャーニーノード &#x200B;](./journeys/journey-nodes.md)
  + ジャーニーノード {#journey-nodes}
    + [アカウントオーディエンス](./journeys/account-audience-nodes.md)
    + [顧客オーディエンス](./journeys/person-audience-nodes.md)
    + [アクションの実行](./journeys/action-nodes.md)
    + [イベントのリッスン](./journeys/listen-for-event-nodes.md)
    + [パスの分割と結合](./journeys/split-merge-paths-nodes.md)
    + [バリアント分割パス](./journeys/variant-split-paths-nodes.md)
    + [次に最適なパス](./journeys/next-best-path-node.md)
    + [待機](./journeys/wait-nodes.md)
    + [外部ノード](./journeys/external-nodes.md)
  + [ジャーニーの詳細](./journeys/journey-details.md)
+ ジャーニーコンテンツ {#journey-content}
  + チャネルマーケティング管理 {#channel-marketing}
    + [同意の概要](./content/channels-consent-preferences.md)
    + [メールのオプトアウトの調整](./content/opt-out-alignment.md)
  + [SMS チャネル](./content/sms-authoring.md)
  + [WhatsApp チャネル](./content/whatsapp-authoring.md)
  + メールチャネル {#email-channel}
    + [メールの追加](./content/add-email.md)
    + [送信時間の最適化](./content/email-send-time-optimization.md)
    + [メールオーサリング](./content/email-authoring.md)
    + [メールコンテンツの生成](./content/generate-content-emails.md)
    + [GenStudio ワークフロー](./content/genstudio-email-workflow.md)
    + [メールデザインのダークモード](./content/email-dark-mode.md)
    + [管理されたテンプレート](./content/email-authoring-governance.md)
    + [メールの重複の除外](./content/email-deduplication.md)
    + [メールトラッキング](./content/email-tracking-manage.md)
  + Web チャネル {#web-channel}
    + [概要](./content/web-experiences.md)
    + [Web エクスペリエンスデザイン](./content/web-experience-design.md)
    + [単一ページアプリケーション](./content/web-single-page-applications.md)
  + [カスタムパーソナライゼーショントークン](./content/personalization-my-tokens.md)
+ オーディエンス {#audiences}
  + [Experience Platform オーディエンス](./audiences/account-audience-overview.md)
  + [外部オーディエンスのターゲット設定](./audiences/target-external-audience.md)
  + [LinkedIn アカウントでマッチしたオーディエンス](./data/linkedin-account-matched-audiences.md)
  + [デフォルトの XDM フィールド](./admin/field-mapping.md)
  + [プロファイルのテスト](./audiences/test-profiles.md)
+ アカウント {#accounts}
  + 購買グループ {#buying-groups}
    + [概要](./buying-groups/buying-groups-overview.md)
    + [ソリューションに対する関心](./buying-groups/solution-interests.md)
    + [役割テンプレート](./buying-groups/buying-groups-role-templates.md)
    + [デフォルトおよびカスタムの役割](./buying-groups/default-custom-roles.md)
    + [役割インサイト](./buying-groups/buying-group-role-insights.md)
    + 購買グループのスコアリング {#scoring}
      + [エンゲージメントスコア](./buying-groups/engagement-scores.md)
      + [完全性スコア](./buying-groups/completeness-scores.md)
    + [購買グループステージ](./buying-groups/buying-group-stages.md)
    + [購買グループの作成](./buying-groups/buying-groups-create.md)
    + [アカウントの書き出し](./audiences/account-list-export.md)
    + [CRM 内インサイト](./buying-groups/incrm-insights.md)
  + アカウントリスト {#account-lists}
    + [概要](./accounts/account-lists.md)
    + [ジャーニーでの使用](./accounts/account-lists-journeys.md)
  + ユーザーリスト {#people-lists}
    + [概要](./audiences/people-lists.md)
    + [静的な人物リスト](./audiences/people-lists-static.md)
    + [動的な人物リスト](./audiences/people-lists-dynamic.md)
    + [ジャーニーでの使用](./audiences/people-lists-journeys.md)
  + セールスエクスペリエンス {#sales-experience}
    + [アカウントの詳細](./accounts/account-details.md)
    + [購買グループの詳細](./buying-groups/buying-group-details.md)
    + [顧客の詳細](./accounts/person-details.md)
    + [CRM リンク](./accounts/crm-linking.md)
+ コンテンツ管理 {#content-management}
  + メール {#emails}
    + [メールコンテンツを扱う](./content/emails-list.md)
    + プレビューと検証 {#preview}
      + [コンテンツのシミュレート](./content/email-simulate-content.md)
      + [メールのレンダリングのテスト](./content/email-test-rendering.md)
      + [スパムレポート](./content/email-spam-report.md)
    + [メールでの共同作業](./content/email-collaboration-tools.md)
  + アセット {#assets}
    + [概要](./content/assets-overview.md)
    + [C2PA メタデータ](./content/c2pa-metadata.md)
    + 内部アセット {#internal-dam}
      + [内部アセットの操作](./content/internal-image-assets.md)
      + [Adobe Express を使用した画像の編集](./content/image-edit-adobe-express.md)
    + [Adobe Experience Manager 画像アセット](./content/aem-assets.md)
  + テンプレート {#templates}
    + [コンテンツガバナンス](./content/template-content-governance.md)
    + メールテンプレート {#email-templates}
      + [概要](./content/email-templates.md)
      + [メールテンプレートオーサリング](./content/email-template-authoring.md)
      + [HTMLの高度な編集機能](./content/email-template-advanced-html.md)
      + [画像をテンプレートへの変換](./content/email-template-image-convert.md)
    + ランディングページテンプレート（ベータ版） {#landing-page-templates}
      + [概要](./content/landing-page-templates.md)
      + [ランディングページテンプレートのデザイン](./content/landing-page-template-design.md)
  + フラグメント {#visual-fragments}
    + [概要](./content/fragments.md)
    + [フラグメントオーサリング](./content/fragment-authoring.md)
  + フォーム {#forms}
    + [概要](./content/forms.md)
    + [フォームのデザイン](./content/form-design.md)
  + ランディングページ {#landing-pages}
    + [概要](./content/landing-pages.md)
    + [作成と公開](./content/landing-pages-create-publish.md)
    + [ランディングページのデザイン](./content/landing-page-design.md)
    + [ランディングページコンテンツの生成](./content/generate-content-landing-pages.md)
  + コンテンツデザインツール {#content-design}
    + [コンテンツモジュール](./content/content-modules.md)
    + [構造コンポーネント](./content/structure-components.md)
    + [コンテンツコンポーネント](./content/content-components.md)
    + [カスタム CSS](./content/design-custom-css.md)
  + ブランド（ベータ版） {#brands}
    + [概要](./content/brands-overview.md)
    + [管理と作成](./content/brands-manage-create.md)
    + [生成AI モデル](./content/generative-ai-models.md)
  + [ブランドテーマ](./content/brand-themes.md)
  + [コンテンツ向け生成 AI](./content/generative-ai-content.md)
  + [コンテンツ評価](./content/content-evaluation.md)
  + [条件付きコンテンツ](./content/conditional-content.md)
  + [コンテンツへのアクセシビリティ](./content/accessible-content.md)
  + パーソナライゼーション {#personalization}
    + [概要](./content/personalization.md)
    + [パーソナライゼーション構文](./content/personalization-syntax.md)
    + [ヘルパー関数リスト](./content/personalization-helper-functions.md)
    + [スクリプトビルダー（Beta）](./content/script-builder.md)
+ 管理 {#admin}
  + [ガバナンス](./admin/governance.md)
  + [プライバシーの管理](./admin/privacy-management.md)
  + [ペルソナマッピング](./admin/persona-mapping.md)
  + 設定 {#configurations}
    + [AEM Assets リポジトリ](./admin/configure-aem-repositories.md)
    + [インテントデータ](./admin/intent-data.md)
    + [エンゲージメントスコアの重み付け](./admin/engagement-score-weighting.md)
    + [外部アクション](./admin/configure-external-actions.md)
    + {hide-from-toc}[&#x200B; イベント収集用のデータストリームの設定](./data/aep-event-collection.md)
  + チャネル {#channels}
    + [メール設定](./admin/configure-channels-emails.md)
    + [SMS 設定](./admin/configure-channels-sms.md)
    + [WhatsApp設定](./admin/configure-channels-whatsapp.md)
    + [web チャネル設定](./admin/configure-channels-web.md)
    + [ランディングページ設定](./admin/configure-channels-landing-pages.md)
    + [Forms設定](./admin/configure-channels-forms.md)
