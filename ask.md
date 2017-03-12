# Skillの登録

Amazon Developerのサイトを開きます。  
Amazon.comのアカウントで認証してください。
https://developer.amazon.com/edw/home.html#/

初めて利用する場合は、デベロッパーのアカウントの作成を求められるので、必要な情報を入力してアカウントの作成を行ってください。

Alexa Skills Kitの`Get Started`をクリックします。
![ask](images/ask/ask_01.png)

---

`Add a New Skill` をクリックします。
![ask](images/ask/ask_02.png)

---

Skillの基本情報を登録します。
- Skill Type
  - Flash Briefing Skill API
- Language
  - English(US)
- Name
  - 何かわかりやすい名称（Skillの一覧に表示されます）

入力したら`Next`をクリック
![ask](images/ask/ask_03.png)

---

Flash Briefing Skill APIの場合は、組み込みのInteraction Modelがすでに用意されているので、ここでは何も登録しません。
そのまま`Next`をクリック
![ask](images/ask/ask_04.png)

---

Skillが何も情報を取得できない時に発話されるメッセージを指定します。  
右の`Listen`ボタンをクリックすると入力した內容を読み上げてくれます。  
次に`Add new feed`ボタンをクリックします。
![ask](images/ask/ask_05.png)

１つのSkillに複数のfeedを含めることが出来ます。  
今回は、AWSの新機能を提供してくれているRSSフィードをサンプルデータとして利用しましょう。  
- Preamble
  - フィードを発話する前に喋る提供元の紹介
  - 先頭の単語は`In`、`From`でなければならない
- Name
  - フィードの名前
- Content update frequency
  - フィードの更新頻度
- Content Type
  - コンテンツの種類。`Text`を選択
- Contents genre
  - コンテンツのジャンル
- URL
  - https://aws.amazon.com/new/feed/
- Feed Icon
  - Alexa Appに表示されるアイコン
![ask](images/ask/ask_06.png)

---

入力が終わったら`Next`ボタンをクリックする。
![ask](images/ask/ask_07.png)

`Next`ボタンをクリックすると。テストの画面に切り替わります。  
`Enabled` がOnになっている（Onにすることが出来る）事を確認します。
Onに出来ない場合は、ここまでの設定で何かが抜けていますので、再度確認してください。
![ask](images/ask/ask_08.png)

---

[Home](Home)　　[動作確認](test1)
