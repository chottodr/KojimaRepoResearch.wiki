## 概要  
GitHubを解析してまとめた結果をもとに、開発者にメリットのあるシステムを作る。  
着目するのは主に各コミットメッセージやコメントの内容。 
 
## 背景  
様々なツールにより、プロジェクトの可視化が行われている。  
Githubを対象としたリポジトリマイニングは多数行われており、コミットコメントを
教師有り学習やトピックモデルを用いて分類している。  
## 目的  
GitHubを用いて管理されているプロジェクトの品質を上げたい。
プロジェクトでGitHubを使用している開発者に何らかの形式知を与える。  
具体例：GitHubのリポジトリからコミットコメントと、他の補助情報を取得し、  
これらからトピックモデルを推定、コミットコメントを分類する。  
## 使用技術  
GitHub  
Python  
Mecab(日本語対応)    
gensim(トピックモデル)

  
## 成果物  
任意のリポジトリのコミットコメントを取得する(txt,1コミットコメントあたり1行)  
txtデータを1行＝1文章として読み込み、bowコーパス(.mm),単語表(.dict),LDAモデル(_lda.model),  
トピック内の単語分布(_topic.txt),各文書のトピック分布(_lda.mm)  
テキストから名詞のみを抽出する(英語非対応)...Mecab試用    
## 関連研究
●[OneDrive](https://onedrive.live.com/redir?resid=c6b4783e4ca206bd!3264&authkey=!AAU2fJFVP-ORHdg&ithint=folder%2cpdf)  
●輪講資料  
・[Github上の活動履歴分析による開発者分類](http://prezi.com/1ilmclg8h9kg/?utm_campaign=share&utm_medium=copy)
## その他
twitter:[@kUzkazchottodr](https://twitter.com/kUzkazchottodr)