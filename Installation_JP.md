# インストール

**[English](Installation)**

## Git URL（推奨）

```
https://github.com/cushionA/ObjectDataContainer.git#package
```

1. **Window > Package Manager** を開く
2. **+** > **Add package from git URL...** をクリック
3. 上記のURLを貼り付け
4. **Add** をクリック

## 動作要件

| 依存パッケージ | 最低バージョン |
|------------|----------------|
| Unity | 6000.0 以上 |
| Burst | 1.8.23 以上 |
| Collections | 2.4.3 以上 |
| Mathematics | 1.3.2 以上 |

依存パッケージはPackage Managerにより自動的に解決されます。

## インストール確認

インストール後、以下を確認してください:
1. Consoleにコンパイルエラーがないこと
2. スクリプトで `ODC.Runtime` 名前空間が使えること
3. `[ContainerSetting]` 属性が認識されること（`ODC.Attributes` から提供）

## アップデート

最新版に更新するには、パッケージを削除して再度Git URLから追加するか、Package Managerの **Update** ボタンを使用してください。
