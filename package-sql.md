# sql

- mysql入れて, チュートリアル
    
    [[Tutorial: Accessing a relational database](https://go.dev/doc/tutorial/database-access)](https://go.dev/doc/tutorial/database-access)
    
- 各処理については, 下記のAccessing databasesのところで載っている
    
    [[Documentation](https://go.dev/doc/)](https://go.dev/doc/)
    
    - database/sql パッケージ
        - DBの管理を簡素化するもの
        - コネクションプールを表すDBハンドル(sql.DB)を扱うことで, 
        他のAPIでやるような[DBへのコネクション開・処理・コネクション閉などの作業]を
        Goコードで表現できる.
        - コード内で途中に取得した行などの資源以外は最後にcloseを呼ぶことで全て解放される
        - sql.DBでdriverへのアクセスを抽象化した存在
    - DB driver
        - DBとGoのコードの間でリクエスト(DSNとか)とレスポンスを翻訳してくれるもの, ソフト, パッケージ
        - 使用するDBMSに適したdriverを選ぶ
        - インポート
            - 最も良いのは, エイリアスで“_”にしておくこと
            - database/sql パッケージのinit()でdiriverの登録だけされる
            - 自分のコード内ではdriverのAPIを使う代わりに, database/sqlの関数を使う
            - コードが疎結合になる.
            他のDBMSを使うことになっても, driverのAPIをコード内で使っていないから変更が容易.
            
            ```go
            import _ "github.com/go-sql-driver/mysql"
            import "database/sql"
            ```
            
    - DSN (****Data Source Name****)
        - プログラム側が操作対象のデータベースを指定するための識別名
        - DNSの文字列はdriverの機能を使わないとすると(疎結合のため), 
        自分で作成するけど, その時にSQLインジェクションを気にすべきかは謎
        - userやpassをコードにそのまま載せるのはよくないので別のAPIとか経由
        チュートリアルコードではよくあるとされる環境変数から取得方法
        (この時にSQLインジェクションを気にすべきかは謎)
    - Open() → DSNの検証など
    Ping() → コネクションの確認
    - クエリ
        - 返り情報(行)を求めるならQueryメソッド, ないならExecuteメソッド
        - 返り情報が一つならQueryRowメソッド, 効率が良いらしい
        存在しない可能性の行に問い合わせる時はNULL系変数で受け取り, Validフィールドで存在を確認できる
        - 返り情報を結果セットと言うらしく, 複数結果セットを受けることも可能
        - 繰り返し使うSQLステートメントがあればdb.Prepare()を使う, SQLインジェクションにも有効
    - Scanメソッド
        - DBの情報を適切な型に変換して渡してくれる
    - キャンセル処理が必要な時にコンテキストを使う
    - トラザクションでTx系使う
- その他参考
    
    [[Go database/sql の操作ガイドあったんかい](https://sourjp.github.io/posts/go-db/)](https://sourjp.github.io/posts/go-db/)
    

# sqlx

[[Illustrated Guide to SQLX](https://jmoiron.github.io/sqlx/)](https://jmoiron.github.io/sqlx/)

sqlからの拡張機能まとめ

- Query, **QueryRow**
    - **`sqlx.Rows`, `sqlx.Row`を返す**
    - StructScan()で値を受け取る変数を構造体ごと渡せる

## NOTE

- トランザクションは複数の命令を一貫して実行した時に使う処理の名前
複数のアクセスがデータベースに起きた時にどうなるのか、どう対処するのかは謎
→ACID特性のうちの独立性があるので大丈夫と思う
- データベース
    - `INDEX / KEY`
        - 設定しておくと検索時高速になる
        - 設定した分のデータベースができるなどのオーバーヘッドあり
        
        [[Indexing](https://dataschool.com/sql-optimization/how-indexing-works/)](https://dataschool.com/sql-optimization/how-indexing-works/)
        
    - 外部キー制約はデータ整合性とかから
    - `CONSTRAINTS 制約名 制約内容`
    - `UNIQUE`, 複数で設定すればその組み合わせの重複禁止する
    
    [[SQLの制約の種類とその指定方法 - Qiita](https://qiita.com/Uejun/items/de02b78adbc54868d40d)](https://qiita.com/Uejun/items/de02b78adbc54868d40d)