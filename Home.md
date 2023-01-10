# Kirizma / キリズマ

## How to play / プレイ方法 
- リズムに合わせて左右からやってくる"□"に記載している文字（歌詞）を、  
対応するステップゾーン上で押すキーボードを使ったリズムゲームです。

<img src="https://user-images.githubusercontent.com/44026291/211322214-cec67bc3-eac9-44aa-ac33-6ab60512b803.png" width="60%">

### 画面の見方・ショートカットキーなど
- [Dancing☆Onigiri (CW Edition) Wiki](https://github.com/cwtickle/danoniplus/wiki/)の下記のページをご覧ください。
  - [ゲーム画面の説明 / About Game System](https://github.com/cwtickle/danoniplus/wiki/AboutGameSystem)
  - [ゲーム内で使用できるショートカット / Shortcut](https://github.com/cwtickle/danoniplus/wiki/Shortcut)

### キリズマ独自の機能
<img src="https://user-images.githubusercontent.com/44026291/211320664-dfe56880-b3ff-42c6-876c-7ac008b9b8cb.png" width="60%">

|機能名|概要|
|----|----|
|Special|`ON`にすると、ローマ字に対応する仮名（かな文字モードの場合は逆）をノーツに併記します。デフォルトは`OFF`（ローマ字もしくは仮名のみ表記）です。|
|Character Convert|ローマ字モードのみ。ボタンをクリックすると、一部の文字を置き換えます。<br>対応する組は 「J > Z」,「C > T」,「F > H」,「R > L」の4組です。<br>※単純に文字を置き換えるため、英語歌詞の場合は想定しない文字になることがあります。|

## How to make / 譜面作成方法
- 基本的な作り方は Dancing☆Onigiri (CW Edition)の[譜面の作成概要](https://github.com/cwtickle/danoniplus/wiki/HowtoMake)に準拠します。
- キリズマでは、Dancing☆Onigiri (CW Edition)のカスタムキー定義を利用することで譜面を作成します。
- 現状では、ローカルサーバーを用意する必要があります。詳細は[こちら](https://github.com/cwtickle/danoniplus/wiki/HowToLocalPlay)をご覧ください。
- 各種初期設定については[譜面ヘッダー仕様](https://github.com/cwtickle/danoniplus/wiki/dos_header)をご覧ください。
- 譜面作成は [キリズマ譜面データ変換機](https://github.com/suzme/kirizma-converter)、歌詞表示は [キリズマ歌詞表示作成ツール](https://github.com/prlg25/kirizma_lyric) が便利です。

```html
<!DOCTYPE html>
<html>
  <head>
    <!--// 文字コードの指定 //-->
    <meta charset="utf-8">

    <!--// キリズマで使用するJavascriptファイル。下記は必須。 //-->
    <script src="../js/danoni_main.js"></script>

  </head>
  <body>
    <!--//
      譜面データ本体。最低限、下記の記述が必要です。
      括弧書きの部分とhttp://～の箇所は実際のアドレスに直す必要があります。
        musicTitle: 楽曲情報
        difData: 譜面情報 (キー数, 譜面名, 初期速度の順に指定。$区切りで複数譜面。)
        musicUrl: [music]フォルダに格納する楽曲のファイル名を指定します。
        tuning: 製作者情報
    //-->
    <input type="hidden" name="dos" id="dos" value='
<!--//
  共通部分
//-->
|musicTitle=(曲名),(アーティスト名),http://www.google.co.jp/|
|difData=27k,Romaji,3.5$47k,Kana,3.5|
|setColor=#ffffff,#ffff33,#99ffff,#ff0066,#ff9966|
|startFrame=0|
|musicUrl=nosound.mp3|

<!--//
  キリズマ固有部分
//-->
|hashTag=#kirizma|
|customcss=kstyle.css|
|customjs=kstyle.js|
|frzShadowColor=#ffffffcc| <- キリズマでフリーズアロー（スペース）を使用する場合のみ指定
|shuffleUse=group| <- キリズマでフリーズアロー（スペース）を使用する場合のみ指定

<!--//
  キリズマ譜面エリア
//-->
|keyA_data=788,3248,3582,4251,4765|keyB_data=1979,2382|keyC_data=411,3119|keyD_data=2459,2862,3222,4354,4954,5331|keyE_data=|keyF_data=|keyG_data=1954,3102,3188,3325,3462|keyH_data=256,316,359,685,822,3977,4491,4662,4799|keyI_data=471,531,2314,3685,3754,4611,5271|keyJ_data=2331,5074|keyK_data=428,591,702,2005,2879,3308,3702,4337,4388,4568,4679,5117|keyL_data=|keyM_data=514,2434,2485,2845,2931,3051,3531,3548,3668,3857,4182,4294,4474,4842,5039,5057,5297,5314|keyN_data=1936,2022,2399,2554,2605,3137,3205,3411,3428,3737,3771,3942,3959,4405,4885,4902|keyO_data=496,2571,3651,4208|keyP_data=|keyQ_data=|keyR_data=445,719,2588,2982,3797,3925,4422,4448,5022|keyS_data=745,771,805,2142,3154,3351,3599,4062,4165,4722,4748,4782|keyT_data=274,634,2056,2691,2948,3034,3394,3514,4997,5211|keyU_data=2039|keyV_data=|keyW_data=548,2296|keyX_data=|keyY_data=2279,2828,3874,4508,5348|keyZ_data=5159|frzKeyA_data=|frzKeyB_data=|frzKeyC_data=|frzKeyD_data=|frzKeyE_data=|frzKeyF_data=|frzKeyG_data=|frzKeyH_data=|frzKeyI_data=|frzKeyJ_data=|frzKeyK_data=|frzKeyL_data=|frzKeyM_data=|frzKeyN_data=|frzKeyO_data=|frzKeyP_data=|frzKeyQ_data=|frzKeyR_data=|frzKeyS_data=|frzKeyT_data=|frzKeyU_data=|frzKeyV_data=|frzKeyW_data=|frzKeyX_data=|frzKeyY_data=|frzKeyZ_data=|space_data=205,222,239,891,959,1028,1096,1165,1234,1302,1371,1439,1508,1576,1645,1714,1782,1851,1919,2502,2708,3017,3274,3291,3377,3497,3719,3822,3839,4011,4045,4079,4097,4114,4148,4234,4525,4697,4859,4937,4971,5228,5245|frzSpace_data=|speed_data=|boost_data=|

|tuning=(製作者名),http://www.google.co.jp/|

    '>
    <!--// キリズマ本体 //-->
    <div id="canvas-frame">
	<p>ゲームを準備しています...</p>
	<p>このメッセージがいつまでも消えない場合、<br>
		Google ChromeやFirefox等、HTML5に対応したブラウザをご利用ください。</p>
    </div>
  </body>
</html>
```
