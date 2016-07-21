原文 : [API Documentation](https://github.com/ValveSoftware/openvr/wiki/API-Documentation)

原文のすべてを訳しているわけではありません。

#概要


#初期化と終了処理

##初期化

初期化は手動で行う必要があります。初期化APIと`vr::IVRSystem`インターフェースの呼び出しには`vr::VR_Init`関数を用います。
終了時はハードウェアの切断とインターフェースの開放のため`vr::VR_Shutdownを呼び出します。

    vr::IVRSystem *vr::VR_Init(vr::HmdError *peError, vr::EVRApplicationType eApplicationType);

 - `vr::HmdError` - 初期化時のエラーが入る。エラーについては別記事（未作成）
 - `eApplicationType` - アプリケーションの種別
  - `VRApplication_Scene` - 3D描画のアプリケーション
  - `VRApplication_Overlay` - ダッシュボード、オーバーレイを用いたアプリケーション
  - `VRApplication_Background` - SteamVRを用いないアプリケーション。VR_Init呼び出し時に起動していない場合は`VR_initError_Init_NoserverForBackgroundApp`エラーが出て失敗します（？）
  - `VRApplication_Utility` - VR機器がない状態でも開始できる。その場合（？）`IVRSettings`と`IVRApplications`のインターフェースのみ提供される。インストーラのようなアプリケーションに使用する

これの返り値が`vr::IVRSystem`のポインタになるのでそこからゲームがOpenVR APIの機能を呼び出せます。何らかの失敗があった場合は返り値にNULLが帰って来て、エラーコードががpeErrorに格納されます。なお、エラーがなかった場合はpeErrorには`vr::VRInitError_None`が入ります。

##終了処理

    void vr::VR_Shutdown()

で終了処理がなされます。