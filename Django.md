# 導入
django startproject config .
で立ち上げ、
django startapp (アプリ名）　.
でアプリを立ち上げ。

# homePageの作成
Base となるアプリの中にtemplateフォルダを作成
templateフォルダはクラスベースドビュー使用時にDjangoが勝手に読み込みを行う。
その中にBaseアプリのフォルダを作成し、home.htmlを作成する。
※このように分ける理由
　後々他のアプリ（例えばユーザーページ）を作成するときに、それぞれにHOMEのページを作成するが、どれがどのHOMEページかわかりやすくするため。