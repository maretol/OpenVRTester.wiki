原文:[IVRCompositor::Submit](https://github.com/ValveSoftware/openvr/wiki/IVRCompositor::Submit)

表示するシーンテクスチャをアップデートする。`pBounds`がNULLだった場合は壊れていないテクスチャが使われます。

    OpenGL dirty state:
        glBindTexture

    virtual void submit(Hmd_Eye eEye, void* pTexture, Compositor_TextureBounds* pBounds) = 0;