# AICU Japan 契約・モラルガイドライン規約集

このリポジトリは、AICU Japan 株式会社が公開・整備する、契約書、業務条件、モラルガイドライン、AI利用規約、制作・開発に関するポリシー集です。

AICU AIDX Lab では、お客様、開発者、クリエイティブAI分野のクリエイターの皆様にとって、AI/DX時代の業務や制作が「三方よし」となることを目指し、契約・権利・責任範囲・AI利用・制作倫理に関する考え方を公開で整備しています。

本リポジトリの文書は、AI/DX支援、生成AI活用、準委任業務、AIクリエイティブ制作、開発支援、PoC、教育、研究、コンテンツ制作等において、関係者が安心して協議・契約・制作を進めるための参考資料として提供するものです。

## 主な文書

### 契約・業務条件（AIDX Lab）

- [AICU AIDX Lab 業務案件基本条件（準委任契約の場合・案）](semi-mandate-basic-terms-ja.md)
- [個別注文書・特約記載例（準委任契約の場合・案）](order-form-special-terms-ja.md)
- [用語集](glossary-ja.md)

### モラルガイドライン・ポリシー

- [生成AIクリエイター仕草（v.2026.7）](creative-ai-creator-shigusa.md)
- [Creative AI Creator's Code of Conduct: Shigusa (v.2026.7)](creative-ai-creator-conduct.md)
- [画像生成AIクリエイター仕草（v.1.0）](creative-ai-creator-shigusa-v2024.md)（旧版）
- [Generative AI Creator's Code of Conduct (v.2025 Edition, archived)](creative-ai-creator-conduct-v2025.md)（旧版）
- [AICUメディアポリシー / AICU Media Policy (v.2026)](media-policy.md)（原本: https://corp.aicu.ai/media-policy ）
- [プライバシーポリシー / Privacy Policy](privacy-policy-ja.md)（原本: https://corp.aicu.ai/ja/privacy ）
- [アクセシビリティに関する声明](accessibility-statement.md)

### AICU.jp のサービス規約

- [利用規約（目次）](terms-index-ja.md)
- [法的免責事項・利用条件](terms-legal-ja.md)
- [特定商取引法に基づく表記](commercial-act-ja.md)
- [返金について](refund-policy-ja.md)
- [無料AICU会員(Free)プランポリシー](terms-plan-free-ja.md)
- [AICU Lab+ 会員規約・特約](terms-plan-labplus-ja.md)
- [AIレンタルプラン約款 v1.2](terms-rental-ja.md)
- [AICU AISA（AIセキュリティ外部診断）利用規約（ベータ版）](aisa-terms-ja.md)
- [AiCuty キャラクター利用ガイドライン](terms-aicuty-guideline.md)
- [AICU pub 掲載基準・コミュニティパートナー条件（案）](pub-partner-terms-ja.md)（未施行・aicu.jp/policy には未公開）

### モデルライセンス・限定コンテンツ

- [モデルライセンス: Apache-2.0](terms-apache2.md)
- [モデルライセンス: BetaMina](terms-model-betamina.md)
- [モデルライセンス: FAIPL](terms-model-faipl.md)
- [モデルライセンス: RealVisXL V5](terms-model-realvisxl-v5.md)
- [技術書典25 限定コンテンツ利用条件](terms-thcl25.md)

### このリポジトリの利用条件

- [利用条件](LICENSE.md)
- [免責事項](disclaimer-ja.md)

## aicu.jp/policy への公開

本リポジトリの一部の文書は https://aicu.jp/policy に自動公開されます。

- 公開対象は [publish.json](publish.json) で管理します（ファイル・URLスラッグ・タイトル）。
- main への push 時に GitHub Actions（[notify-aicujp.yml](.github/workflows/notify-aicujp.yml)）が [app-aicujp](https://github.com/aicuai/app-aicujp) のデプロイを起動し、ビルド時に本リポジトリから文書を取得して静的ページを生成します。

## 使用にあたっての注意

- 常に最新版をご利用ください。
- 本リポジトリの文書は、一般的な参考資料及びひな形であり、特定の案件、取引、法的判断にそのまま適用できることを保証するものではありません。
- 最終的な契約内容、法務判断、事業判断については、弁護士、事業法務担当者、その他専門家の確認を行ってください。
- 本リポジトリの文書を使用、参照、改変、転載又は契約に組み込んだことにより生じたいかなる損害についても、AICU Japan 株式会社は一切の責任を負いません。
- 各文書は、法令、判例、実務、AIサービスの利用規約、技術環境、商習慣の変化に応じて予告なく変更されることがあります。
- 公開されているOSS、オープンモデル、外部API、生成AIサービス、クラウドサービス等を利用する場合は、それぞれのライセンス、利用規約、提供条件を確認してください。
- 本リポジトリの内容は、AICU Japan 株式会社の個別案件における最終的な契約条件を示すものではありません。個別案件では、当事者間の協議により別途条件を定める場合があります。

## コメント・PRについて

本リポジトリへのコメント、Issue、Pull Request を歓迎します。

特に、以下のような観点からのご意見を歓迎します。

- 法律専門家、弁護士、企業法務担当者によるレビュー
- AI/DX案件、準委任契約、開発支援、制作委託に関する実務上の改善提案
- 生成AI、OSS、オープンモデル、AIクリエイティブ制作に関する権利処理・モラル・運用上の提案
- 発注者、受託者、エンドユーザー、開発者、クリエイターのいずれかに過度な負担が偏らないための改善提案
- わかりにくい表現、過度に硬い表現、実務で使いづらい表現の修正提案

法律専門家によるレビュー、コメント、改善提案、PRは歓迎します。  
ただし、PRの改修は義務ではなく、判断は AICU Japan 株式会社が行います。個別案件に関する法律相談や紛争相談は、本リポジトリ上では対応いたしません。

## 基本方針「三方よし」

AICU Japan 株式会社は、AI/DX時代の契約・制作・開発において、発注者、受託者、エンドユーザー、開発者、クリエイターのそれぞれが合理的な利益を得られることを重視します。

本リポジトリの文書は、一方的な権利確保や責任転嫁を目的とするものではありません。  
プロジェクト内での利用を妨げず、同時に、既存IP、非公開ノウハウ、データ、スクリプト、テンプレート、創作物、AI利用上の責任範囲が不明確なまま拡散しないようにすることを目的としています。

AIを活用した業務や制作が、関係者にとって持続可能で、透明で、実装しやすいものとなるよう、公開で整備していきます。

## お問い合わせ

AICU Japan 株式会社 AIDX Lab  
info@aicu.jp  
https://aicu.jp/AIDX
