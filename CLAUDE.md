# infra — Infra 長期インターン採用代理店LP（採用企業向け・B2B）

- 公開URL: https://infra.agent-best.net/ （GitHub Pages）
- サービス: **Infra 長期インターン採用代理店**
- アクセント色: アンバー `#C2610C`
- 読み手は**採用担当者**。求職者向けLPとはトーンも窓口ルールも別物。
- 学生側の求職者向けサービスは `agentbest/student-career`（student.agent-best.net）。企業側＝infra、求職者側＝student-career という対の関係。

## ⚠ このリポジトリ固有の注意

旧版は **Genspark生成物**で、以下が埋め込まれていた（2026-08-11の作り直しで除去済み）:

- Genspark のバッジスクリプト
- **他サイトの Cloudflare Insights トークン**
- Unsplash のホットリンク画像

**復活させないこと。** 過去バージョンから何かを拾ってくるときは必ずgrepで確認する。

## 未対応

コーポレートサイトへ戻るリンクがこのLPだけ無い（コーポレート→infra のリンクはある）。

---

## 採用企業向け（B2B）LP 共通ルール

このリポジトリは**採用企業向けB2B LP 4本**のひとつ。4本は 2026-08-11 に共通のデザインシステムで作り直した。

| ドメイン | リポジトリ | サービス | アクセント色 |
|---|---|---|---|
| scout.agent-best.net | agentbest/scout | スカウト代行（主要媒体全般） | インディゴ #4C4FD8 |
| green.agent-best.net | agentbest/green | Green運用代行（成功報酬・入社時1名50万円） | グリーン #12A150 |
| infra.agent-best.net | agentbest/infra | Infra 長期インターン採用代理店 | アンバー #C2610C |
| offerboxapp.com | agentbest/scoutdaikou_offerbox | OfferBox運用代行 | ティール #0D7E93 |

### 共通の型（新規B2B LPはこれをコピーする）

- `index.html` **1ファイル完結**。CSS・JS・アイコン（インラインSVG）をすべて内包し、**外部CDNを一切読まない**。
- ロゴとファビコンだけは画像ファイル（同ディレクトリの `logo.png` / `mark.png` / `favicon.ico` / `icon-192.png` / `apple-touch-icon.png`）を参照する。原本は `C:\Users\user\ロゴ素材\`（生成スクリプト `make_assets.py` 付き）。
- ヘッダーはサービス名を残し、マーク画像だけを会社ロゴに差し替えている。
- CSS変数トークン（`--paper` / `--ink` / `--accent` / `--navy` 等）＋ **ネイビーのヒーロー＆最終CTA**。アクセント色だけ差し替える。
- `.rv` クラス＋IntersectionObserverでスクロール表示。JS無効時の保険に `<noscript>` で `.rv{opacity:1}`。
- canonical・OGP・favicon（ABマークのSVG data URI）・robots を自ドメインで設定。
- フッターに4本の相互リンク。

### ⚠ 問い合わせ窓口ルール（松岡さんの指示・2026-08-11）

- **CTAから日程調整ツール（Timerex／Calendly）へいきなり遷移させない。** ページ内のお問い合わせフォームで受け、日程調整リンクは**送信後のサンクス画面にだけ**置く。
- フォームはコーポレート `https://www.agent-best.net/contact` と**同一のGoogleフォーム**を使う（フォームID・entry IDは `agentbest/agentbest-lp` の `src/pages/contact.astro` にある）。項目も同じ4つ＝会社名／お名前／メールアドレス／お問い合わせ内容。
- `fetch` の `mode:'no-cors'` で `formResponse` にPOSTし、成功したらサンクス表示に差し替える実装。
- 4LPが同じフォームに入るので、**送信本文の末尾に「お問い合わせ元：〇〇LP」を自動付記**して判別する。新しいB2B LPを作るときも同じ型をコピーし、`SOURCE` 定数だけ変える。
- **求職者向けLPのCTA（Calendly直リンク）とは別ルール。** 混ぜないこと。

### ⚠ Genspark残骸の罠

infra の旧版には Genspark のバッジスクリプト、**他サイトのCloudflare Insightsトークン**、Unsplashホットリンクが埋まっていた（Genspark生成ページの残骸）。同種の生成物を扱うときは同じ混入を必ず疑い、grepで確認する。

## push のルール

- ローカルで動作確認（ブラウザ表示・構文チェック）を済ませた変更は、**確認を取らずに commit & push してよい**。コミットメッセージは日本語。**push後は必ず何を変えたか報告する**（無言でpushしない）。
- **以下に触れるときは必ず止まって事前確認する**:
  1. ドメイン・DNS・CNAME（DNSは**Squarespace Domains**管理・松岡さんの手作業）
  2. 個人情報・フォーム・認証
  3. 費用が発生する変更
  4. 既存ページ・データの削除
  5. 複数リポジトリへの一括変更
- Publicリポジトリ。push前にトークン・APIキーの混入をgrepで確認する。
- `main` への push = **即本番公開**（GitHub Pages）。

## ⚠ 2026-12-12 移転
このLPは https://saiyo-media.agent-best.net/service/infra/ へ移した（ハチワレさん「記事サイトがトップ、下位にLP」）。このリポジトリの index.html・404.html は転送ページ（canonical＋meta refresh＋location.replace、クエリとハッシュを引き継ぐ）。LPの編集は agentbest/saiyo-media の service/infra/index.html で行う。
