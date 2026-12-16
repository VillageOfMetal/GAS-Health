# GAS-Health
SpreadSheetとGoogle Healthを連携した健康管理
# 健康管理表自動更新スクリプト (GAS + Google Health API)

Google Health API (v4) から日次の睡眠データおよび安静時心拍数を取得し、Google スプレッドシートの月別シートへ自動で記録・可視化する Google Apps Script (GAS) プロジェクトです[cite: 1]。

※本スクリプトは開発者自身の個人利用（シングルユーザー運用）を目的としています。

## 主な機能

1. **Google Health API 連携 (OAuth 2.0)**
   - GAS の `OAuth2` ライブラリを使用し、オフラインアクセス（リフレッシュトークン保持）で認証を管理します[cite: 1]。
2. **睡眠データ・安静時心拍数の取得**
   - 実行日前日の「就寝〜翌朝（実行日）の起床」の睡眠セッション（`mainSleep` 優先）を取得します[cite: 1]。
   - 睡眠ステージ（`AWAKE`・`OUT_OF_BED` を除く）から実睡眠時間（分）および睡眠4時刻（就寝・入眠・起床・離床）を抽出します[cite: 1]。
   - 日次安静時心拍数（`daily-resting-heart-rate`）を取得します[cite: 1]。
3. **コンディションスコアの算出**
   - 実睡眠時間（目標420分）と安静時心拍数（基準45bpm）からスコアを算出します[cite: 1]。
4. **スプレッドシート自動記録**
   - 対象年月（`yyyy年m月` または `yyyy年mm月`、全角数字対応）のシートを検索し、A列の日付が一致する行に記録します[cite: 1]。
   - D〜G列：睡眠4時刻（就寝・入眠・起床・離床、JST `HH:mm`）[cite: 1]
   - L列：コンディション指標[cite: 1]
   - M列：安静時心拍数（bpm）[cite: 1]
   - O列：メモ欄への自動記録タイムスタンプ（`[自動記録 yyyy/MM/dd HH:mm]`）の付与・更新[cite: 1]

## 使用する OAuth スコープ

本アプリは以下の読み取り専用スコープのみを要求します[cite: 1]。
- `https://www.googleapis.com/auth/googlehealth.sleep.readonly`（睡眠データの読み取り）
- `https://www.googleapis.com/auth/googlehealth.health_metrics_and_measurements.readonly`（安静時心拍数など健康指標・測定値の読み取り）[cite: 1]

## セットアップ手順

1. Google Apps Script エディタを開き、`GAS_Health.js` を配置します[cite: 1]。
2. ライブラリとして `OAuth2`（Apps Script OAuth2）を追加します[cite: 1]。
3. Google Cloud コンソールで作成した OAuth 2.0 クライアント ID とシークレットを、スクリプト内の `CLIENT_ID` / `CLIENT_SECRET` に設定します[cite: 1]。
4. 初回認証を行うため、`updateSleepLog` を実行してログに出力される認証URLを開き、アクセスを許可します[cite: 1]。
5. 必要に応じて `inspectCurrentTokenScopes` でトークンのスコープ・有効期限を確認します[cite: 1]。
6. GAS の時間主導型トリガーで `updateSleepLog` を毎日実行するよう設定します[cite: 1]。

## 主な関数一覧

- `updateSleepLog()`: データ取得からスプレッドシート書き込みまでを実行するメイン関数[cite: 1]
- `getHealthService()`: OAuth2 サービスインスタンスの生成[cite: 1]
- `authCallback(request)`: OAuth2 認証コールバック処理[cite: 1]
- `inspectCurrentTokenScopes()`: 現在のアクセストークンのスコープと有効期限（JST）をログ出力[cite: 1]
- `resetHealthAuth()`: 保存されている認証情報をリセットし再認証可能な状態にする[cite: 1]
