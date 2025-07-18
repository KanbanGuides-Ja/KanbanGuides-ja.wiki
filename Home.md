## 役割について

 * 翻訳ガーディアン（管理者）: [@tomoharunagasawa](https://github.com/tomoharunagasawa)
 * 翻訳者: 
 * 翻訳レビュアー: 


## フィードバックの仕方
 
翻訳プロジェクトは、少数にて実施および管理しますが、フィードバックはどなたでも行えます。
（以下は、現在の案であり、まだ実施を受け付けてはおりません）
 
 * ブランチ: [translation/add-ja-language](https://github.com/tomoharunagasawa/KanbanGuides-ja/tree/translation/add-ja-language) （mainではない）
 * Issues:
   * 誤字脱字、誤訳、読みやすさの改善案をIssueにて起票ください
     * 必ず該当箇所の行のリンクを添えてください
   * 起票いただいたIssueは必ずしも反映されるとは限らないことをご承知おきください

 * Pull Request:
   * Issueではなく、Pull Request (PR) で提供することもできます
   * リクエスト先は[translation/add-ja-language](https://github.com/tomoharunagasawa/KanbanGuides-ja/tree/translation/add-ja-language)ブランチです

## プロジェクト状況

  * [カンバン](https://github.com/users/tomoharunagasawa/projects/7)で管理しています

## 本家への反映

  * 本家への反映は、PRによって翻訳ガーディアンが実施します
    1. translation/add-ja-languageを本家にPR
      ```
       git add .
       git commit -m "Add {LANG} translation"
       git push origin translation/add-{LANG}-language
      ```
         - Go to your fork on GitHub
         - Click "New Pull Request"
         - Use title: "Add {Language Name} translation"
         - Include translation details in description
    2. 本家にて確認およびプレリリース環境へのデプロイ
    3. プレリリース環境にて確認（たぶん）
    4. 本家にて本番環境へデプロイ（リリース）




