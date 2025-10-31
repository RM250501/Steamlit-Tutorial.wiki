  
## Streamlit チュートリアル説明資料

---
### 0. 各種インポート
---
```python
import streamlit as st
import pandas as pd
import numpy as np
```
---
### 1. テキスト表示コンポーネント
---
| ウィジェット名 | 用途　|
|----------------|------------|
| st.title() | タイトルを大きく表示 |
| st.header() | セクションの見出しを表示 |
| st.subheader() | サブセクションの見出しを表示 |
| st.markdown() | Markdown形式で自由にテキストを表示 |
| st.caption() | 補足説明や注釈などを小さい文字で表示 |
| st.text() | シンプルなテキストを表示 |
| st.write() | 文字列・数値・DataFrameなど、任意の型を自動判定して出力 |


---

#### **・st.title()**

タイトルの表示

```python
st.title("streamlit 説明資料")
```

---

####  **・st.header() / st.subheader()**

セクション見出し、小見出しの表示

```python
st.header("セクション見出し")
st.subheader("小見出し")
```

---

####  **・st.markdown()**

Markdown形式で自由に装飾
リスト・強調・リンク・引用にも対応

```python
st.markdown("""
###  Markdown例
- **太字**
- _斜体_
- [googleサイト](www.google.com)
> "想像力は知識よりも重要だ" — アルベルト・アインシュタイン
""")
```

---

####  **・st.caption()**

補足説明や注釈を小さな文字で表示

```python
st.caption("※ 個人の感想です。")
```

---

####  **・st.text() / st.write()**

テキストをそのまま表示

```python
st.text("こんにちは")
st.write("自動で型を判別")
```

---

### 2. データ表示コンポーネント

---

| ウィジェット名 | 用途 |
| --------------- | --------------- |
| st.dataframe()  | データをインタラクティブに表示 |
| st.table()      | 静的なテーブルを表示 |
| st.line_chart() | 折れ線グラフを表示 |
| st.bar_chart()  | 棒グラフを表示 |
| st.area_chart() | 面グラフを表示 |
| st.map()        | 緯度・経度データを地図上に表示 |

---

#### **・st.dataframe()**

動的なテーブルを表示

```python
df = pd.DataFrame({
    "名前": ["Alice", "Bob", "Charlie"],
    "点数": [85, 92, 78]
    })
st.dataframe(df)
```

---

#### **・st.table()**

静的なテーブルを表示

```python
st.table(df)
```

---

#### **・st.line_chart() / st.bar_chart() / st.area_chart()**

簡単にグラフを表示

```python
chart_data = pd.DataFrame(
    np.random.randn(20, 3),
    columns=["A", "B", "C"]
)

st.line_chart(chart_data)
st.bar_chart(chart_data)
st.area_chart(chart_data)
```

---

#### **・st.map()**

地図上にデータをプロット

```python
map_data = pd.DataFrame({
    "lat": [35.68, 34.69, 43.06],
    "lon": [139.69, 135.50, 141.35]
})
st.map(map_data)
```

---

### 3. 入力ウィジェット（インタラクティブコンポーネント）

---

| ウィジェット名 | 用途 |
| --------------- | -------------- |
| st.text_input() | テキストを入力 |
| st.slider()     | スライダーで数値や範囲を選択 |
| st.selectbox()  | ドロップダウンから選択 |
| st.radio()      | ラジオボタンで選択 |
| st.checkbox()   | チェックボックスで選択 |
| st.button()     | ボタンを押してアクション実行 |
| st.date_input() | 日付を選択 |

---

#### **・st.text_input()**

テキスト入力欄を表示

```python
name = st.text_input("名前を入力してください：")
st.write(f"こんにちは、{name}さん")
```

---

#### **・st.slider()**

スライダーで値を選択

```python
age = st.slider("年齢を選択してください", 0, 100, 25)
st.write(f"あなたの年齢は {age} 歳です。")
```

---

#### **・st.selectbox()**

ドロップダウンで選択肢を表示

```python
fruit = st.selectbox("好きな果物を選んでください", ["りんご", "バナナ", "オレンジ"])
st.write(f"選択した果物：{fruit}")
```

---

#### **・st.radio() / st.checkbox()**

選択肢を切り替える

```python
genre = st.radio("好きな音楽ジャンルを選んでください", ("ロック", "ポップ", "クラシック"))
st.write(f"選択したジャンル：{genre}")

agree = st.checkbox("利用規約に同意します")
if agree:
    st.write("同意ありがとうございます。")
```

---

#### **・st.button()**

ボタンでアクションを実行

```python
if st.button("挨拶する"):
    st.write("こんにちは！Streamlitへようこそ。")
```

---

### 4. レイアウトコンポーネント

---

| ウィジェット名 | 用途 |
| -------------- | ----------------- |
| st.columns()   | 複数列レイアウトを作成 |
| st.sidebar     | サイドバーにコンポーネントを配置 |
| st.expander()  | 折りたたみ可能なエリアを作成 |
| st.tabs()      | タブでコンテンツを切り替え |
| st.container() | コンテンツをまとめるコンテナを作成 |

---

#### **・st.columns()**

複数列にコンテンツを配置

```python
col1, col2, col3 = st.columns(3)
col1.write("左カラム")
col2.write("中央カラム")
col3.write("右カラム")
```

---

#### **・st.sidebar**

サイドバーに設定項目をまとめる

```python
st.sidebar.title("設定メニュー")
mode = st.sidebar.selectbox("モード選択", ["分析", "可視化", "予測"])
st.sidebar.write(f"現在のモード：{mode}")
```

---

#### **・st.expander()**

折りたたみ式の領域を作成

```python
with st.expander("詳細を見る"):
    st.write("詳細情報を表示")
```

---

#### **・st.tabs()**

タブ形式でコンテンツを切り替え

```python
tab1, tab2 = st.tabs(["グラフ", "データ"])
with tab1:
    st.line_chart(chart_data)
with tab2:
    st.dataframe(df)
```

---

### 5. ステータス表示コンポーネント

---

| ウィジェット名 | 用途 |
| ------------- | ------------- |
| st.progress() | 処理の進行状況をバーで表示 |
| st.spinner()  | 処理中のメッセージを表示 |
| st.success()  | 成功メッセージを表示 |
| st.warning()  | 警告メッセージを表示 |
| st.error()    | エラーメッセージを表示 |
| st.info()     | 情報メッセージを表示 |
| st.toast()    | 画面右上に通知を表示 |

---

#### **・st.progress()**

進行状況を表示

```python
import time
progress = st.progress(0)
for i in range(100):
    time.sleep(0.02)
    progress.progress(i + 1)
st.success("完了しました。")
```

---

#### **・st.spinner()**

処理中にスピナーを表示

```python
with st.spinner("データを読み込み中..."):
    time.sleep(2)
st.success("読み込みが完了しました。")
```

---

#### **・st.success() / st.warning() / st.error() / st.info()**

メッセージで状態を通知

```python
st.success("処理が正常に完了しました。")
st.warning("注意：入力が不足しています。")
st.error("エラーが発生しました。")
st.info("ヒント：サイドバーでモードを変更できます。")
```

---

#### **・st.toast()**

通知を表示

```python
st.toast("保存が完了しました。")
```

---

### 6. まとめ

---

コンポーネント | 主なウィジェット | 用途
-- | -- | --
テキスト表示 | st.title(), st.header(), st.subheader(), st.markdown(), st.caption(), st.text(), st.write() | タイトル・説明文・引用などテキストの表示
データ表示 | st.dataframe(), st.table(), st.line_chart(), st.bar_chart(), st.area_chart(), st.map() | データやグラフの可視化
入力ウィジェット | st.text_input(), st.slider(), st.selectbox(), st.radio(), st.checkbox(), st.button(), st.date_input() | ユーザーからの入力を受け取る
レイアウト | st.columns(), st.sidebar(), st.expander(), st.tabs(), st.container() | コンテンツの配置や構造を整える
ステータス表示 | st.progress(), st.spinner(), st.success(), st.warning(), st.error(), st.info(), st.toast() | 処理状況や通知を表示
---
###### ※サンプルコードには生成AIを利用しています。