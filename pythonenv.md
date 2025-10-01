# MateriApps LIVE! における Python 環境設定

\[[English](pythonenv-en)/日本語\]

## 概要

MateriApps LIVE! (最近のDebianやUbuntu)の標準環境では、ユーザが `pip3 install` により追加パッケージをインストールすることはできない。追加のパッケージをインストールするためには 仮想環境を作成する必要がある。  

仮想環境を利用することで、システム全体に影響を与えることなく、自分専用の環境を安全に準備できる。以下、仮想環境の作成方法として以下の二つを紹介する。  

- [venv仮想環境](#1-venv-%E4%BB%AE%E6%83%B3%E7%92%B0%E5%A2%83)
    - MateriApps LIVE! に標準でインストールされている Python を利用する
    - Pythonのバージョンを特に切り替える必要がない場合に推奨する

- [Miniforge仮想環境](#2-miniforge-%E4%BB%AE%E6%83%B3%E7%92%B0%E5%A2%83)
    - 複数の異なる Python バージョンを使い分けたい場合に有効である
    - conda コマンドにより柔軟に環境を管理できる

---

## 1. venv 仮想環境

### 手順

1. 仮想環境の作成
   ```bash
   python3 -m venv $HOME/venv-example
   ```
   * `venv-example` は任意の名前に置き換えてよい。  

2. 仮想環境の有効化
   ```bash
   source $HOME/venv-example/bin/activate
   ```

3. パッケージのインストール
   ```bash
   pip install パッケージ名
   ```
   - `pip3` でもよい。  
   - `requirements.txt` がある場合：  
     ```bash
     pip install -r requirements.txt
     ```

4. Python の実行
   ```bash
   python スクリプト名
   ```
   - `python3` でもよい。  

5. 仮想環境の終了
   ```bash
   deactivate
   ```

6. 仮想環境の削除
   ```bash
   rm -rf $HOME/venv-example
   ```

---

## 2. Miniforge 仮想環境

### 手順

1. Miniforge のインストール
   ```bash
   cd $HOME
   curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
   bash Miniforge3-$(uname)-$(uname -m).sh -b
   rm -f Miniforge3-$(uname)-$(uname -m).sh
   ```

2. Miniforge の有効化
   ```bash
   source $HOME/miniforge3/bin/activate
   ```

3. 仮想環境の作成（例：Pythonバージョン3.9）
   ```bash
   conda create -n py39 python=3.9
   ```

4. 仮想環境の有効化
   ```bash
   conda activate py39
   python --version   # 3.9 であることを確認
   ```

5. パッケージのインストール
   ```bash
   conda install パッケージ名
   ```
   - `requirements.txt` がある場合：  
     ```bash
     conda install --file requirements.txt
     ```

6. 仮想環境の終了
   ```bash
   conda deactivate
   ```

7. 仮想環境の一覧表示
   ```bash
   conda info -e
   ```

8. 仮想環境の削除（例：py39）
   ```bash
   conda env remove --name py39
   ```

