VSTOによるExcelアドイン  

JANの入ったセルを選択してアドイン「商品情報取得」ボタンでAmazon Advertising APIのSearchItemを実行。
XMLから下記の項目をパースして、右隣のセルへ書き込み。

* ASIN
* 商品名
* 商品使用
* 商品の説明
* 商品画像LargeURL

## API呼び出し
[スクラッチパッド](http://webservices.amazon.co.jp/scratchpad/index.html)  
アイテムサーチのパラメターと返ってくるXMLの確認ができる。

### 別途 Amazonのアカウントで取得

* Associate Tag
* Access Key ID
* Secret Access Key

場合によっては

### APIへの問合せ内容
* SearchIndex
* Keywords
* ResponseGroup

### SignedURLを生成
さらに

* TimeStamp
* Signature

を付与してURLエスケープしたURLを生成して、リクエストを投げる。

SinedURLにするためのC#ヘルパークラスが用意されているので、丸ごと利用している。  
[[C#] Amazon Product Advertising API の利用（REST サンプルコードの修正） プロ生](http://pronama.azurewebsites.net/2014/05/23/csharp-amazon-product-advertising-api-rest-sample-code-modified/)  
[Product Advertising API Signed Requests Sample Code - C# REST/QUERY Amazon](https://aws.amazon.com/code/Product-Advertising-API/2480)


#### サーチインデックス
[[Amazon][Product Advertising API]SearchIndexとBrowseNode一覧](http://d.hatena.ne.jp/takeR/20140804/1407126274)

| SearchIndex|ブラウズノード名|ブラウズノードID |
| --- | --- | --- |
| Apparel|服＆ファッション小物|352484011 |
| Appliances|大型家電|2277724051 |
| Automotive|カー＆バイク用品|2017304051 |
| Baby|ベビー＆マタニティ|344845011 |
| Beauty|コスメ|52374051 |
| Books|本|465392 |
| Classical|クラシック|701040 |
| DVD|DVD|561958 |
| Electronics|家電＆カメラ|3210981 |
| ForeignBooks|洋書|52033011 |
| Grocery|食品＆飲料|57239051 |
| HealthPersonalCare|ヘルス＆ビューティー|160384011 |
| HomeImprovement|DIY・工具|2016929051 |
| Hobbies|ホビー|2277721051 |


## HTMLでスクレイピングする場合

「商品の説明」項目がAPIで取得できない場合がある。HTMLをスクレイピングするしかないかも。

https://www.amazon.co.jp/dp/B0020FRPVA/

ASINからURLを生成して、HTMLを解析できるライブラリをつかう。