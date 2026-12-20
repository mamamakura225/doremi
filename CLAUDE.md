# CLAUDE.md — どれみ 開発規約

耳で覚えた「ドレミ」を五線譜に音符として置いて視覚的に学ぶ、5歳児向けのスマホ／タブレット用Webアプリ（横向き）。Vite + TypeScript + React + Tailwind CSS v4 + Tone.js のスタンドアロンPWA。バックエンド・認証・外部APIを持たない**純クライアント**アプリ。
本ファイルは AIエージェントのコンテキスト汚染・無限デバッグループ・破壊的変更を抑止するための不変の指示書である。
エージェント共通の応答ガイドライン・思考/コーディング規約（Karpathy規範）は端末のグローバル規約（`~/.claude/CLAUDE.md`）に一本化しており、本書は**プロジェクト固有規約のみ**を定める。

## ドキュメント
- [docs/requirements.md](./docs/requirements.md) — 何を作るか（MVPスコープ・スコープ外・制約）
- [docs/architecture.md](./docs/architecture.md) — なぜその設計か（不採用にした案とその理由を含む）

**機能を足す・変える・消すときは同じPRで該当 doc を更新する。** 本書には守る鉄則（結論）だけを置き、理由は docs 側に書く。

## プロジェクト構成
- **他プロジェクトとの混同禁止**：dtask / piano-pet / pashari / nuibon 等の規約（`gen-sw`・`apps/*` 構造・Next.js前提など）は一切持ち込まない。完全に独立した Vite + React スタンドアロン構成。
- 主要ディレクトリ：`src/lib`（純ロジック：音高マッピング・スナップ計算・シーケンス・座標変換）/ `src/audio`（Tone.js / Web Speech ラッパー）/ `src/hooks`（DOM計測に依存する判定：鍵盤の表示可否・向き・画面高）/ `src/components`（UI・SVG五線譜・鍵盤・音部記号）/ `src/`（App・エントリ）。
- 純ロジック（音高↔座標マッピング、スナップ、音符配列）は React/Tone.js から切り離し、Vitest でユニットテスト可能に保つ。

## 主要実行コマンド
```bash
npm run dev       # 開発サーバー（Vite）
npm run gate      # 全ゲート（lint → typecheck → test(coverage) → build。CI と同じ順）
npm test          # Vitest（src/lib の純ロジック中心）
npm run lint      # oxlint
npm run build     # tsc -b ＋ 本番ビルド（vite build）
```

## プロジェクト固有の鉄則

### ① 設計合意（Antigravityレビュー済み・理由は [docs/architecture.md](./docs/architecture.md)）
- **D&D**：HTML5 DnD APIは使わず **Pointer Events 自前実装**。単一 `pointerId` のみ追跡・`setPointerCapture`・`touch-action:none`/`user-select:none` は必須。
- **譜面描画**：**SVG自前**（VexFlow不使用）。音部記号の切り替えは音高↔Y座標のマッピング表の差し替えで行う。
- **音域**：ト音（デフォルト）で C4〜E5、ヘ音で F2〜A3。どちらも10音で、ドレミの並びは同じ。音部記号の追加は `pitch.ts` のマッピング表の追加を軸にする（描画・スナップ・再生は `Pitch` 経由）。ただし記号描画・地の音色・ラベルの三項分岐は残っている → [docs/architecture.md](./docs/architecture.md)。切替時は盤面をリセットする。
- **ド の位置**：下加線1本。スナップ領域に**半透明の足場ガイド**を常時表示する（例外: よみとりはガイドを出さず、ドに本物の下加線を描く）。
- **音符上限**：**1ページ10列**（列間隔の下限 `MIN_COLUMN_PITCH` から決まる。列は固定グリッドで、音符数に応じて動かさない）。満杯後は「つぎのうた」で空ページ追加、`pages: PlacedNote[][]` を連結再生（境界に1ステップ小休符）。
- **音の長さ**：**ふつう／のばす の2値のみ**。のばす音は2列＝2ステップ。上限は音符の個数でなく**列数**で数える（`usedColumns()` が正・`notes.length` で満杯判定しない）。拍・小節・音符の種類は持ち込まない。
- **ドレミ色相連動**：符頭を音高色で塗る（`src/lib/colors.ts` が正）。鍵盤の白鍵も同じ色。
- **鍵盤併記**：縦に余裕がある画面だけ（`KEYBOARD_MIN_RATIO`）。出すときは viewBox を下へ伸ばす＝五線譜は縮めない。黒鍵は飾り（当たり判定なし。よみとりでは押下を受け止めるだけ）。鍵盤から音符は置かない。
- **よみとり**：Board に相乗りせず `ReadingGame`（専用 viewBox `0 100 1100 440`）で全端末に鍵盤を出す。最初の出題はメニューのクリックの中で鳴らす。出題は `playNote` だけ（読み上げない）。じゆうから入って出ても盤面に触らない。
- **絵と演出**：[docs/art-direction.md](./docs/art-direction.md) に従う（インライン SVG・パレット・可読性の禁則・容量予算）。五線の紙の上には音符と学習の手がかり以外を常駐させない。
- **アニメーションを足したら** `src/index.css` の `prefers-reduced-motion` ブロックにも `animation: none` を足す（`src/motion.test.ts` が検査）。

### ② オーディオ（Tone.js / Web Speech）
- **iOS unlock**：**初回タップで `Tone.start()`**。Web Speech の `primeSpeech()` は**タップと同一tickで同期的に**呼ぶ（理由は [docs/architecture.md](./docs/architecture.md) オーディオ節）。
- **スクラブ発音**：**音域ゾーンを跨いだ瞬間のみ**再トリガする（同一音内では鳴らさない）。
- **制作中の音は通常音で固定**。音色切替は再生時だけに効かせる。うたモードは楽器音に**重ねて**読み上げる（読み上げ単体にしない）。

### ③ 横向き前提
- ランドスケープは技術的に強制不可。**縦向き検知で「よこむきに してね」オーバーレイ**を出す。PWA manifest は `orientation: landscape` を宣言（保証ではない）。
- **ヘッダーに高さを使わせない**：ボタンは `shrink-0`・入らなければ折り返す・アイコンだけの丸ボタンで、高さ500px未満では丸を 44px にする（`isShortScreen()`）。子どもに触らせたくない操作は ⚙ 長押しのおとなメニューに置く。理由は [docs/architecture.md](./docs/architecture.md)。横向きスマホでは盤面の高さが最も希少な資源。

### ④ コミット規約（Vercelデプロイブロック防止）
- コミット著者メールは **GitHubアカウントに登録済みのもの**（現行 `makura225@gmail.com`）を使う。未登録メールで commit すると Vercel チェックが FAILURE になる → 理由は [docs/architecture.md](./docs/architecture.md) デプロイ節。
- メッセージ末尾に共同作成者情報（`<現行モデル名>` は現在稼働中のモデル名。例: `Claude Fable 5`）：`Co-Authored-By: Claude <現行モデル名> <noreply@anthropic.com>`

### ⑤ Issue・PR連動
- バックログは GitHub Issues に一本化。PR本文に `Closes #N` を記述して Issue を連動クローズ（コミット件名の括弧表記は対象外）。1 issue = 1 PR。
