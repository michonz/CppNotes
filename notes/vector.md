---
title: vector（配列）
categories: [配列・文字列]
---

可変長配列 `vector` の基本操作と、C言語の固定長配列に対する利点。

## 基本の書き方
- **宣言と長さ指定**：`vector<int> v(n);` で長さ `n`（初期値 `0`）の配列を作れる。
- **添字アクセス**：`0` 〜 `n - 1` の `0-indexed`。`cin >> v[i];` で直接読み込める。
- **C配列との比較**：C言語の配列（`int a[105];`）より、実行時のサイズ調整・安全性（スタック溢れ防止）・標準関数（`sort`, `count` など）との相性で優れるため基本は `vector` を使う。

## 使用例

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> v(n);

    // 後ろから詰めて逆順で保持する例
    for (int i = n - 1; i >= 0; i--) {
        cin >> v[i];
    }

    for (int i = 0; i < n; i++) {
        cout << v[i] << " \n"[i == n - 1];
    }
}
```

## 注意点
- 範囲外アクセス（`v[n]` や `v[-1]`）は未定義動作になるため、ループ条件や添字の範囲に注意する。
- `v.size()` は符号なし整数（`size_t`）を返すため、`int n = v.size();` で受けてから計算に使うと安全。
