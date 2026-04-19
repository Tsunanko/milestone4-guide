# CPP Modules

---

## このセクションは何？

**42 の CPP Modules (cpp00 〜 cpp04) の全解説** です。

C 言語の経験者が **C++ を最短で理解する** ために、
各 exercise について仕様・実行例・コード解説・ディフェンス対策を
統一フォーマットで掲載しています。

---

## 5 つのモジュール

| モジュール | テーマ | 難度 | exercise 数 |
|:---|:---|:---:|:---:|
| [**cpp00**](cpp00/index.md) | 名前空間・クラス・基本 I/O | ★★ | 3 |
| [**cpp01**](cpp01/index.md) | 参照・ポインタ・new/delete | ★★★ | 7 |
| [**cpp02**](cpp02/index.md) | 演算子オーバーロード・OCF | ★★★ | 4 |
| [**cpp03**](cpp03/index.md) | 継承・ダイヤモンド問題 | ★★★ | 4 |
| [**cpp04**](cpp04/index.md) | 多態性・抽象クラス・インターフェース | ★★★★ | 4 |

---

## 共通ルール

全モジュール共通で以下の制約があります。

- コンパイル: `c++ -Wall -Wextra -Werror -std=c++98`
- `using namespace std;` は **禁止**
- `printf` / `malloc` / `free` は **使用禁止**
- ヘッダに関数実装を書かない（テンプレートを除く）
- `friend` キーワードは禁止
- STL コンテナ（`vector`, `map` 等）は cpp08 以降のみ解禁

---

## 学習の順番

**初めての方は cpp00 から順に進むのが鉄則** です。
各モジュールは前のモジュールの知識を前提にしています。

```
cpp00 (基礎)
  ↓
cpp01 (メモリ管理)
  ↓
cpp02 (OCF・演算子)
  ↓
cpp03 (継承)
  ↓
cpp04 (多態性)
```

---

## ディフェンス対策

各モジュールには **評価対策ページ** があります。

- [cpp00 eval](cpp00/eval.md) — 基本 I/O、クラス、static
- [cpp01 eval](cpp01/eval.md) — new/delete、参照、ファイル I/O
- [cpp02 eval](cpp02/eval.md) — OCF、演算子オーバーロード
- [cpp03 eval](cpp03/eval.md) — 継承、ダイヤモンド問題
- [cpp04 eval](cpp04/eval.md) — 多態性、抽象クラス

---

次は [cpp00 から始めましょう](cpp00/index.md)。
