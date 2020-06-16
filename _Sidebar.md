# Contents
[はじめに](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki#%E3%81%AF%E3%81%98%E3%82%81%E3%81%AB)
 - [G-CAT Workflow のワークフロー](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki#g-cat-workflow-%E3%81%AE%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%95%E3%83%AD%E3%83%BC)

[使い方](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki#%E4%BD%BF%E3%81%84%E6%96%B9)
 - [インストール方法](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki#%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E6%96%B9%E6%B3%95)
 - [サンプルシート (.csv) の記入方法](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki#%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%82%B7%E3%83%BC%E3%83%88-csv-%E3%81%AE%E8%A8%98%E5%85%A5%E6%96%B9%E6%B3%95)
    * [germline テンプレート](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki/Sample_sheet_template#germline)
    * [somatic テンプレート](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki/Sample_sheet_template#somatic)
    * [rna テンプレート](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki/Sample_sheet_template#rna)
 - [設定ファイル (.cfg) の記入方法](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki#%E8%A8%AD%E5%AE%9A%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB-cfg-%E3%81%AE%E8%A8%98%E5%85%A5%E6%96%B9%E6%B3%95)
 - [実行方法](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki#%E5%AE%9F%E8%A1%8C%E6%96%B9%E6%B3%95)
 - [再実行時に実行されるジョブ]()

[開発者向けページ](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki/Developer)
 - [ディレクトリ構成](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki/%E9%96%8B%E7%99%BA%E8%80%85%E5%90%91%E3%81%91%E3%83%9A%E3%83%BC%E3%82%B8#%E3%83%87%E3%82%A3%E3%83%AC%E3%82%AF%E3%83%88%E3%83%AA%E6%A7%8B%E6%88%90)
 - [ワークフロー編集における基本的な考え方](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki/Developer#%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%95%E3%83%AD%E3%83%BC%E7%B7%A8%E9%9B%86%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E8%80%83%E3%81%88%E6%96%B9)
 - [既存のステージを仕様変更する](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki/Developer#%E6%97%A2%E5%AD%98%E3%81%AE%E3%82%B9%E3%83%86%E3%83%BC%E3%82%B8%E3%82%92%E4%BB%95%E6%A7%98%E5%A4%89%E6%9B%B4%E3%81%99%E3%82%8B)
 - [既存のワークフローに対し新しいステージを追加する](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki/Developer#%E6%97%A2%E5%AD%98%E3%81%AE%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%95%E3%83%AD%E3%83%BC%E3%81%AB%E5%AF%BE%E3%81%97%E6%96%B0%E3%81%97%E3%81%84%E3%82%B9%E3%83%86%E3%83%BC%E3%82%B8%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)
 - [新しいワークフローを追加する](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki/Developer#%E6%96%B0%E3%81%97%E3%81%84%E3%83%AF%E3%83%BC%E3%82%AF%E3%83%95%E3%83%AD%E3%83%BC%E3%82%92%E8%BF%BD%E5%8A%A0%E3%81%99%E3%82%8B)
 - [TIPS](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki/Developer#tips)
 - [TODO](https://github.com/ncc-ccat-gap/GCATWorkflow/wiki/Developer#todo)


