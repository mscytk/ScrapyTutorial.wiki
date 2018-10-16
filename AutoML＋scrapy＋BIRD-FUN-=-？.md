AutoML＋scrapy＋BIRD FUN = ？
===

#### （注：一部のリンク先は筆者のGoogleアカウントでないと使えません。あしからず・・・）

# はじめに
そもそも、何をしようと思ったか。
## 背景
数年前、小学校の親子イベントで「バードウォッチング」を初体験。
それ以来、細長く趣味の一つとしている。（年に10回くらい、近所の森や旅行先の自然を練り歩いてます）

すぐに見るだけでは物足りなくなり、ん十倍ズームできるコンデジを購入。
普段あまりみない野鳥や、色やスタイルが好みな野鳥を撮れるとテンションが上がります。

## （最終的に）やりたいこと
自分が撮影した野鳥の写真（画像データ）を食べさせたら、鳥の種類を判別する**AI野鳥図鑑**みたいなやつ。
とりあえず画像は手でアップロードでもよいけど、ゆくゆくはGoogleフォトに自動バックアップしたデータから判別して、アルバム化してくれたら偉いんだけどなー。

## AutoML (Cloud AutoML Vision) とは
「機械学習の専門知識がなくとも画像認識を使ったカスタムの機械学習ができるサービス」です。
(by [atmarkIT](http://www.atmarkit.co.jp/ait/articles/1801/30/news020.html)）

従来の画像認識AIサービス「Cloud Vision」では、識別可能な「ラベル」の種類（を学習済みのモデル）はGoogle側が用意した「お仕着せ」のもの。
この「識別可能なラベル」をカスタマイズできるのが「AutoML」です。
2018年1月にα版公開され、7月にβ版公開となりGCP（Google Cloud Platform）アカウントがあればだれでも使用できるようになったので、やってみました。

1. [AutoML](https://cloud.google.com/automl/ui/vision/datasets/details?dataset=ICN9211679084915016797&project=birdai-216515)プロジェクト作成  
2. 学習データ（画像）をアップロードする
3. 学習データにラベル付けを行う

  参考：[Google Cloud AutoML Vision の使い方 機械学習モデルを作ってみよう](https://blog.apar.jp/web/10326/)

これだけで、自分好みの識別ラベルを持った「学習モデル」が作れてしまう。

## 教材（学習データ）が必要
それなりの種類の識別をするためには、それなりのデータを教材（学習データ）として用意しなければならない。
とりあえず、自分で採った野鳥写真のうち、数が多い３種類ほどをローカルPC上で仕分けてアップロード＆ラべリングしてみました。
お試し時のプロジェクトが[こちら](https://cloud.google.com/automl/ui/vision/datasets/details?dataset=ICN9211679084915016797&project=birdai-216515)。

[ドキュメント](https://cloud.google.com/vision/automl/docs/)には、１ラベルあたり少なくとも100画像は持って来い、とあったので2種類は100以上準備しましたが、この時点で大変面倒くさい（あたりまえ）。
（なお、仕様上の1ラベル当たりの最低データ数は 10です）

ちなみに[ヒューマンラべリングのリクエスト](https://cloud.google.com/vision/automl/docs/create#request_labeling_through_human_labeling)というサービスもありましたが、費用感がわからないｗ

図鑑にしたいという欲求を踏まえると、そもそも自分が持っている画像じゃ量も種類も足りないし、仕分けが大変。
なんかよい方法がないかなー・・・

## 鳥と言えば「日本野鳥の会」（紅白のひとたち）
[フォトギャラリー野鳥写真図鑑](https://www.birdfan.net/pg/)
さすがです。データの観点でいえばおあつらえ向きなサイトが。どうやら、3万枚近い（9月中旬時点で28024枚）の画像がアップされておる。
こういうサイトにある画像をがっさり取ってくる方法・・・・たしか「巡回」とか「くろうりんぐ」とか聞いたことはある。
10年以上前にサイト丸ごとダウンロードできる「HP巡回ツール」的なものがあったのだから、今なら何かいいやつがあるにちまいない。

そ・の・ま・え・に。
法的なリスクを確認しなければ。

どうやらこの図鑑内の画像たちは、HP利用者の投稿で成り立っており、その[募集要項](https://www.birdfan.net/gallery/photo/youkou.html)に下記記載があることから、転用は可能な情報と判断。（たぶんだけど＾＾；）
> 応募される上で留意いただきたいこと  
ホームページの利用者が、掲載している応募作品を無断でコピーし利用する可能性があります。
この無断コピーを防ぐことは難しい状況ですので、その点をご了解の上でご応募ください。

## で、Scrapy
早速「クローリング」とかでググったらありました。

**[Scrapy](https://scrapy.org/)**

アーキテクチャがPythonとのことなので、何も考えずに試してみることにしました。

### Scrapy is なに？  

Python上で動くフレームワークライブラリで、クローリング＆スクレイピングが大得意。
[Scrapy入門（１） \- Qiita](https://qiita.com/checkpoint/items/038b59b29df8e1e384a2)

* クローリング  
  web上に公開されてるページのリンクを辿って、その辿り着いた先のwebページをダウンロードする作業
* スクレイピング  
  ダウンロードしたwebページから、自分が欲しい情報(一部)を抜き出す作業

[「人とWebに優しい」Scrapyの使い方サンプル〜 \#PyConJP 2017のつづき\(なお野球\) \- Lean Baseball](http://shinyorke.hatenablog.com/entry/scrapy-example-yakiu)


# イメージ
[いめーじ](https://github.com/mscytk/BirdCollect/blob/master/study.pdf)
![](https://github.com/mscytk/BirdCollect/blob/master/study.pdf)

### やってみた①（scrapy入門）
超おあつらえ向きのQiita記事があったので、いきなりやってみました。
[python超初心者がスクレイピングしてみる \- Qiita](https://qiita.com/ritukiii/items/272d485e8a249d0d1bd7)

さすがにしょっぱなから画像ファイルのダウンロードまでやろうとするとはまりそうなので、それは後にして・・・
画像のURLを野鳥種別毎に仕分けてリスト化するところまでできました。

コメントをつけた部分を中心に軽く解説。

[ソースコード](https://github.com/mscytk/ScrapyTutorial/blob/master/tutorial/tutorial/spiders/bird002.py)

`    def parse(self, response):`で開く画面はこれ↓
![起点URL①](https://github.com/mscytk/BirdCollect/blob/master/birdfan01.png)

`    def parse_author(self, response):`は↓この画面を処理している。
![parse_authorで開く画面](https://github.com/mscytk/BirdCollect/blob/master/birdfan02.png)

目的地はここ↓`def req_card(self, response):`で処理している。
![](https://github.com/mscytk/BirdCollect/blob/master/birdfan03.png)

#### yieldってなんぞ？
読み方も動作もなぞい予約語？「yield」ってのが、ふつうreturnって書くだろｊｋって場所に出てきて戸惑ったので、ぐぐったら↓これがわかりやすかったですまる  
[python の yield。サクッと理解するには return と比較](http://ailaby.com/yield/)

#### scrapy shellのはなし
「scrapyにはshellモードがあり、インタラクティブにスクレイピングすることができます。chromeと合わせて使うと比較的簡単にWebページからスクレイピングできます。プログラムを書く前に、どういうxpathを書けばよいかなどを検討するのに便利です。」
[scrapy shellでスクレイピングする \- Qiita](https://qiita.com/te20/items/80879072defdff645b85)

![](https://github.com/mscytk/BirdCollect/blob/master/scrapy_shell01.png)

![](https://github.com/mscytk/BirdCollect/blob/master/scrapy_shell02.png)

そんなこんなでリストした結果を[JSON](https://github.com/mscytk/ScrapyTutorial/blob/master/tutorial/list.json)に出力してみました。
・・・それなりに取れてるけど、だいぶ漏れている感・・・・10000件以上あるはずなんだが・・・
クローリングのやり方がよくなさそう。

### なおしてみた②（クローリング改善＆画像ダウンロード実装）
[ソースコード](https://github.com/mscytk/ScrapyTutorial/blob/master/tutorial/tutorial/spiders/bird003.py)

RuleとLinkExtractorがつおい。

今回のパターンだと、スクレイプ対象にしたいページのURLパターンがわかっているので、それを`allow`パラメタに正規表現で指定するだけでおｋ。

URLパターン＝https://www.birdfan.net/`数字4ケタ（西暦）`/`数字2ケタ（月）`/`数字2ケタ（日）`/`数字（連番）`/

つまり、投稿日でまとめつつ、同じ日に複数の投稿があったら連番をつけているだけ。  
それぞれの野鳥写真一枚一枚が上記ルールでURL化されているっぽかったので、それを正規表現にしていするだけの簡単なお仕事でした。

### 画像が欲しい
野鳥の画像をローカルPCに保存できた話。
ポイントは
* Itemクラスというものを定義する
* Itemクラスを処理するPipelineメソッドをオーバーライド  
  →ここで要件に準じたフォルダ構造で画像ファイルを保存する処理を書く

#### Item PipeLine
[Python \+ Scrapyで画像を巡回取得する \- Qiita](https://qiita.com/take-iwiw/items/be292150316a3ca033eb)を参考に、というかロジックはほぼパクり。

Item Pipelineとは、主に以下のような仕事をしてくれる仕組み。
* スパイダーによって抽出されたアイテムの出力処理
* データのクレンジング、検証
* 永続化（JSON、File、DB、Mail）
今回パクったのは「抽出したアイテム（画像）をFileとして永続化」する処理でした。

[ImagePipeline](https://doc.scrapy.org/en/latest/topics/media-pipeline.html)
[pythonでスクレイピング&画像一括ダウンロード](http://akiniwa.hatenablog.jp/entry/2013/12/04/234835)

#### ローマ字変換のはなし
スクレイプの際、AutoMLのラベルに使いたい大事な情報「鳥の種別名」は日本語のまま取得されます。
が、AutoMLの仕様上、日本語はおｋではないので、せめてローマ字にしたい。
・・・・ありました、いいのが。

[日本語文字をローマ字に変換するpykakasiモジュールのインストールと利用について \- Qiita](https://qiita.com/komorin0521/items/8cd1eb0cdb4a9ede217e#python3%E7%B3%BB%E7%B5%B1)

できたどーーー！！！

![ダウンロード完了](https://github.com/mscytk/BirdCollect/blob/master/result01.png)

### やってみた③（収集した画像をアーカイブしてAutoMLにアップロード⇒トレーニング⇒試行）
とりま、今回はシンプルなShellで100枚以上の画像を持つフォルダをリストアップし、まとめてzipアーカイブした。
↓によれば、フォルダ名がラベルに設定された画像が一括アップロードされる仕様らしい。
[ローカルディスク](https://cloud.google.com/vision/automl/docs/create#upload_your_images)のやりかたでアップロード＆ラべリング

無事、[トレーニングデータのインポート完了！](https://beta-dot-custom-vision.appspot.com/vision/datasets/train?dataset=ICN8279920174551885545&model=ICN7597883737686098215&project=birdai-216515)

#### とれーにんぐ
[ぽちっと](https://beta-dot-custom-vision.appspot.com/vision/datasets/train?dataset=ICN6213826902073547616&model=ICN122344920234720508&project=birdai-216515)。

## いよいよ
「AI野鳥図鑑 fear. 日本野鳥の会と有志の方々」（仮）に、我がBirder生活にて収録された秘蔵（？）の一部を判別する栄誉を授けよう！

いざ、学習の成果を[見せてみよ](https://beta-dot-custom-vision.appspot.com/vision/datasets/predict?dataset=ICN6213826902073547616&model=ICN122344920234720508&project=birdai-216515)！
