# ドトリフィルム (Dotori Film)

![Swift](https://img.shields.io/badge/Swift-SwiftUI-F05138?logo=swift&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-iOS-000000?logo=apple&logoColor=white)
![Architecture](https://img.shields.io/badge/Architecture-MVVM%20%2F%20Protocol%20DI-2EA44F)
![Tests](https://img.shields.io/badge/Tests-XCTest%20%2F%20XCUITest-4CAF50)

**「ドトリフィルム（Dotori Film）」** は、名作アニメーション作品の一覧閲覧・詳細表示・検索・お気に入り管理ができる非公式ファン向け iOS アプリです。  
**Swift Concurrency（`async/await`・`Sendable`）** と **Protocol ベースの依存性注入（Mock 差し替え対応）** を用いた保守性・テスト容易性の高い構成で実装し、App Store に公開しています。

[![App Store](https://img.shields.io/badge/App_Store-ドトリフィルム-0D96F6?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/jp/app/%E3%83%89%E3%83%88%E3%83%AA%E3%83%95%E3%82%A3%E3%83%AB%E3%83%A0/id6825637546)

---

## 📱 スクリーンショット

| ホーム | 作品詳細 | 検索 | お気に入り | 設定 |
| :---: | :---: | :---: | :---: | :---: |
| <img src="screenshots/01_home.png" width="160" alt="ホーム画面"> | <img src="screenshots/02_detail.png" width="160" alt="詳細画面"> | <img src="screenshots/03_search.png" width="160" alt="検索画面"> | <img src="screenshots/04_favorites.png" width="160" alt="お気に入り画面"> | <img src="screenshots/05_settings.png" width="160" alt="設定画面"> |

---

## ✨ 主な機能

- **作品一覧・詳細・検索**: 非同期 API 取得による作品リスト表示、詳細閲覧、キーワード検索
- **お気に入り管理**: `UserDefaults` を用いたローカル永続化（Protocol 抽象化）
- **多言語・外観設定**: 端末言語検出と言語切替、ライト／ダークモード切替
- **サポート・プライバシーポリシー連携**: 多言語（日・韓・英）静的ページ（`docs/`）との連携

---

## 🛠️ 技術スタック・設計

- **UI / 言語**: SwiftUI / Swift
- **非同期処理**: Swift Concurrency（`async/await`, `Sendable` 値型サービス）
- **アーキテクチャ**: MVVM + Protocol ベース DI（`GhibliService` / `FavoriteStorage` と各 `Mock` 実装）
- **ネットワーク**: 汎用 `Decodable` `fetch` メソッド + `APIError` / `LoadingState` 状態管理
- **テスト**: `XCTest`（外観・ローカライズ等）・`XCUITest`

---

## 📁 ディレクトリ構成

```text
ghibliApp/
├── Favorites/       # お気に入り ViewModel・FavoriteStorage (Default / Mock)
├── Model/           # Film / Person / AppLanguage / AppAppearance
├── Networking/      # GhibliService (Default / Mock)・APIError・各種 ViewModel
├── Resources/       # ローカライズリソース
├── Utility/         # 共通ユーティリティ
└── Views/           # Home / Detail / Search / Favorites / Settings 画面
docs/                # 多言語サポート・プライバシーポリシー HTML
```

---

## 📜 免責事項

本アプリは非公式のファンメイドアプリであり、株式会社スタジオジブリとは一切の提携・後援関係にありません。作品・画像・キャラクター等の権利は各権利者に帰属します。
