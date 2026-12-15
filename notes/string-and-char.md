---
title: string と char（文字列・文字）
categories: [配列・文字列]
---

文字列型 `string` と 1文字型 `char` の基本操作と使い分け。

## 基本の書き方
- **読み込み**：`string s; cin >> s;` で空白・改行区切りの文字列を読み込む（空白込みの1行なら `getline(cin, s)`）。
- **長さの取得**：`s.size()` または `s.length()`。
- **1文字の比較**：`s[i]` は `char` 型なので、ダブルクォート `"o"` ではなく**シングルクォート `'o'`** で比べる。

## 使用例

```cpp
#include <algorithm>
#include <iostream>
#include <string>
using namespace std;

int main() {
    string s;
    cin >> s;

    int n = s.size(); // size_t の罠を避けるため int で受ける
    int ok = 0;
    for (int i = 0; i < n; i++) {
        if (s[i] == 'o') ok++;
    }

    // 標準関数 count を使う場合
    int ok2 = count(s.begin(), s.end(), 'o');
    cout << ok << " " << ok2 << "\n";
}
```

## 注意点
- `s.size()` や `s.length()` は符号なし整数（`size_t`）を返すため、`s.size() - 10` のような引き算で負にならず巨大な正の数にアンダーフローする。最初に `int n = s.size();` と受け取ると安全。
