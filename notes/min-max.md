---
title: min / max
categories: [標準ライブラリ]
---

複数の値から最小値・最大値を求める標準関数（`<algorithm>`）。

## よく使う書き方
- `min(a, b)` / `max(a, b)` : 2つの値の小さい方 / 大きい方を返す
- `min({a, b, c})` / `max({a, b, c})` : `{}` で囲んで3つ以上の値から最小 / 最大を返す
- `max<ll>(a, b)` : 型を明示して比較する（異なる整数型を比べるときなど）
- `*min_element(v.begin(), v.end())` / `*max_element(v.begin(), v.end())` : `vector` 全体の最小値 / 最大値を取得する

## 使用例

```cpp
// 2つの値の比較
int a = 10, b = 25;
cout << max(a, b) << " " << min(a, b) << "\n"; // 25 10

// 3つ以上の値を同時に比較
int mx3 = max({a, b, 15});
int mn3 = min({a, b, 15});

// ループで最大値・最小値を更新し続ける
int mx = -1000000000;
int mn = 1000000000;
for (int x : v) {
    mx = max(mx, x);
    mn = min(mn, x);
}

// 異なる型（int と long long）を比較する場合は型を揃える
using ll = long long;
ll big = 1000000000000LL;
int small = 5;
ll ans = max<ll>(big, small);

// vector の最大値・最小値を直接取得する
int v_max = *max_element(v.begin(), v.end());
int v_min = *min_element(v.begin(), v.end());
```

## 注意点
- `min(a, b)` / `max(a, b)` は **`a` と `b` の型を揃える必要がある**（`int` と `long long` や `int` と `size_t` を混ぜるとコンパイルエラーになる）。片方をキャストするか `max<ll>(a, b)` のように型を明示する。
- `using namespace std;` 環境では変数名に `min` / `max` を使うと標準関数と衝突するため、`mn` / `mx` などの名前を使う。
- `*min_element` / `*max_element` は空の `vector` に使うと未定義動作になるため注意する。
