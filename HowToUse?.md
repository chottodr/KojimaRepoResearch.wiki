#使い方  
##リポジトリのクローン
※必ずリポジトリのルートディレクトリから行う  
script/clone.pyを実行すると取得するリポジトリ名を問われるので  
user_name/repository_name（取得したいリポジトリのフルネーム）を入力するとクローンが始まる.  
例：b1012011/Kojima_repo_research  

##lda
makecorpus.pyを使う  
`python makecorpus.py path (pathは管理リポジトリのpath/CommitMessage.txt)`を実行することで
各トピック内の単語生起確率(CommitMassage_topic.txt)と各コミットごとのトピック割当率(CommitMessage_lda.mm)が生成される  
(エディタかなんかで中身見れます)  

##コミットの振り分け
`python script/make_topicDirectory.py path (pathは管理リポジトリのpath/CommitMassage_lda.mm)`を実行することで  
コミット毎のトピック割当率に基づいてトピックごとにテキストを分ける  
(保存先はCommitMessage_perTopic(時間なし:wordcloudで使用)CommitMessage_perTopic_Time(時間有り：EventDropsに使用))  

##dragit
git log --oneline --numstat --no-merges --reverse --date=short --pretty=format:"%cd" Rails.gitignore > ../../../fordragitdata/rails.txt
