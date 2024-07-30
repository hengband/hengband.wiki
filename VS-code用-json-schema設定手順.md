##  VS Codeのダウンロード

以下から
https://code.visualstudio.com/download


## 作業フォルダを開く

File → Open Folderからgit cloneしたフォルダを選択

jsoncファイルはlib/edit/以下

schemaファイルはschema/以下にある

## 設定ファイルを開く

File →　Preferences →　Settingsを開き、WorkspaceタブのExtentionsからJSONを選択(又はworkspaceタブを選択し"json"で検索)

Edit in settings.jsonをクリックして設定ファイルの編集を開始する。

## settings.json記述例
> 
>
>     {
>        "json.schemas": [
>             {
>                 "fileMatch": ["/lib/edit/MonraceDefinitions.jsonc"],
>                 "url": "/Hengband/schema/MonraceDefinitions.schema.json"
>             },
>             {
>                 "fileMatch": ["/lib/edit/ArtifactDefinitions.jsonc"],
>                 "url": "/Hengband/schema/ArtifactDefinitions.schema.json"
>             },
>             {
>                 "fileMatch": ["/lib/edit/BaseitemDefinitions.jsonc"],
>                 "url": "/Hengband/schema/BaseitemDefinitions.schema.json"
>             },
>             {
>                 "fileMatch": ["/lib/edit/ClassMagicDefinitions.jsonc"],
>                 "url": "/Hengband/schema/ClassMagicDefinitions.schema.json"
>             },
>             {
>                 "fileMatch": ["/lib/edit/SpellDefinitions.jsonc"],
>                 "url": "/Hengband/schema/SpellDefinitions.schema.json"
>             }
>         ]
>     }
>
> 

## バリデーションが有効か確認する

正しくschemaが読み込まれていればプロパティにマウスを合わせると説明が表示される。

![image](https://github.com/hengband/hengband/assets/5705898/3f6e7ee2-ee9a-4cb1-ba75-5339e2cd34ef)

設定ファイルを更新した直後は反映されず、VS Codeの再起動が必要かもしれない。


