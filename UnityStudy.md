GitHubのWiki機能を学びつつ、自分が書いたコードで出来ることを忘れないようにするための文書です。
## [Editor](https://github.com/232fumiya/UnityStudy/tree/master/Editor)
エディター拡張用のスクリプト置き場　　
#### checker.cs  
処理速度を意識しながら開発したい時に、すぐにFPS設定などが確認できるようなエディター拡張です。

#### makeGameObj.cs
オブジェクトを一括生成するエディター拡張です。

## [Resources](https://github.com/232fumiya/UnityStudy/tree/master/Resources)
[DataReader](https://github.com/232fumiya/UnityStudy/tree/master/Scripts/DataReader)用の各種データ置き場。　　

## [Scripts/DataReader](https://github.com/232fumiya/UnityStudy/tree/master/Scripts/DataReader)
外部ファイルの読み込み用のスクリプト置き場。　　

#### CSVReader.cs  
CSVファイルを読み込む時に使用する。　　

#### JsonReader.cs  
JSONファイルを読み込む時に使用する。[MiniJson.cs](https://gist.github.com/darktable/1411710)が必要になる。

## [Scripts/Sensor](https://github.com/232fumiya/UnityStudy/tree/master/Scripts/Sensor)
AndroidやIOSなどのセンサ周りを扱うスクリプト置き場。

#### getCompass.cs  
コンパス情報を取得する。  

#### getGPS.cs  
GPS情報を取得する。  

#### getGyro.cs  
ジャイロセンサの回転値を取得する。　　

## [Scripts/Web](https://github.com/232fumiya/UnityStudy/tree/master/Scripts/Web)
Web通信周りのスクリプト置き場　　

#### GoogleMapTest.cs  
GoogleMapAPIから画像を拾ってくる。

#### sendTest.cs  
[sendDataTest.php](https://github.com/232fumiya/UnityStudy/blob/master/ServerSide/sendDataTest.php)に文字列を送る。

## [ServerSide](https://github.com/232fumiya/UnityStudy/tree/master/ServerSide)
Web通信のサーバ側のコード置き場　　
#### sendDataTest.php　　
[sendTest.cs](https://github.com/232fumiya/UnityStudy/tree/master/Scripts/Web/sendTest.cs)から来たデータをデータベースに送る。