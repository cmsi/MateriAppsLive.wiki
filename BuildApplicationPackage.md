# 各アプリケーションパッケージのビルド方法

## ALPS

1. source file package を作成 (alps-20140301-r7368等)
2. repository の config/debian/sid/changelog を修正
3. config/debian/sid を source file package の下の debian にコピー
4. dpkg-buildpackage -j4
