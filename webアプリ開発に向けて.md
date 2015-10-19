##・環境メモ(10/15)  
まっさらなubuntu 14.04LTSに対して  
apache2  
vim(入ってねーのかよ)  
ドキュメントルートは/www/html  
ポート開放とか忘れがちだった(ufwで設定できる)  
apache2.conf内のドキュメントルート(公開ディレクトリ)についての記述は  
とりあえずallow from allにした（そのうち学内と自宅からのアクセスに制限する） 
ポート開放を忘れてて入れなかったりしたので、その点確認しておく  
現在は指定IPを打てばapacheのデフォルトページが出力される  

##・初めてのdjango(10/19)  
`pip install Django==1.8.5`から始まるdjango  
`django-admin.py startproject mysite(プロジェクト名)`でプロジェクトを立ち上げる  
サーバーを立ち上げるには`python manage.py runserver`  
上記のコマンドが実行できない場合は大方フォルダの実行権限周りが怪しい  
本番環境については→[Apache と mod_wsgi 環境で Django を使う方法](http://django-docs-ja.readthedocs.org/en/latest/howto/deployment/wsgi/modwsgi.html)  



