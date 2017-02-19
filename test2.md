# echosimで動作確認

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


このようにAlexaでコンテンツを提供する際には、text to speech化した時に違和感がなくなるようにする心がける必要があります。  
実際に公開するSkillをFlash Briefing Skillを作る時はさらにSSMLなどを利用して、speech専用のコンテンツを用意すると、ユーザーの満足度が高いSkillになると思います。

---

[Home](Home) [付録](appendix)
