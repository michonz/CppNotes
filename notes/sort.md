---
title: sort
categories: [標準ライブラリ, アルゴリズム]
---

`vector` や `string` などの要素を昇順・降順に並び替える標準関数（`<algorithm>`、降順の `greater` は `<functional>`）。計算量は `O(N log N)`。

## よく使う書き方
- `sort(v.begin(), v.end());` : 昇順（小さい順）に並び替える
- `sort(v.rbegin(), v.rend());` : 降順（大きい順）に並び替える（要素の型を問わない）
- `sort(v.begin(), v.end(), greater<int>());` : 降順に並び替える（型を指定する書き方）
- `sort(s.begin(), s.end());` : 文字列 `string` の文字を辞書順（文字コード順）に並び替える
- `sort(v.begin(), v.begin() + k);` : 先頭から `k` 個だけ並び替える

## 使用例

```cpp
// 昇順ソート
vector<int> v = {3, 1, 4, 1, 5};
sort(v.begin(), v.end()); // {1, 1, 3, 4, 5}

// 降順ソートして上位 K 個の合計を求める
int n, k;
cin >> n >> k;
vector<int> score(n);
for (int i = 0; i < n; i++) cin >> score[i];

sort(score.rbegin(), score.rend());
int top_sum = 0;
for (int i = 0; i < k; i++) {
    top_sum += score[i];
}

// 文字列を昇順ソートして最小の文字列を作る
string s = "dcba";
sort(s.begin(), s.end()); // "abcd"

// ペアや 2次元配列も先頭要素基準でソートできる
vector<pair<int, int>> p = {{2, 5}, {1, 9}, {2, 1}};
sort(p.begin(), p.end()); // {1, 9}, {2, 1}, {2, 5}
```

## 注意点
- `greater<int>()` を使う場合、配列の要素型が `long long` なら `greater<ll>()` に合わせる必要がある。`v.rbegin(), v.rend()` を使えば型を意識せずに降順ソートできる。
- 計算量は `O(N log N)` なので、`N = 10^5` 〜 `10^6` 程度でも高速に動作する。
