---
title: min / max / count（よく使う標準関数）
categories: [標準ライブラリ]
---

`<algorithm>` に含まれる、よく使う標準関数（`min`, `max`, `count`）の使い方。

## 基本の書き方
- **`max(a, b)` / `min(a, b)`**：2つの値の大きい方・小さい方を返す。3つ以上比べる場合は `max({a, b, c})` と `{}` で囲む。
- **`count(begin, end, val)`**：`string` や `vector` の中で、指定した値 `val` に一致する要素の個数を数える。

## 使用例

```cpp
#include <algorithm>
#include <iostream>
#include <string>
#include <vector>
using namespace std;

int main() {
    int a = 10, b = 25;
    cout << max(a, b) << " " << min(a, b) << "\n";

    string s = "oxoxoo";
    cout << count(s.begin(), s.end(), 'o') << "\n"; // 4

    vector<int> v = {1, 2, 1, 3, 1};
    cout << count(v.begin(), v.end(), 1) << "\n"; // 3
}
```

## 注意点
- `max(a, b)` や `min(a, b)` は `a` と `b` の型を揃える必要がある（`int` と `long long` を混ぜるとコンパイルエラーになる）。片方をキャストするか、`max<ll>(a, b)` のように型を明示する。
- `using namespace std;` 環境では変数名に `count`、`min`、`max` を使うと標準関数と衝突するため、`cnt`, `mn`, `mx` などを使う。
