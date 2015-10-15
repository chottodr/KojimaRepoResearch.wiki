##・環境メモ(10/15)  
まっさらなubuntu 14.04LTSに対して  
apache2  
vim(入ってねーのかよ)  
ドキュメントルートは/www/html  
ポート開放とか忘れがちだった(ufwで設定できる)  
apache2.conf内のドキュメントルート(公開ディレクトリ)についての記述は  
とりあえずallow from allにした（そのうち学内と自宅からのアクセスに制限する）  
今後はドメインの設定に向けてDNS（ネームサーバー）について調べて
(bind9の設定あたりをすれば解決できる??...[DNSサーバー設定](http://www.server-world.info/query?os=Ubuntu_14.04&p=dns&f=1))  
最終的にkojimapp.comで接続できるようにします

