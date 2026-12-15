<h1 align="center">🫍 ORCA</h1>

<p align="center">
  <strong>ローカルファースト型 自律ホワイトボックス・セキュリティ監査ツール</strong><br>
  開発: <a href="https://github.com/SNR-Labs"><strong>SNR Labs</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-macOS%20%7C%20Windows-0d1117?style=flat-square" alt="Platforms" />
  <img src="https://img.shields.io/badge/Mode-Local--First%20Sandbox-2ea043?style=flat-square" alt="Local-First" />
  <img src="https://img.shields.io/badge/Skills-12%20Core%20%2B%20100%20Pro-58a6ff?style=flat-square" alt="Skills" />
  <img src="https://img.shields.io/badge/Focus-Defensive%20White--Box%20Auditing-b91c1c?style=flat-square" alt="Focus" />
</p>

---

## 概要 (Overview)

**Orca** は、アプリケーションセキュリティエンジニア、レッドチーム／ブルーチーム、およびプロフェッショナルなホワイトボックス診断業務向けに **SNR Labs** が開発したデスクトップ型ホワイトボックス・セキュリティ監査ワークベンチです。

ノイズの多い静的アラートだけで終わるのではなく、**コードレベルの解析**、**隔離されたローカル Docker サンドボックスでの検証**、**モジュール式の OWASP ASVS スキルパック**、そして **リアルタイムの Human-in-the-Loop（人間参加型）ステアリング** を組み合わせることで、推測ではなく具体的なランタイム（実行時）の証跡に基づいた確実な脆弱性検出を実現します。

> **設計・思想のクレジット**
> - **ワークベンチ UI と視覚的エルゴノミクス:** **Vigolium** の温かみのある高コントラストなダークワークベンチのタイポグラフィ、高密度なライブテレメトリ、キーボード操作に適した調査ワークフローから着想を得ています。
> - **自律検証マインドセット:** **Artex** の単なる静的パターンマッチングを超え、仮説駆動型かつサンドボックス検証済みのホワイトボックス監査へと進化させるアプローチから着想を得ています。

---

## なぜ Orca なのか？

従来のセキュリティツールの多くは、**浅い静的スキャナー**（高速だが誤検知率が高い）か、**クラウド専用 AI プラットフォーム**（外部インフラへの独自ソースコードのアップロードが必要）のどちらかを選ぶトレードオフを強いてきました。

Orca は、4つの基本原則に基づいて設計されています：

1. **ローカルファースト＆ソースコードの外部アップロード不要**
   リポジトリはお使いのマシン内に留まります。ランタイム検証は、ターゲットごとにロックされた一時的なローカル Docker サンドボックス内でのみ厳格に実行されます。
2. **アラート疲れを防ぐ、証跡（エビデンス）に基づく検出結果**
   確定したすべての検出結果には検証可能なランタイムの証跡が必須となっており、レポートに出力される前の段階で誤検知（フォールスポジティブ）を劇的に削減します。
3. **Human-in-the-Loop（人間参加型）のライブステアリング**
   セキュリティエンジニアが常に主導権を握ることができます。ライブの HTTP トラフィックの検査、**Operator Chat** を通じたアクティブな検証ワーカーへのリアルタイムな指示、監査途中でのカスタムターゲットの追加、さらには詳細な追加調査のためのサンドボックスの一時保持が可能です。
4. **現場のエンジニアリング＆コンサルティングチームのための設計**
   **GitHub**、**あらゆる Git URL**（GitLab、Bitbucket、Gitea、セルフホスト Git）、**ローカルフォルダ**、または **`.zip` ソースアーカイブ** からターゲットをインポートでき、構造化された Markdown、HTML、または PDF レポートとしてエクスポートできます。

---

## 機能比較

| 機能・特徴 | 静的スキャナー (SAST) | Vigolium / Artex クラスのワークベンチ | **🫍 Orca (SNR Labs)** |
| :--- | :---: | :---: | :---: |
| **デスクトップワークベンチ UI** | CLI / Web のみ | 特化型ワークベンチ UI *（Orca UI の着想元）* | ネイティブ・クロスプラットフォーム・デスクトップアプリ (**macOS & Windows**) |
| **自律ホワイトボックス検証** | 静的ルールのみ | 仮説駆動型 AI 監査 *（Orca フローの着想元）* | マルチステージ・トリアージ + 隔離されたローカル Docker 検証 |
| **ライブ Human-in-the-Loop ステアリング** | — | 限定的 / 実行後のみ | **リアルタイム Operator Chat**（チェックの誘導、ターゲット追加、サンドボックス保持） |
| **モジュール式スキルレジストリ** | 固定ルールセット | 組み込みプロンプト | **112 種類のモジュール式 OWASP ASVS パック**（`12 Core` 無料 + `100 Pro` クラウド同期） |
| **リポジトリソース** | ローカル / CI | GitHub / ローカル | **GitHub + 汎用 Git URL (GitLab/Bitbucket/セルフホスト) + ローカル + `.zip`** |
| **ソースコードのプライバシー** | ローカル | クラウドホストが多い | **100% ローカル実行**（一時サンドボックスの自動クリーンアップ付き） |
| **証跡駆動型レポート** | 生のアラート | 構造化された検出結果 | HTTP 通信記録、修正差分（Diff）、MD/HTML/PDF エクスポートを備えた証跡付きレポート |

---

## 主な機能

- **マルチスタック対応:** Laravel、PHP、Next.js、React、Node.js、TypeScript、Go、Rust、Python Django、FastAPI、Java Spring Boot、ASP.NET Core、Ruby on Rails など、モダンからレガシーまで幅広い Web スタックをサポート。
- **モジュール式 OWASP ASVS スキルレジストリ:** [orca-pro-skills](https://github.com/SNR-Labs/orca-pro-skills) を搭載。**12 種類の Core** ベースラインスキルと、ビジネスロジック、エンタープライズ SaaS、マルチテナント分離、認証（Auth）、SSO、JWT、API、GraphQL、gRPC、クラウドランタイムのシークレット衛生管理、フレームワーク内部構造などを網羅する **100 種類の Pro** 高度検証パックを提供。
- **インタラクティブ・ライブ監査ワークベンチ:** リアルタイムトランスクリプト、HTTP リクエスト＆レスポンスインスペクター、アタックサーフェスマップ、コンテナログ、そしてライブ **Operator Chat** を統合。
- **クロスプラットフォーム・デスクトップ体験:** ネイティブの Docker Desktop または軽量な WSL2 Docker Engine をサポートする、**macOS** および **Windows** 向けのネイティブ・ダークモード対応デスクトップビルド。

---

## 提供状況とアクセス

Orca は現在、**SNR Labs** にて **社内限定ロールアウト（プライベート展開）** 中であり、社内のセキュリティリサーチおよびホワイトボックス・セキュリティ診断業務の基盤として運用されています。

- **公開スキルレジストリ:** [SNR-Labs/orca-pro-skills](https://github.com/SNR-Labs/orca-pro-skills)
- **Organization:** [github.com/SNR-Labs](https://github.com/SNR-Labs)
- **お問い合わせ・ホワイトボックス診断のご依頼:** このリポジトリで Issue を作成するか、GitHub 経由で **SNR Labs** チームまでご連絡ください。

---

## 責任ある利用について

Orca は、管理された環境下での**許可された防御的セキュリティ監査、コードレビュー、およびホワイトボックス検証**のみを目的として設計されています。いかなるコードベースやシステムに対しても、監査を実施する前に明示的な許可を得ていることを確認する責任は、すべて利用者本人に帰属します。

---

<p align="center">
  <sub>© 2026 <strong>SNR-Labs</strong> · Defensive Security Research &amp; Tooling</sub>
</p>
