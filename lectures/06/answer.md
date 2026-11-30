# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：   
モデルに見えているツール: 4 個  
[search_glossary]  
[get_lecture_summary]  
[make_quiz]  
[search_materials]  
 モデルに見えているツール: 1 個  
[glossary_search_glossary]
- STEP 2 の [tool call]：  
[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：  
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：  
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：  
(1) mcp_server.py に server.tool()(tools.make_quiz) を追加。  
(2) tools.py の関数 make_quiz() に、以下の例外処理を追加。  
    if lecture < 1 or lecture > 13:  
        return f"エラー: 講義の回数は1から13の間で指定してください。（入力された値: {lecture}）"  
(3) tools.py の関数 make_quiz() の例外処理を以下のように変更。  
    if lecture < 1 or lecture > 13:  
        raise  ValueError(f"講義の回数は1から13の間で指定してください。（入力された値: {lecture}）")  
(4) uv run python -m app.mcp_agent --list-tools により make_quiz() が追加されたことを確認。  
(5) 範囲外となる講義回数のクイズを作るように依頼  
uv run python -m app.mcp_agent --trace "第99回のクイズを作って"  
(6) テスト uv run pytest -q  
- 結果：  
テストがすべて通ることを確認した。  
    - 存在しない回に対するエラー処理は行われない。つまり、例外処理のリターンは発生しない。docstringに以下の記述をしており、存在しない回に対する抑制が行われるため。  
        ```python
        Args:  
            lecture: 講義の回数。1 以上 13 以下の整数を指定する。  
                     0を含む範囲外の整数や実数値を指定する場合は、  
                     この関数を呼び出さずにユーザーへ範囲外である旨を伝えること。
        ```
    - docstringから上記の記述を削除すると、存在しない回に対して、例外処理のリターンが発生する。  
      `[tool return] glossary_make_quiz -> エラー: 講義の回数は1から13の間で指定してください。（入力された値: 99）…`  
    - 同様に ValueError も処理される。  
      `[tool error]  glossary_make_quiz -> Error executing tool make_quiz`  
      `ValueError`発生時は、`ValueError`が発生したコード箇所の記述もダンプされる。
- 気づき・疑問： 宿題の内容の理解やコードの実装、結果の考察よりもむしろ、私にとってはWYSIWYGでないMD記述の方が遥かに難易度が高いことを知りました。
