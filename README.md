# ariadne-whitepaper

Official Technical Whitepaper for **Ariadne** — Living Knowledge Ecosystem & Explainable GraphRAG (v23.0 Public Release).

## 📖 読む・ダウンロードする（どちらも無料）

- **Zenn Book（全12チャプター・ブラウザ閲覧）**: https://zenn.dev/ariadne_rag/books/ariadne-whitepaper-v23
- **PDF 正本（GitHub Releases / `whitepaper-v23.0`）**: https://github.com/katu0302/ariadne-whitepaper/releases/tag/whitepaper-v23.0

## 🎬 公式デモ動画・解説記事 3部作

| シリーズ | テーマ | YouTube | Zenn / note |
| :--- | :--- | :--- | :--- |
| **第1弾** | 時間軸 GraphRAG ─「消さない・混ざらない・説明できる」非破壊世代管理 | https://youtu.be/L4IrIJnxr-0 | [Zenn 一覧](https://zenn.dev/ariadne_rag) / [note 一覧](https://note.com/ariadne_rag) |
| **第2弾** | 夜間18タスク監査（Night Crawler）× 朝刊承認（HITL）の二層設計 | https://youtu.be/dIQCuhlLcz8 | [Zenn](https://zenn.dev/ariadne_rag/articles/afd7ee4366ff5b) / [note](https://note.com/ariadne_rag/n/n4440b6ffa176) |
| **第3弾（完結編）** | プロンプト任せ卒業 ─ ゼロトラスト三層物理遮断 × ローカル完全解析 | https://youtu.be/461FbNrsXj0 | [Zenn](https://zenn.dev/ariadne_rag/articles/1967ad60db646e) / [note](https://note.com/ariadne_rag/n/n00621a4035e5) |

## リポジトリ構成

- `books/ariadne-whitepaper-v23/`: Zenn Book 連携用ソース（`config.yaml`, `cover.png`, `00-prologue.md` 〜 `11-comparison-appendix.md`）
```[cite: 7, 20, 45]

---

## 2. 第3弾の残り後片付け（チェックリスト項目 9）

本体リポジトリ `C:\PycharmProjects\ariadne-rag` 側で、撮影用の残骸が残っていないかだけ確認して片付けます（先ほどのコミット `deef423` でコード／`.gitignore` 側は整理済みのため、作業ディレクトリの確認が中心です）。

```powershell
cd C:\PycharmProjects\ariadne-rag

# 残存確認（テスト成果物・demo_clip3 等）
Get-ChildItem "harvest_staging\agent_outputs" -ErrorAction SilentlyContinue
Test-Path "demo_clip3"

# もし残っていれば削除（必要に応じて実行）
# Remove-Item "demo_clip3" -Recurse -Force -ErrorAction SilentlyContinue
git status
