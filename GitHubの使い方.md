### リポジトリのコピーをローカル作成する

GitHub 上にあるリモートのリポジトリをローカルにコピーするには、以下のようにする。

    $ git clone https://github.com/YoshiyukiYamauchi/mrtparse.git
    Cloning into 'mrtparse'...
    Username for 'https://github.com': ユーザ名
    Password for 'https://t2mune@github.com': パスワード
    remote: Counting objects: 18, done.
    remote: Compressing objects: 100% (16/16), done.
    remote: Total 18 (delta 3), reused 12 (delta 1)
    Unpacking objects: 100% (18/18), done.
    Checking connectivity... done
    $ cd mrtparse
    $ ls
    ChangeLog  LICENSE  README.md  examples/  mrtparse.py  setup.py

￼既に同じフォルダがある場合は、以下のようなエラーになる。

    $ git clone https://github.com/YoshiyukiYamauchi/mrtparse.git
    fatal: destination path 'mrtparse' already exists and is not an empty directory.

URL 間違いの場合は、以下のようなエラーになる。

    $ git clone https://github/YoshiyukiYamauchi/mrtparse.git
    Cloning into 'mrtparse'...
    fatal: unable to access 'https://github/YoshiyukiYamauchi/mrtparse.git/': Couldn't resolve host 'github'

認証失敗の場合は、以下のようなエラーになる。

    $ git clone https://github.com/YoshiyukiYamauchi/mrtparse.git Cloning into 'mrtparse'...
    Username for 'https://github.com': ユーザ名
    Password for 'https://t2mune@github.com': パスワード
    remote: Invalid username or password.
    fatal: Authentication failed for 'https://github.com/YoshiyukiYamauchi/mrtparse.git/'

### アカウントの設定を行う

リモートのリポジトリに書き込みを行うには、アカウントの設定を行う必要がある。 
なお、設定は、「$HOME/.gitconfig」に書き込まれる。

    $ git config --global user.email "メールアドレス" $ git config --global user.name "名前"
    $ cat $HOME/.gitconfig
    [user]
          email = メールアドレス
          name = ユーザ名

### リモートのリポジトリにファイルを追加する

ローカルのリポジトリにあるファイルをリモートにアップロードするには、以下のようにする。

    $ ls
    ChangeLog  LICENSE  README.md  examples/  setup.py  test.txt
    $ git add test.txt
    $ git commit -m "test.txt add"
    [master adc20f9] test.txt add
     1 file changed, 0 insertions(+), 0 deletions(-)
    create mode 100644 test.txt
    $ git push -u origin master
    Username for 'https://github.com': ユーザ名
    Password for 'https://t2mune@github.com': パスワード Counting objects: 4, done.
    Delta compression using up to 8 threads.
    Compressing objects: 100% (3/3), done.
    Writing objects: 100% (3/3), 1000.57 KiB | 0 bytes/s, done. Total 3 (delta 1), reused 0 (delta 0)
    To https://github.com/YoshiyukiYamauchi/mrtparse.git
       be7e003..adc20f9  master -> master
    Branch master set up to track remote branch master from origin.

￼アカウントの設定を行っていない場合は、以下のようなエラーになる。
￼￼￼

    $ git commit -m "test.txt add"
    *** Please tell me who you are.
    Run
      git config --global user.email "you@example.com"
      git config --global user.name "Your Name"
    to set your account's default identity.
    Omit --global to set the identity only in this repository.
    fatal: empty ident name (for <t2mune@gentoo-x86-64.(none)>) not allowed

### リポジトリにあるファイルを削除する

ローカルとリモートのリポジトリにあるファイルを削除するには、以下のようにする。


    $ git rm test.txt
    rm 'test.txt'
    $ ls
    ChangeLog  LICENSE  README.md  examples/  mrtparse.py  setup.py
    $ git commit -m "test.txt delete"
    [master 0ede5e3] test.txt delete
     1 file changed, 0 insertions(+), 0 deletions(-)
     delete mode 100644 test.txt
    $ git push -u origin master
    Username for 'https://github.com': ユーザ名
    Password for 'https://t2mune@github.com': パスワード Counting objects: 3, done.
    Delta compression using up to 8 threads.
    Compressing objects: 100% (2/2), done.
    Writing objects: 100% (2/2), 226 bytes | 0 bytes/s, done. Total 2 (delta 1), reused 0 (delta 0)
    To https://github.com/YoshiyukiYamauchi/mrtparse.git
       adc20f9..0ede5e3  master -> master
    Branch master set up to track remote branch master from origin.

既に削除済みの場合は、以下のようなエラーになる。

    $ git rm test.txt
    fatal: pathspec 'test.txt' did not match any files

### リモートのリポジトリの変更をローカルに反映

リモートのリポジトリの変更をローカルのリポジトリに反映させるには、以下のようにする。

    $ git pull
    Username for 'https://github.com': ユーザ名
    Password for 'https://t2mune@github.com': パスワード remote: Counting objects: 4, done.
    remote: Compressing objects: 100% (2/2), done. remote: Total 3 (delta 1), reused 3 (delta 1) Unpacking objects: 100% (3/3), done.
    From https://github.com/YoshiyukiYamauchi/mrtparse
       b2a9d03..ae6ad2a  master     -> origin/master
    Updating b2a9d03..ae6ad2a
    Fast-forward
     test.txt | Bin 0 -> 1024000 bytes
     1 file changed, 0 insertions(+), 0 deletions(-)
     create mode 100644 test.txt

既に最新の状態であれば、以下のようなメッセージが出力される。

    $ git pull
    Username for 'https://github.com': ユーザ名
    Password for 'https://t2mune@github.com': パスワード 
    Already up-to-date.

### ローカルのリポジトリの変更をリモートに反映

ローカルのリポジトリの変更をリモートのリポジトリに反映させるには、以下のようにする。

    $ git commit -a -m "コメント"
    [master f9d720b] change a format of BGP attribute objects
    1 file changed, 3 insertions(+)
    $ git push -u origin master
    Username for 'https://github.com': ユーザ名
    Password for 'https://t2mune@github.com': パスワード Counting objects: 13, done.
    Delta compression using up to 8 threads.
    Compressing objects: 100% (8/8), done.
    Writing objects: 100% (8/8), 2.24 KiB | 0 bytes/s, done. Total 8 (delta 4), reused 0 (delta 0)
    To https://github.com/YoshiyukiYamauchi/mrtparse.git
       f2afadb..f9d720b  master -> master
    Branch master set up to track remote branch master from origin.




￼￼￼￼