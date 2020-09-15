# 今回のテーマ

ゲームを作るのに役立つ様々な機能を紹介する。

- 2D/3D 共通
  - Cinemachine パッケージ: カメラを制御する
  - Timeline パッケージ: カットシーンのような演出をする
  - DoTween アセット: アニメーションをコーディングする
  - BOLT アセット: ビジュアル スクリプティング ツール
  - TextMesh Pro パッケージ: テキストを装飾する
- 2D 専用
  - 2D Platform Effector コンポーネント: 一方通行のコライダーを作る
  - Tilemap コンポーネント: スプライトを素早く並べる機能を追加する
  - 2D Animation パッケージ: 2D スケルタルアニメーションを実現する
  - 2D IK パッケージ: 2D Animation に Inverse Kinematics の機能を追加する

## プロジェクトの準備

今回はプロジェクトを配布します。そのプロジェクトに対して作業します。

# Cinemachine パッケージ

Package Manager から追加できる。以下のようなカメラ制御の機能を持っている。

- キャラクターを追跡する
- キャラクターの移動に遅れてついていく (Damping)
- キャラクターの移動方向を予測してカメラを先回りさせる (Lookahead)
- 異なる設定のカメラ（仮想カメラ）を設定し、切り替える
- 範囲を指定して、その外側にカメラが移動しないように制限する (Cinemachine Confiner)
- 複数のオブジェクトをカメラに収めるように制御する (Cinemachine Group Composer)

## 参考

- [Unity Cinemachine 入門1 – 自動的にキャラクターを追いかけるカメラを作る (2D/3D)](http://bboydaisuke.wp.xdomain.jp/2020/06/04/post-308/)

# DOTween アセット

アセットストアからダウンロードできる。複雑なアニメーションをスクリプトで書ける機能を持っている。

## サンプルを実行する

以下のようにして、とりあえず動かしてみましょう。

- [DOTween (HOTween v2)](https://assetstore.unity.com/packages/tools/animation/dotween-hotween-v2-27676) をダウンロードしてプロジェクトにインポートする
- DOTween Unity Panel が起動するので、緑色の "Setup DOTween" ボタンをクリックして初期設定する
  - このパネルは後からでも Tools メニュー > Demigiant > DOTween Unity Panel を選んで起動できる
- 新しいシーンを作り、原点に Empty オブジェクトを置く
- C# スクリプト アセット TweenTest を作り、[TweenTest.cs](https://github.com/dsuz/unity-game-dev1-2nd-term-2020/blob/master/Assets/Scripts/TweenTest.cs) の中身をコピー＆ペーストする
- 先ほど原点に置いた Empty オブジェクトに TweenTest をアタッチする
- Empty オブジェクトに Sprite Renderer コンポーネントが追加でアタッチされるので、Sprite を適当に設定する
- シーンを実行すると、簡単な Tween アニメーションが再生される

## 参考

- その他のサンプルは [DOTween の公式サイト](http://dotween.demigiant.com/examples.php)からダウンロードできる
- Easing の種類については以下が参考になる
  - [【Unity】DoTweenのEase一覧](https://honobono1212.com/2019/07/16/post-583/)
  - [ANIMATION TWEENS](https://www.redgiant.com/user-guide/universe/animation-tween-examples/)
  - [イージング関数チートシート](https://easings.net/ja) 
- その他、DOTween の使い方は、Web を検索するとよいでしょう。

# 2D Platform Effector コンポーネント

Collider 2D 系コンポーネントによる当たり判定を一方通行にすることができる。これによりプラットフォーマーによくある「下からは通り抜けるが、上に立つことができる床」を簡単に作れる。

## 参考

- [一方通行のコライダーを設定する、Platform Effector 2D](http://tsubakit1.hateblo.jp/entry/2015/07/01/233000)