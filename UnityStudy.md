GitHubのWiki機能を学びつつ、自分が書いたコードを忘れないようにするための文書です。
##目次  
#### 1. [Editor](#editor)
#### 2. [Resources](#resources)
#### 3. [Scripts/DataReader](#scriptsdatareader)
#### 4. [Scripts/Sensor](#scriptssensor)
#### 5. [Scripts/Web](#scriptsweb)
#### 6. [ServerSide](#serverside)  

## [Editor](https://github.com/232fumiya/UnityStudy/tree/master/Editor)  
エディター拡張用のスクリプト置き場です。  
#### checker.cs  
処理速度を意識しながら開発したい時に、すぐにFPS設定などが確認できるようなエディター拡張です。（未完成）

#### makeGameObj.cs
オブジェクトを一括生成するエディター拡張です。

#### makeStage.cs
迷路などのステージをCSVデータから生成するエディター拡張です。（未完成）  

## [Resources](https://github.com/232fumiya/UnityStudy/tree/master/Resources)
[DataReader](https://github.com/232fumiya/UnityStudy/tree/master/Scripts/DataReader)用のデータ置き場です。　　

## [Scripts/DataReader](https://github.com/232fumiya/UnityStudy/tree/master/Scripts/DataReader)
外部ファイルの読み込み用のスクリプト置き場です。　　

#### CSVReader.cs  
CSVファイルを読み込む時に使用します。　　

#### JsonReader.cs  
JSONファイルを読み込む時に使用します。[MiniJson.cs](https://gist.github.com/darktable/1411710)を使用します。

## [Scripts/Sensor](https://github.com/232fumiya/UnityStudy/tree/master/Scripts/Sensor)
AndroidやIOSなどのセンサ周りを扱うスクリプト置き場です。

#### getCompass.cs  
コンパス情報を取得します。  

#### getGPS.cs  
GPS情報を取得します。  

#### getGyro.cs  
ジャイロセンサの回転値を取得します。　　

## [Scripts/Web](https://github.com/232fumiya/UnityStudy/tree/master/Scripts/Web)
Web通信周りのスクリプト置き場です。　　

#### GoogleMapTest.cs  
GoogleMapAPIから画像を拾ってきます。

#### sendTest.cs  
[sendDataTest.php](https://github.com/232fumiya/UnityStudy/blob/master/ServerSide/sendDataTest.php)に文字列を送ります。

## [ServerSide](https://github.com/232fumiya/UnityStudy/tree/master/ServerSide)
Web通信のサーバ側のコード置き場です。　　
#### sendDataTest.php　　
[sendTest.cs](https://github.com/232fumiya/UnityStudy/tree/master/Scripts/Web/sendTest.cs)から来たデータをデータベースに送ります。