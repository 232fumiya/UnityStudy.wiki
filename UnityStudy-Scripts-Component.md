## [Scripts/Component](https://github.com/232fumiya/UnityStudy/tree/master/Scripts/Component)  
コンポーネントに関するスクリプトを保管していきます。

####SampleTrigger.cs  
Colliderコンポーネントのトリガー判定をまとめました。  
関数名を間違えると、上手く作動してくれないので注意が必要です。

####SampleAddForce.cs  
ForceModeによって、挙動が変わるので記憶のために保管します。
継続的な力は、物を動かす処理。瞬発的な力は、投げる処理などに適しています。

1. Force 質量を計算しながら、継続的な力を加えます。  
2. Acceleration 質量を計算に入れずに、継続的な加速を加えます。  
3. Impulse 質量を計算に入れながら、瞬発的な力を追加します。  
4. VelocityChange 質量を計算に入れずに、瞬発的な加速を加えます。  

####Audio.cs  
音源をスクリプトから再生します。効果音とかで重宝しそうです。