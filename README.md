# Takumi Tamaki（玉置 伎） / Software Engineer

要件定義〜設計・実装・試験・導入支援・運用保守まで、一気通貫で推進します。  
WPF（C#）を軸に、現場業務に沿ったUI設計と長期安定稼働（例外設計 / ログ / 復帰 / 設定外部化）を重視した開発が強みです。  
個人開発では iOS/Android アプリも開発しています。

- 🔗 Portfolio: https://tak950103.github.io/my-portfolio
- 🧑‍💻 GitHub: https://github.com/tak950103
- 🍎 Apps: [（よみポン）](https://apps.apple.com/jp/app/%E3%82%88%E3%81%BF%E3%83%9D%E3%83%B3/id6752224574)
  
---

## Strengths
- 要件整理・優先度付け / 関係者調整・合意形成
- 運用を見据えた設計（例外・ログ・通信復帰・設定の外部化）
- 非IT層にも伝わる説明で、導入〜運用定着まで支援
- 個人開発：アプリ企画〜実装〜公開〜改善まで自走

---

### 📚 子ども向け読書管理アプリ（読書記録・スタンプ・おすすめ）
- ISBNスキャン/手入力 → API連携で書誌情報取得（openBD 等）
- 読書履歴・達成状況（月別/最多）・スタンプラリー表示
- おすすめ本表示（LLM連携）
- Repo: https://github.com/tak950103/book-manager-app

### 🖥️ RawInput：複数スキャナ入力識別（WPF）
- USBスキャナ入力をデバイス単位で識別し、履歴を分離表示
- WM_INPUT / GetRawInputData / ToUnicodeEx を使用
- Repo: https://github.com/tak950103/raw-input-scanner-app

### 🔎 手書き/印字 文字認識 一致判定（ONNX + WPF）
- PyTorch学習→ONNX変換、セル分割（25×12）して分類・一致判定
- 一致/不一致の集計・プレビュー表示
- Repo: https://github.com/tak950103/compare-app

### 🧑‍🏫 教員支援システム（フロントエンドデモ / React + Vite）
- 時間割/カレンダー/ToDo/検索/設定など、現場想定のUI
- react-router-dom / Hooks / 画面構成と操作性を重視
- Repo: https://github.com/tak950103/teacher-demo-app

### 📱 OCR + バーコード比較（Android / Kotlin）
- ML Kit（OCR/Barcode） + 誤認識補正 + 安定検出
- Jetpack Compose / CameraX / Navigation
- Repo: https://github.com/tak950103/ocr-test-app

---

## Tech Stack
- Backend/Business: C#, .NET, WPF, SQL
- Frontend: React, Vite, JavaScript
- Mobile: Swift / Kotlin（Compose）
- ML: PyTorch, ONNX, ML Kit
