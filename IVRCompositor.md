原文 : [IVRCompositor_Overview](https://github.com/ValveSoftware/openvr/wiki/IVRCompositor_Overview)

#概要

`vr::IVRCompositor`インターフェースはCompositeサブシステムへのアクセスを提供します。このCompositeにより描画系の処理が単純化され、歪み、予測、同期処理のほか細々した手堅いVR体験提供のために必須の問題の対応してくれます。

アプリケーションは[WaitGetPoses(リンク無し)]()を呼び出し、カメラ・トラッキングデバイスの処理、左右の視差分の差をレンダリングを実行し、最後にウィンドウ表示用の歪めていないテクスチャを[Submit](https://github.com/maretol/OpenVRTester/wiki/IVRCompositor::Submit)に渡します。

アプリケーションをウィンドウ表示するときは、右目でも左目でもいいのでレンダリング結果を再利用すべきあることを忘れてはいけません。

Example:

    SetGraphicsDevice
    while Running:
        WaitGetPoses
        Render Left and Right cameras
        Submit Left and Right render targets
        Update game logic

または、カメラを横切って1つのレンダーターゲット(render target)を共有してレンダリングしたい場合は以下のとおり

    SetGraphicsDevice
    while Running:
        WaitGetPoses
        Render(L)
        Submit(L)
        Render(R)
        Submit(R)
        Update game logic

アプリケーション終了時、または10フレーム以上たまったため（貯めるため？）Submitの呼び出しを停止する場合、何もないグリッドシーンへフェードバック(fade back)します。これはユーザーが非トラッキング空間にでてしまった場合におかしな動きが発生するのを避けるために導入します。すべてのアプリケーションがこのcompositeから切断すると、2秒後に自動的に終了処理がなされますが、開始時に --keepalive オプションを使用した場合は除きます。


_記述途中_