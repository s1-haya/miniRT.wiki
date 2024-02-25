### 疑問、検証
- 数値の範囲を定義した方が予期せぬバグを防いだり、より現実的になるのでは？　適切に描画するためにも座標位置の範囲も決めたほうがいい気がする。
  -> INT＿MAXにした
- メモリや処理速度を考慮するとdouble型よりfloat型の方がいいのではないか？（描画の精度は今回の課題では求めれてないため）
　　　　-> double型
- 各正規化方位ベクトルの範囲の意味がいまだにしっかり理解できてないかも？空間の方位を決めるためにあると認識してる。
- intersectionがshpapeの構造体を持った方がいいのでは？

### 座標位置
x, y, z？？

### 記述規則
- 各パラメータは一つ以上の改行で区切る
- 各パラメータの情報は一つ以上の空白で区切る
- 各パラメータは任意の順序で設定できる
- 大文字で定義された名前を持つパラメータは一回しか宣言することができない
- 値の範囲はパラメータ一覧で決められている。
- 上記の規則外の記述の場合プログラムは終了しエラーメッセージが出力されます
- glossfactorは固定値

### パラメータ一覧
#### Ambient lightning:
- identifier: A 　型はcharのポインタ。
- 環境光の適用範囲 [0.0,1.0] 浮動小数点の型を統一するためdouble型
- R,G,Bの色の適用範囲 [0-255] unsigned char型

``` 
A 0.2 255,255,255
```
---
#### Camera:
- identifier: C　charのポインタ型
- 視点の座標位置（x, y, z）、t_vector(double x, double y, double z)
- 各正規化方位ベクトルの範囲 [-1.0,1.0] double型
- 水平視野角の範囲 [0,180]: unsigned char型
```
C -50.0,0,20 0.0,0.0,1.0 70
```
---
#### Light:
- identifier: L charのポインタ型
- 光源の座標（x, y, z）: t_vector(double x, double y, double z)
- 点光源の適用範囲 [0.0,1.0]: double型
- RGBの色の範囲 [0-255]: unsigned char型

```
L -40.0,50.0,0.0 0.6 10,0,255
```
---
#### Sphere:
- identifier: sp　charのポインタ型
- 球の原点(x, y, z): t_vector(double x, double y, double z)
- 直径: 12.6　double型
- RGBの範囲: unsigned char型
```
sp 0.0,0.0,20.6 12.6 10,0,255
```
---
#### Plane:
- identifier: pl　charのポインタ型
- 平面の任意の点座標: t_vector(double x, double y, double z)
- 各正規化方位ベクトルの範囲: t_vector(double x, double y, double z)
- R,G,Bの範囲 [0-255]: unsigned char型
```
pl 0.0,0.0,-10.0 0.0,1.0,0.0 0,0,225
```
---
#### Cylinder:
- identifier: cy charのポインタ型
- 円柱の原点: t_vector(double x, double y, double z)
- 各正規化方位ベクトルの範囲[-1.0,1.0]: t_vector(double x, double y, double z)
- 直径: 14.2　double型
- 高さ: 21.42　double型
- R,G,B範囲 [0,255]: unsigned char型
```
cy 50.0,0.0,20.6 0.0,0.0,1.0 14.2 21.42 10,0,255
```


