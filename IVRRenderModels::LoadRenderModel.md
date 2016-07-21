[原文](https://github.com/ValveSoftware/openvr/wiki/IVRRenderModels::LoadRenderModel)

`bool LoadRenderModel(const char *pchRenderModelName, RnederModel_t *pRenderModel)`

アプリケーションで使用するためのレンダーモデルを読み込みます。

 - `pchRenderModelName` - ロードするレンダーモデルの名前
 - `RenderModel_t *pRenderModel` - レンダーモデルを受け取る構造体

###詳細

アプリケーションで使用するためのレンダーモデルを読み込みます。pchRenderModelNameはProp_RenderModelName_Stringプロパティか、ディスク上のレンダーモデルの絶対パス名からレンダーモデルの名前を指定します。

呼び出しに使ったレンダーモデルは`VR_Shutdown()`が呼び出されるか、`FreeRenderModel()`が呼び出されるまで有効となります。アプリケーション終了時はレンダーモデルに対して`FreeRenderModel()`を呼び出しメモリを解放します。

このメソッドで`false`が帰って来た場合は、モデルのロードに失敗したということです。

このAPIはスタート時やトラッキングデバイスが接続されたり切断されたりしたときに呼ばれる機能を含んでいます。もし毎フレーム呼び出すようなことをするとパフォーマンスに影響を及ぼす可能性があります。

###レンダーフレーム構造体

未記述