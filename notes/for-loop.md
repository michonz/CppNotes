---
title: for ループと集計・最大最小
categories: [制御構文, アルゴリズム]
---

`for` ループを使った `N` 回の繰り返し処理と、合計・個数・最大最小・連続回数の集計パターン。

## 基本の型
- **合計・個数カウント**：合計や個数を入れる変数（`sum`, `cnt`, `ans`）は、ループの前に必ず `= 0` で初期化する。
- **最大値・最小値の初期値**：マイナスの値が来ることもあるので `0` で初期化しない。制約より余裕を持った値（`-1e9` / `1e9` など）か、1個目の要素で初期化する。
- **連続回数のカウント**：`cnt` で今の連続数を数え、途切れたら `cnt = 0;` にリセットし、毎回 `mx` を更新する。

## 使用例

```cpp
#include <algorithm>
#include <iostream>
#include <vector>
using namespace std;

int main() {
    int n;
    cin >> n;
    vector<int> a(n);
    for (int i = 0; i < n; i++) cin >> a[i];

    int sum = 0;
    int mx = -1000000000;
    int mn = 1000000000;
    for (int i = 0; i < n; i++) {
        sum += a[i];
        mx = max(mx, a[i]);
        mn = min(mn, a[i]);
    }

    // 連続する 'o' の最大個数を数える
    string s;
    cin >> s;
    int cnt = 0, streak = 0;
    for (int i = 0; i < (int)s.size(); i++) {
        if (s[i] == 'o') {
            cnt++;
            streak = max(streak, cnt);
        } else {
            cnt = 0;
        }
    }
}
```

## 注意点
- ローカル変数を未初期化のまま使うとゴミの値が入るため、集計用変数は必ず宣言と同時に初期化する。
- 1個だけでも条件を満たす連続区間があれば長さ `1` として数える。
