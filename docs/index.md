# 42 Tokyo Milestone 4 Guide

!!! info "このサイトについて"
    42 Tokyo **マイルストーン 4** の全課題を一箇所で学べる解説サイトです。
    C 経験者が **C++・レイキャスティング・TCP/IP** を最短で理解できるように、
    **仕様・実行例・コード解説・ディフェンス対策** を統一フォーマットで掲載しています。

---

## 各プロジェクトへ

<div class="grid cards" markdown>

-   :material-language-cpp: **[CPP Modules](cpp/index.md)**

    ---

    C++ の基礎 5 モジュール (cpp00〜cpp04)
    クラス、継承、多態性、演算子オーバーロード等

-   :material-cube-outline: **[cub3D](cub3d/index.md)**

    ---

    レイキャスティングによる 3D 迷路レンダラー
    miniLibX、`.cub` ファイル解析、テクスチャ描画

-   :material-lan: **[NetPractice](netpractice/index.md)**

    ---

    TCP/IP 基礎演習 (Level 1〜10)
    サブネットマスク、ルーティング、IP アドレス設計

-   :material-school: **[Exam](exam/index.md)**

    ---

    コーディング試験対策 (Exam05 等)
    制限時間内で解くトレーニング

</div>

---

## 読み方のおすすめ

=== "初めての方"

    1. **[ディフェンスの流れ](intro/defense-flow.md)** — 評価の仕組みを理解 (10分)
    2. **[C→C++入門](intro/c-vs-cpp.md)** — C と C++ の違い (15分)
    3. 興味のあるプロジェクトへ（CPP は cpp00 から順に）

=== "ディフェンス直前"

    - 各プロジェクトの **評価対策ページ** を確認
        - [cpp00 eval](cpp/cpp00/eval.md) / [cpp01 eval](cpp/cpp01/eval.md) / ...
    - **[提出前チェック](reference/submit-check.md)** で最終確認
    - **[ディフェンスの流れ](intro/defense-flow.md)** で流れを確認

=== "復習したい"

    - **[用語集](reference/glossary.md)** — C++ 用語を C ベースで説明
    - 右上の 🔍 検索は日本語対応

---

## マイルストーン 4 課題一覧

| プロジェクト | 難度 | 締切 (Pace24) | 状況 |
|:---|:---:|:---:|:---:|
| [CPP Module 00](cpp/cpp00/index.md) | ★★ | 2026-03-02 ⏰ | ✅ ガイド完備 |
| [CPP Module 01](cpp/cpp01/index.md) | ★★★ | 2026-05-01 | ✅ ガイド完備 |
| [CPP Module 02](cpp/cpp02/index.md) | ★★★ | 2026-05-01 | ✅ ガイド完備 |
| [CPP Module 03](cpp/cpp03/index.md) | ★★★ | 2026-05-01 | ✅ ガイド完備 |
| [CPP Module 04](cpp/cpp04/index.md) | ★★★★ | 2026-05-01 | ✅ ガイド完備 |
| [cub3D](cub3d/index.md) | ★★★★★ | — | 🚧 作成中 |
| [NetPractice](netpractice/index.md) | ★★★ | — | 🚧 予定 |
| [Exam](exam/index.md) | ★★★ | — | 🚧 予定 |

---

## 各プロジェクトページの統一フォーマット

すべての exercise / レベルページは以下の構成で統一されています。

| # | セクション | 目的 |
|:---:|---|---|
| — | このプログラムは何？ | 平易な言葉で概要 |
| 1 | このexerciseで学ぶこと | 学習ポイント |
| 2 | 新しい概念の解説 | 「〇〇って何？」で 1 つずつ |
| 3 | 課題仕様 | 表形式 |
| 4 | 実行例 | 実機の出力 |
| 5 | C との比較 | 並列タブで差分を見る |
| 6 | コード解説 | 1 行 1 行の注釈付き |
| 7 | 評価シートの確認項目 | 原文引用付き |
| 8 | テストチェックリスト | 評価観点を網羅 |
| 9 | ディフェンスで聞かれること | Q&A 表 |
| 10 | よくあるミス | 警告ボックス |
| 11 | 次のページへ | リンク |

詳しくは [ガイド作成基準](https://github.com/) を参照（リポジトリ内 `GUIDE_STANDARDS.md`）。

---

!!! tip "提出物との分離"
    このガイドサイトのソースは `milestone4-guide/` にあります。
    各課題の提出は vogsphere に個別に push するため、
    **提出物にはガイドのコンテンツは一切混入しません**。
