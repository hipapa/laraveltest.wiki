1.最初はmysqlのデータベース作成する。  
2.Githubからローカルリポジトリにプロジェクトをクローンする。  
3.他のプロジェクトの.envファイルをコピーするか、.env.exampleをローカルにコピーする。   
4.ファイル.envのmysqlセクションのDB_DATABASE、DB_USERNAME、DB_PASSWORDを設定する。(参照mysql中ユーザアカウントの概要)      
5.Artisanコマンドを使いマイグレーションのテーブルを生成できる。(php artisan make:migration create_tablename_table)  
6.マイグレーションのメソッドを作成する。  
7.マイグレーション実行する。アプリケーションで用意したマイグレーションを全部実行するには、migrate Artisanコマンドを使用する。(php artisan migrate)  