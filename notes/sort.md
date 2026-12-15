---
title: sort（ソート）
categories: [標準ライブラリ, アルゴリズム]
---

`vector` や配列の要素を昇順・降順に並び替える標準関数（`<algorithm>`）。

## 基本の書き方
- **昇順ソート**：`sort(v.begin(), v.end());`
- **降順ソート**：`sort(v.begin(), v.end(), greater<int>());` または型を問わない `sort(v.rbegin(), v.rend());`
- **計算量**：`O(N log N)`（`N = 10^5` 程度でも高速に動作する）
- **応用（上位 / 下位 K 個の取得）**：配列を `sort` してから先頭 `K` 個を取り出す。

## 使用例

```cpp
#include <algorithm>
#include <functional>
#include <iostream>
#include <vector>
using namespace std;

int main() {
    int n, k;
    cin >> n >> k;
    vector<int> v(n);
    for (int i = 0; i < n; i++) cin >> v[i];

    // 降順ソートして上位 K 個の合計を求める
    sort(v.rbegin(), v.rend());
    int sum = 0;
    for (int i = 0; i < k; i++) {
        sum += v[i];
    }
    cout << sum << "\n";
}
```

## 注意点
- `greater<int>()` を使う場合、配列の型が `long long` なら `greater<ll>()` に合わせる必要がある。`v.rbegin(), v.rend()` なら要素の型を問わず降順にできる。
