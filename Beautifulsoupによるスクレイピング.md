# モジュールのインストール
割愛
# requestsモジュールによるhtml読み込み

```python
req = requests.get(url, params=sach, timeout=15)
```

paramasにはurlのパラメータをdict形式で格納する。
urlのパラメータとは、指定した条件のページを表示するためのもので、例えば複数ページ存在するurlの場合、パラメータpに表示したいページ数を格納するなど、、
timeoutはよくわかっていません。
# html読み込み
```python
soup = bs4.BeautifulSoup(req.content, 'html.parser')
```
- 第一引数にはインスタンス化したリクエストモジュールを格納する。
その他にも、ディレクトリに保管したローカルのhtmlを読み込んだりもできる。デバッグで何度もhtmlをサーバーから読み込むことは、サーバー側の負荷増加につながるので、ローカルにhtmlを落として実行するのが良いかも。
その場合、ローカルhtmlをopen関数で読み込んで、そのインスタンスを渡す。

- 以下のコードでカンパリのサイトを読み込みに行ったら以下のエラーが出た。

```python
soup = bs4.BeautifulSoup(req, 'html.parser')
```

```cmd : result
TypeError: object of type 'Response' has no len()
```

[こちらのQ&A](https://teratail.com/questions/177485)によると
> Response オブジェクトではなく、応答内容を持つバイト列 Response.content を BeautifulSoup のコンストラクタにわたす。
とのこと。

# CSSセレクタによる特定要素の取り出し
cssセレクタとは、div や　h２などのタグのこと（だと思ってる）。
chromeの検証機能で、取り出したい部分のhtmlセレクターをコピーして、構造を把握する。

```python
posts = soup.select(".fishingpost-child-box")
```

引数の書式はいろいろあるので、必要に応じて調べる。うまく指定できると効率的にスクレイピングできる。
以下、ケーススタディ

## セレクタ内の要素にもう一度セレクタをかけたいとき
- 例えば、ページにコンテンツブロックが複数存在し、かつそのコンテンツブロック上に抜き出したい情報が複数存在する場合、親のコンテンツブロックを選択して、その中の要素を指定したくなると思う。その場合は、以下のようにすると良い。
- 最初にインスタンス化したpostsは、複数のセレクタがlistで入っているので気を付ける。リストに大してスクレイピングはできないので、リストの一要素にスクレイピングを行う。
- select_oneとすると、１ダグのみ取り出せる。その場合、.string等のプロパティを指定して、タグの情報を抜き出せる。

```python
posts = soup.select(".fishingpost-child-box")
title = posts[0].select_one(".title").string
```
