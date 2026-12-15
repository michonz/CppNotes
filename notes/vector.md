---
title: vector
categories: [配列・文字列]
---

サイズを動的に変更できる可変長配列（`<vector>`）。C言語の固定長配列より安全性が高く、標準関数とも組み合わせやすい。

## 宣言・初期化
- `vector<int> v;` : 空の配列を作る
- `vector<int> v(n);` : 長さ `n`、初期値 `0` で作る
- `vector<int> v(n, x);` : 長さ `n`、初期値 `x` で作る
- `vector<int> v = {1, 2, 3};` : 初期値を並べて作る
- `vector<vector<int>> g(h, vector<int>(w, 0));` : `h × w` の2次元配列を作る

## よく使うメソッド・操作
- `v[i]` : `i` 番目の要素にアクセスする（`0` 〜 `v.size() - 1`）
- `v.size()` : 要素数を返す
- `v.empty()` : 空なら `true`、要素があれば `false` を返す
- `v.push_back(x)` : 末尾に要素 `x` を追加する
- `v.pop_back()` : 末尾の要素を削除する
- `v.front()` / `v.back()` : 先頭 / 末尾の要素を返す
- `v.clear()` : すべての要素を削除して空にする
- `v.resize(n)` : 長さを `n` に変更する（増えた分は `0` で埋まる）
- `v.begin()` / `v.end()` : 先頭 / 末尾の次を指すイテレータ（`sort` や `count` に渡す）

## 使用例

```cpp
// 長さ n の配列を読み込む
int n;
cin >> n;
vector<int> v(n);
for (int i = 0; i < n; i++) cin >> v[i];

// 末尾への追加・削除
v.push_back(100);
if (!v.empty()) {
    v.pop_back();
}

// 後ろから詰めて逆順で受け取る
vector<int> rev(n);
for (int i = n - 1; i >= 0; i--) {
    cin >> rev[i];
}

// 空白区切りで出力（最後の要素だけ改行）
int len = v.size();
for (int i = 0; i < len; i++) {
    cout << v[i] << " \n"[i == len - 1];
}

// 2次元配列（h 行 w 列）の読み込み
int h, w;
cin >> h >> w;
vector<vector<int>> grid(h, vector<int>(w));
for (int i = 0; i < h; i++) {
    for (int j = 0; j < w; j++) {
        cin >> grid[i][j];
    }
}
```

## 注意点
- 範囲外アクセス（`v[n]` や `v[-1]`）や、空の `vector` に対する `pop_back()` / `front()` / `back()` は未定義動作（RE など）になる。
- `v.size()` は符号なし整数（`size_t`）を返すため、引き算や逆順ループに使うときは最初に `int n = v.size();` で受けると安全。
