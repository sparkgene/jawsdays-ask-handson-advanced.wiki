# Alexa Appとechosimをつかって動作確認しよう

Flash briefingはテストツールが提供されていないため、実際にEchoを利用して動作確認します。

**注意**  
ラズパイのセッションで作成したEchoはFlash briefing Skill APIに対応していません。  
echosimを使って動作確認します。

---

## Alexa Appの登録（登録済みの人は「Skillを使う」まで手順を飛ばしてください）

http://alexa.amazon.com/spa/index.html  
こちらのリンクをPC開くと、Alexa Appを利用することが出来ます。  
Amazon.comのアカウントでログインしてください。
![alexa](images/test1/test1_01.png)

---
Amazon Echoのセットアップウィザードが始まりますが、
![alexa](images/test1/test1_02.png)
ここは無視して、http://alexa.amazon.com/spa/index.html#cards を開きます。（ブラウザに直接入力）

![alexa](images/test1/test1_03.png)

---
`Settings` のメニューをクリックします。現状、Echoデバイスが何も登録されていないはずです。
![alexa](images/test1/test1_04.png)

---

次に、Alexa Voice Serviceを利用して作られた、Alexaのシミュレータを開きます。   
https://echosim.io/

![alexa](images/test1/test1_05.png)

`Login with Amazon` をクリックします。  

---

Amazonアカウントでechosimを利用するので、Amazon.comのアカウントでログインします。

![alexa](images/test1/test1_06.png)

---

`Okay` をクリックします。
![alexa](images/test1/test1_07.png)

---

echosim が使える状態になりました。

![alexa](images/test1/test1_08.png)

---

試しにAlexa Appに戻ってリロードしてみると、echosimがデバイスとして追加されているのがわかります。

![alexa](images/test1/test1_09.png)

---

## Skillを使う

メニューの `Skills`をクリックします。

![alexa](images/test1/test1_10.png)

---

利用できるSkillが表示されますが、右上の`your skills`をクリックして、自分のEchoに登録されているSkillの一覧を表示します。

![alexa](images/test1/test1_11.png)

---

作成したSkillがあります。

![alexa](images/test1/test1_12.png)

クリックして詳細を開くとFlash briefingの使い方が書かれています。  
`Enable`をクリックして有効にしましょう。

![alexa](images/test1/test1_13.png)

有効にすると`Manage in Flash Briefing`ボタンが出てきます。  
自分のEchoでどのFlash Briefingを実際に使うかを指定することが出来ますので、クリックしてみましょう。

![alexa](images/test1/test1_14.png)

登録してあるFlash briefing Skillが表示されているので、スイッチが有効になっていることを確認します。

![alexa](images/test1/test1_15.png)


---

## echosimでskillを使ってみましょう

マイクのアイコンをクリックしている間に発話されている內容を聞き取ってくれます。  
`what's in the news?` と言ってみましょう。

![alexa](images/test1/test1_16.png)

Alexa AppのHomeを見ると読み上げられたフィドが表示されています。

![alexa](images/test1/test1_17.png)

---

以上で、Flash Briefing Skillの作成が終わりました。  
非常に簡単に作ることが出来ました。


しかし、実際に発話された内容を聞いていると、`https://` など、本文に含まれているタグやリンクのurlまで読み上げられてしまいました。  
このままだとすごく聞きづらい内容となってしまうので、フィードを少し編集して読み上げに向いた內容に変えてみましょう。

---

[Home](Home) [S3バケットの作成](s3)
