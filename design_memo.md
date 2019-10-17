# 設計メモ

# 一般的なVulkanにおける描画フロー

参考：[低レイヤーグラフィックAPI Vulkanを始めよう](https://speakerdeck.com/fadis/di-reiyagurahuitukuapi-vulkanwoshi-meyou?slide=19)

1. Vulkanインスタンスを作る
2. 使う物理デバイスを選ぶ
3. ウィンドウシステムからサーフェスをもらう
4. スワップチェインを作る
5. 論理デバイスを作る
6. 描画先のイメージを作る
7. コマンドバッファを作る
8. 必要なデータをGPUに送る
9. シェーダーモジュールを作る
10. ディスクリプタセットを作る
11. レンダーパスを作る
12. フレームバッファを作る
13. グラフィックスパイプラインを作る
14. コマンドバッファに必要なコマンドを積む
15. スワップチェインから次のイメージをもらう
16. コマンドをデバイスのキューに流す
17. イメージを表示可能にする

14 - 17はループする

## 抽象化指針を整理する

* ウィンドウズで動かす
* VisualStudioのプロジェクト毎に個別の表示を行いたい
	- リソースデータ(頂点データ、テクスチャなど)はプロジェクト毎に固定
	- プロジェクト内でリソースデータの更新は行わない（プロジェクト毎に固定の表示が行われる）
* 共通化できるものは共通化したい


### 疑問

* 複数パス
* 複数ドローコール
	- コマンドバッファに複数ドローを積み上げれば良い？


### プロジェクトを横断して共通化するもの

* Vulkanインスタンス作成
* 物理デバイス選択
* サーフェイス作成
* スワップチェイン作成
* 論理デバイス作成

# SimpleModelの基本的なフロー再確認

## VulkanBase

1. インスタンス生成・物理デバイスの選択
2. (デバッグビルドの場合は)デバッグメッセンジャーの設定
3. ウィンドウサーフェイスの作成
4. 論理デバイスの作成とキューファミリ設定
5. スワップチェーン作成
6. レンダーパスの作成
7. パイプラインキャッシュの作成
8. コマンドプールの作成
9. カラーバッファ・デプスバッファ・フレームバッファの作成
10. 同期オブジェクト(セマフォ)の作成
11. コマンドバッファのメモリアロケーション

## SimpleModel

1. モデルロード
2. 頂点ディスクリプタセットレイアウト作成
3. パイプライン準備

## 1. インスタンス作成・物理デバイスの作成

### インスタンス作成

Vulkanは[VkInstance](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkInstance.html)を通したAPIセッティングから始まります

* validation layers の設定
* アプリケーション情報([VkApplicationInfo](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkApplicationInfo.html))の設定
* インスタンス([VkInstance](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkInstance.html))の作成
  * 拡張機能リストの用意・設定も行う

### 物理デバイスの選択

接続されている物理デバイスのなかから最適なものを選択する

* 必要なキューファミリ（グラフィックス描画と表示）をサポートしているか
* デバイス拡張機能のサポート状況をチェック
* スワップチェーンサポートのチェック

## 2. (デバッグビルドの場合は)デバッグメッセンジャーの設定


## 3. ウィンドウサーフェイスの作成

サーフェイスはglfwの機能で作成する


## 4. 論理デバイスの作成とキューファミリ設定

* 必要なキューファミリ(のインデックス)を取得
* デバイスキュー作成情報の用意
* デバイス機能の設定
* デバイス拡張機能の設定

## 5. スワップチェーン作成

スワップチェーン作成に必要な情報を収集し、スワップチェーン([vkCreateSwapchainKHR](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCreateSwapchainKHR.html))とスワップチェーンで使用するイメージ([VkImage](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImage.html))の取得とイメージビュー([VkImageView](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImageView.html))の作成を行う

## 6. レンダーパスの作成

レンダーパスを作成する（詳細は割愛）

## 7. パイプラインキャッシュの作成

メモ
[VkPipelineCache](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkPipelineCache.html)

パイプラインキャッシュオブジェクトは、パイプライン構築結果をパイプライン間およびアプリケーション実行中に再利用できます。  
パイプライン間の再利用は、複数の関連するパイプラインを作成する時に同じパイプラインキャッシュオブジェクトを渡すことによって実現します。  
アプリケーション実行中の再利用は、アプリケーション1回の実行でパイプラインキャッシュコンテンツを再取得し、コンテンツの保持し、そしてそれらを使用してサブシークエント実行時にパイプラインキャッシュの事前初期化することで実現します  
パイプラインキャッシュオブジェクトのコンテンツは実装によって管理されます。  
アプリケーションはパイプラインキャッシュオブジェクトによって消費されるホストメモリの管理をすることができ、パイプラインキャッシュオブジェクトから取得したデータの総合を操作することができます。

[vkCreatePipelineCache](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkCreatePipelineCache.html)

## 8. コマンドプールの作成

コマンドプール([VkCommandPool](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkCommandPool.html))を作成する

## 9. カラーバッファ・デプスバッファ・フレームバッファの作成

### カラーバッファ

レンダリング結果を書き込むためのカラーバッファ([VkImage](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImage.html))とイメージビュー([VkImageView](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImageView.html))を作成する

### デプスバッファ

デプスを書き込むためのバッファ([VkImage](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImage.html))とイメージビュー([VkImageView](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkImageView.html))を作成する

### フレームバッファ

スワップチェーンイメージ毎にフレームバッファ([VkFramebuffer](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkFramebuffer.html))を作成する  

## 10. 同期オブジェクト(セマフォ)の作成

セマフォ([VkSemaphore](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkSemaphore.html))を作成する  
イメージ利用開始可能タイミングを同期するためのセマフォとレンダリング完了を同期するセマフォの２つを作成する

## 11. コマンドバッファのメモリアロケーション

スワップチェーンイメージ毎にコマンドバッファ([VkCommandBuffer](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkCommandBuffer.html))を用意し、コマンドプールからコマンドバッファをアロケーションする([vkAllocateCommandBuffers](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/vkAllocateCommandBuffers.html))

### Fence
フェンス([VkFence](https://www.khronos.org/registry/vulkan/specs/1.1-extensions/man/html/VkFence.html))をスワップチェーンイメージ毎に用意する  
このフェンスはCPU側でGPU描画処理完了を待機するために使用されます




## メモ

### 2019-10-15

具体的になにをするか  
* 設計考慮
* RenderPassがよくわからんが一旦パス

Vulkanフロー、やること
* インスタンス・デバイスの用意
* サーフェイス・スワップチェーン・イメージの用意
* RenderPassの用意
* グラフィックスパイプラインの用意
* フレームバッファ
* ディスクリプタセット
* コマンドバッファ

グラフィックスパイプライン
* ディスクリプタセットレイアウトを参照している

基本的に、ガワを先に作ってデータは最後に流し込むイメージ。道を先に作ってあとから荷物を運ぶような感じ。データフローの実装とデータの作成とデータの流し込みが分離しているので理解しづらい。

最初は多少冗長になってもいいかもしれない。
そこまで大きくする気も無いし。

mesh.cpp
* アセットデータロード
	- 頂点とかインデックスとかテクスチャとか
* ユニフォームバッファの準備
* ディスクリプタセットレイアウトの準備
* パイプラインの構築
* ディスクリプタプールのセットアップ
* ディスクリプタセットのセットアップ
* コマンドバッファの構築
* ループ処理
	- 描画処理
	- ユニフォームバッファの更新

## リレーションイメージ

### インスタンス・デバイス

[![Image from Gyazo](https://i.gyazo.com/03a237a8ad2f605ec7a2d98fe37edf65.png)](https://gyazo.com/03a237a8ad2f605ec7a2d98fe37edf65)

### サーフェイス・スワップチェーン・フレームバッファ

[![Image from Gyazo](https://i.gyazo.com/7a88ea830d8155cc5d34da6d46dd433c.png)](https://gyazo.com/7a88ea830d8155cc5d34da6d46dd433c)

### RenderPass

[06.4 Render passes](https://github.com/yoshimune/VulkanTutorial/wiki/06.4-Render-passes)参照

### Graphics Pipeline

[06.1 GraphicsPipeline Introduction](https://github.com/yoshimune/VulkanTutorial/wiki/06.1-GraphicsPipeline-Introduction)参照

### Command Buffer

[![Image from Gyazo](https://i.gyazo.com/5a579553e301cee88bba5c89643a7572.png)](https://gyazo.com/5a579553e301cee88bba5c89643a7572)

### draw frame

[![Image from Gyazo](https://i.gyazo.com/fdeb211572b6ee7f2375a9316d3ae6a7.png)](https://gyazo.com/fdeb211572b6ee7f2375a9316d3ae6a7)
