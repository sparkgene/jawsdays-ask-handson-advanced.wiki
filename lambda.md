# Lambdaファンクションを作成します。

AWSのマネージメントコンソールを開いて、`バージニア(us-east-1)`リージョンを選択します。

**注意**
2017/3/11現在、Alexaで利用するSkillをLambdaで作成する場合は、以下のリージョンでしか利用できません。
- US East (N. Virginia)[us-east-1]
- EU (Ireland)[eu-west-1]

---

`Create a Lmabda Function`をクリックします。
![lambda](images/lambda/lambda_01.png)

---

ブループリントで空のファンクションを選びます
![lambda](images/lambda/lambda_02.png)

---

トリガーは指定しないでそのまま` Next`をクリック
![lambda](images/lambda/lambda_03.png)

---

Lambdaファンクションの設定を行い、`Next`をクリック。
- Name
  - 何か適当な名前
- Description
  - 何か適当な説明
- Runtime
  - Python 2.7

![lambda](images/lambda/lambda_04.png)

---

Code entry typeで `Upload a ZIP file`をエンタクして、最初にダウンロードしたサンプルソースに含まれている、`jawsdays-ask-handson-advanced/func.zip`を選択します。
![lambda](images/lambda/lambda_05.png)

---

`Environment variables` を設定します。

- S3_DATA_BUCKET
  - さっき作成したS3バケット
- FEED_URL
  - https://aws.amazon.com/new/feed/

![lambda](images/lambda/lambda_06.png)

`Lambda function handler and role`では、Roleを新しく作成するので、`Create a custom role`を選択します
![lambda](images/lambda/lambda_07.png)

新しく開いた画面で`Role Name`にわかりやすい名前を入力し、`Next`をクリックして元の画面に戻ります。
![lambda](images/lambda/lambda_08.png)

元の画面で、`Existing role`に先ほど作成したroleが表示されています。
![lambda](images/lambda/lambda_09.png)

外部へリクエストを投げるので、実行時間を`1分`と少し長めに設定します。
![lambda](images/lambda/lambda_10.png)

すべて入力が終わりましたので、`Next`をクリックし、Review画面で內容に問題がなければ、`Create function`をクリックして、Lambdaの作成を完了します。

## Roleに権限を追加

Lambdaを作成中に追加したRoleに権限を追加するので、AWSマネージメントコンソールでIAMの画面を開きます。  
https://console.aws.amazon.com/iam/home?region=us-east-1#/home

Roleを選択します。  
![lambda](images/lambda/lambda_11.png)

先ほど作成したRoleを探して、詳細を開きます
![lambda](images/lambda/lambda_12.png)

`Attach Policy`をクリックします
![lambda](images/lambda/lambda_13.png)

検索のウィンドウに`s3`と入力し、`AmazonS3FullAccess`を探し出し、チェックを付け、`Attach Policy`をクリックします。

![lambda](images/lambda/lambda_14.png)

Policyが付与されたことを確認します。
![lambda](images/lambda/lambda_15.png)

## Lambdaを実行

Lambdaの画面に戻って、`Test`ボタンをクリックします。  
`Input test event`のダイアログが表示されたら、何も変更しないで、`Save and Test`をクリックしてLambdaを実行します。

![lambda](images/lambda/lambda_16.png)

エラーが出なければ、S3のバケットにファイルが作られます。
![lambda](images/lambda/lambda_17.png)

S3のバケットを確認して、`flash_briefing.json`というファイルができているか確認します。  
中身にそれらしいJSONデータが有ることを確認してください。
![lambda](images/lambda/lambda_18.png)

もし、それっぽいデータがない場合は、ソースを修正して変換対象の期間を伸ばします。
`days=-5`の`-5`を`-10`ぐらいに。
```
def load_feed():
    rss_feed = urllib2.urlopen(RSS_FEED_URL)
    rss_feed = BeautifulSoup(rss_feed, "html.parser")

    published_after = datetime.now() + timedelta(days=-5)
    news = []
```

最後に、このJSONファイルのURLをコピーしておきます。
![lambda](images/lambda/lambda_19.png)

---

[Home](Home)　　[動作確認2](test2)
