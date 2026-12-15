---
title: count
categories: [標準ライブラリ]
---

`vector` や `string` の範囲内に、指定した値がいくつ含まれているかを数える標準関数（`<algorithm>`）。計算量は `O(N)`。

## よく使う書き方
- `count(v.begin(), v.end(), val)` : `vector` の中で `val` と等しい要素の個数を数える
- `count(s.begin(), s.end(), 'c')` : `string` の中で文字 `'c'` が何回現れるか数える
- `count(v.begin(), v.begin() + k, val)` : 先頭 `k` 個の範囲だけを数える

## 使用例

```cpp
// string の中から 'o' の個数を数える
string s = "oxoxoo";
int o_cnt = count(s.begin(), s.end(), 'o'); // 4

// 空白を除いた文字数を数える（int で受け取ると安全）
int n = s.size();
int non_space = n - count(s.begin(), s.end(), ' ');

// vector の中から 1 の個数を数える
vector<int> v = {1, 2, 1, 3, 1};
int ones = count(v.begin(), v.end(), 1); // 3

// 先頭 3 要素の中だけから 1 を数える
int head_ones = count(v.begin(), v.begin() + 3, 1); // 2
```

## 注意点
- `using namespace std;` 環境では変数名に `count` を使うと標準関数 `std::count` と衝突してコンパイルエラーになることがあるため、変数名には `cnt` や `ans` を使う。
- `string` から1文字を数えるときは、第3引数に `"o"` ではなく **`'o'`（シングルクォート）** を渡す。
- 計算量は `O(N)` のため、ループの中で毎回 `count` を呼ぶと全体で `O(N^2)` になる点に注意する。
