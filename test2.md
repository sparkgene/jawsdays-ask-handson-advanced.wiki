## Amazon Developer ConsoleでSkillを修正します

Skillの設定画面に戻り、`Configuration`をクリックします。
![alexa](images/test2/test2_01.png)

---

`Edit`をクリックします。
![alexa](images/test2/test2_02.png)

先程コピーしておいたJSONファイルのURLをfeedのURLに貼り付け、`Save`をクリックして保存します。
![alexa](images/test2/test2_03.png)

## echosimでもう一度テストします

echosimを開き、マイクのアイコンをクリックして
`what's in the news?` と言ってみましょう。

![alexa](images/test2/test2_04.png)

最初のときと比べると、HTMLのタグやurlなど不要な情報がなくなったので、聞きやすくなったと思います。  
 作成したLambdaをCloudWatch Eventsで定期的に実行してあげれば、常に最新の情報にすることが可能です。  

## Alexa Appでカードを確認

![alexa](images/test2/test2_05.png)

カードが表示されています。  
ただ、先程と違い画像が表示されていません。  

JSON形式の場合、サムネイル用の画像を指定するキーが見当たらないため、表示することが出来ないようです。
[JSON message sample](https://developer.amazon.com/public/solutions/alexa/alexa-skills-kit/docs/flash-briefing-skill-api-feed-reference#json-message-examples)

画像を表示したい場合は、RSS形式で作成すると良いでしょう。

---

このようにAlexaでコンテンツを提供する際には、text to speech化した時に違和感がなくなるようにする心がける必要があります。  
実際に公開するSkillをFlash Briefing Skillを作る時はさらにSSMLなどを利用して、speech専用のコンテンツを用意すると、ユーザーの満足度が高いSkillになると思います。

---

[Home](Home) [付録](appendix)
