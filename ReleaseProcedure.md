# リリース手順
## リリースブランチの作成とテスト

* developブランチからリリースブランチを作成. 例)

   ```sh
   git checkout -b release-1.0 develop
   ```
* live/materiapps_versionにバージョン番号を設定し、commit
* MateriApps LIVE! (64bit, 32bit)を[ビルド](DebianLiveBuild)し、テスト・修正を行う
  - 必要であれば何度かBeta版 or RC (Release Candidate)を作成 & 公開する

## リリース

* README.mdをアップデート、commit
* materiappslive パッケージを更新
* OVA版、LTX版のREADME.htmlを更新
* バージョン番号の確認: 
* MateriApps LIVE! (64bit, 32bit)を[ビルド](DebianLiveBuild)
* OVAイメージを[作成](VirtualBoxOVABuild)
* 公開版ISOイメージ(64bit, 32bit)、OVA版、LTX版を作成、SourceForgeへアップロード
  - Webインターフェースでフォルダ(例: Release-1.0)を作成
  - rsync を使ってアップロード. 例) 

     ```sh
     rsync -avP -e ssh MateriAppsLive-* frs.sourceforge.net:/home/frs/project/materiappslive/Release-1.0
     ```
  - ISOイメージファイル名: MateriAppsLive-(バージョン)-(アーキテクチャ).hybrid.iso
  - リリースノート(README.md)をWebインターフェースを用いてアップロード
  - Default Download を変更

* masterにマージしtagを付ける. 例)

   ```sh
   git checkout master
   git merge --no-ff release-1.0
   git tag -a 1.0
   ```

* developにマージした後, リリースブランチを削除. 例)

   ```sh
   git checkout develop
   git merge --no-ff release-1.0
   git branch -d release-1.0
   ```
* githubにpush. 例)

   ```sh
   git push origin develop
   git push origin master
   git push origin 1.0
   git push origin :release-1.0
   ```
* MateriApps LIVE!メインページ(gh-pagesブランチ)をアップデート (ダウンロードリンクの修正も忘れずに)
* 収録アプリについて、MateriApps のアプリのタグを更新
* malive-tutorial/setup/setup.key を更新、setup.pdf を作成、slideshare にアップロード
* MateriAppsのニュース更新、Forum告知
* Twitterで告知
(* CMSI週間ニュースで告知)
* CCMSのウェブページのニュース

## Reference

* [Successful Git Branching Model](http://keijinsonyaban.blogspot.jp/2010/10/successful-git-branching-model.html)
