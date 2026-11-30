# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
agent
```
モデルに見えているツール: 4 個

[search_materials]
  第1〜3回の本講義資料を検索し、関連ページの本文・タイトル・ページ番号を返す。
  
  queryに調べたい内容を指定する。
  引数: {"query": {"type": "string"}}

[search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
  
  AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  引数: {"query": {"type": "string"}}

[get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。
  
  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"type": "integer"}}

[make_quiz]
  指定した回の用語から 1つを選び、確認問題と答えを返す。
  
  「第2回の確認問題を出して」のように、復習問題の出題が必要なときに使う。
  その回に含まれる用語がなければ、分かりやすいメッセージを返す。
  引数: {"lecture": {"type": "integer"}}
```

mcp_agent

```
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
モデルに見えているツール: 3 個

[glossary_search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
  
  AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  引数: {"query": {"title": "Query", "type": "string"}}

[glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。
  
  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}

[glossary_make_quiz]
  指定した回の用語から 1つを選び、確認問題と答えを返す。
  
  「第2回の確認問題を出して」のように、復習問題の出題が必要なときに使う。
  その回に含まれる用語がなければ、分かりやすいメッセージを返す。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}
```

- STEP 2 の [tool call]：
`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：
`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
`aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})`
- 気づき・疑問：
stdioをMCPとして使えるというのが逆に興味深かった。Unix系のパイプ的な役割も果たせるかもしれない

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：Claude CodeのMCP追加方法を調査
- 結果：

### 調査方法

以下のURLを参照(accessed 2026-11-30)。

https://code.claude.com/docs/ja/mcp

### 追加方法

URLの場合

`claude mcp add --transport http --scope project aws https://knowledge-mcp.global.api.aws`

stdioの場合
```
claude mcp add --transport stdio --scope project glossary \
  -- uv run python -m app.mcp_server
```

### 確認方法

claude code起動下で/mcp

### 保管場所

今回はprojectスコープなので当該ディレクトリに`.mcp.json`が作られた。以下のような内容だった。

```
{
  "mcpServers": {
    "aws": {
      "type": "http",
      "url": "https://knowledge-mcp.global.api.aws"
    },
    "glossary": {
      "type": "stdio",
      "command": "uv",
      "args": [
        "run",
        "python",
        "-m",
        "app.mcp_server"
      ],
      "env": {}
    }
  }
}
```

- 気づき・疑問：

演習の`mcp_agent.py`と基本的に同じ構造だが、より安全に呼び出せるように格納されているように見える。
