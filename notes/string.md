---
title: string
categories: [配列・文字列]
---

可変長の文字列を扱う型（`<string>`）。1文字ずつ取り出すと `char` 型になる。

## 宣言・初期化
- `string s;` : 空の文字列を作る
- `string s = "abc";` : 文字列リテラルで初期化する
- `string s(n, 'a');` : `'a'` を `n` 個並べた文字列を作る
- `vector<string> grid(h);` : `h` 行の文字列配列（2次元グリッドなど）を作る

## よく使うメソッド・操作
- `s[i]` : `i` 番目の文字（`char` 型）にアクセスする
- `s.size()` / `s.length()` : 文字数を返す（同じ機能）
- `s.empty()` : 空文字列なら `true` を返す
- `s.push_back(c)` : 末尾に1文字 `c` を追加する（`s += c` も可）
- `s.pop_back()` : 末尾の1文字を削除する
- `s.front()` / `s.back()` : 先頭 / 末尾の1文字を返す
- `s.substr(pos, len)` : `pos` 番目から長さ `len` の部分文字列を返す（`len` 省略で末尾まで）
- `s.find(t)` : 部分文字列 `t` が最初に現れる位置を返す（見つからなければ `string::npos`）
- `s + t` : 2つの文字列を連結する
- `s.begin()` / `s.end()` : 先頭 / 末尾の次を指すイテレータ（`sort` や `count` に渡す）

## 使用例

```cpp
// 文字列を読み込んで 1 文字ずつ調べる
string s;
cin >> s;
int n = s.size();
int ok = 0;
for (int i = 0; i < n; i++) {
    if (s[i] == 'o') ok++; // char との比較はシングルクォート
}

// 1文字ずつ追加して新しい文字列を作る
string t;
for (int i = 0; i < n; i++) {
    if (s[i] != ' ') t.push_back(s[i]);
}

// 部分文字列の切り出し
string head = s.substr(0, 3); // 先頭 3 文字
string tail = s.substr(3);    // 3 番目から末尾まで

// 部分文字列の検索
if (s.find("abc") != string::npos) {
    cout << "Found\n";
}

// 文字列同士の連結・比較
string full = head + "-" + tail;
if (full == "abc-def") {
    cout << "Match\n";
}
```

## 注意点
- 1文字 `s[i]` は `char` 型のため、`"o"`（文字列）ではなく **`'o'`（シングルクォート）** で比較する。
- `s.size()` は符号なし整数（`size_t`）を返すため、`s.size() - 10` のような引き算でアンダーフローを起こしやすい。最初に `int n = s.size();` で受けておくと安全。
