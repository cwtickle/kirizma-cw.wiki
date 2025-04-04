# Kirizma (CW Edition) における制限事項
- Kirizma (CW Edition) では、 Dancing☆Onigiri (CW Edition) における[矢印モーション](https://github.com/cwtickle/danoniplus/wiki/dos-e0005-motionData)を利用しています。
- このため、機能上いくつか使用できる機能に制限があります。

## 初期設定における制限
- カスタムキー定義時、以下の条件を満たす必要があります。  
Kirizma (CW Edition)のカスタムjs中でキリズマ部分を判断するために使用しているためです。
    - キリズマ部分（スペース以外）の`colorX`の各値は`0`にする。それ以外は`0`以外を指定。
    - キリズマ部分の利用オブジェクトは`c.svg`を使用する。（`stepRtnX`にて`c`を指定）

## 設定（オプション）における制限　※v1のみ。v2以降は制限なし
- DisplayオプションのArrowEffect は使用できません。

## 譜面エフェクトにおける制限　※v1のみ。v2以降は制限なし
- :heavy_check_mark: 制限なし / :warning: 一部制限あり / :x: 使用不可

|エフェクトの種類|主な変数|使用可否|制限内容|
|----|----|----|----|
|[速度変化](https://github.com/cwtickle/danoniplus/wiki/dos-e0001-speedData)|speed_data<br>boost_data|:heavy_check_mark:|制限なく利用可能です。|
|[色変化](https://github.com/cwtickle/danoniplus/wiki/dos-e0002-colorData)|color_data<br>acolor_data|:heavy_check_mark:|制限なく利用可能です。|
|[歌詞表示](https://github.com/cwtickle/danoniplus/wiki/dos-e0003-wordData)|word_data|:heavy_check_mark:|制限なく利用可能です。|
|[背景・マスクモーション](https://github.com/cwtickle/danoniplus/wiki/dos-e0004-animationData)|back_data<br>mask_data|:heavy_check_mark:|制限なく利用可能です。|
|[矢印モーション](https://github.com/cwtickle/danoniplus/wiki/dos-e0005-motionData)|arrowMotion_data<br>frzMotion_data|:x:|Kirizma (CW Edition)で使用するため、使用できません。|
