<a name="readme-top"></a>

[JA](README.md) | [EN](README_en.md)

[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![License][license-shield]][license-url]

# AWS Small House World

![Gazebo01](docs/images/gazebo_01.png)

<!-- 目次 -->
<details>
  <summary>目次</summary>
  <ol>
    <li>
      <a href="#概要">概要</a>
    </li>
    <li>
      <a href="#環境構築">環境構築</a>
      <ul>
        <li><a href="#環境条件">環境条件</a></li>
        <li><a href="#インストール方法">インストール方法</a></li>
      </ul>
    </li>
    <li><a href="#実行方法">実行方法</a></li>
    <li><a href="#写真立ての写真を差し替える方法">写真立ての写真を差し替える方法</a></li>
    <li><a href="#ライセンス">License</a></li>
  </ol>
</details>


<!-- 概要 -->
## 概要
本パッケージは，AWSにより提供される家庭環境のWorldやモデルをGazebo Sim上にインポートし起動します．


<!-- セットアップ -->
## セットアップ

ここで，本レポジトリのセットアップ方法について説明します．

<p align="right">(<a href="#readme-top">上に戻る</a>)</p>


### 環境条件

まず，以下の環境を整えてから，次のインストール段階に進んでください．

| System  | Version |
| --- | --- |
| Ubuntu | 22.04 (Jammy Jellyfish) |
| ROS    | Humble Hawksbill |
| Python | 3.10 |
| Gazebo | Fortress |

> [!NOTE]
> `Ubuntu`や`ROS`のインストール方法に関しては，[SOBITS Manual](https://github.com/TeamSOBITS/sobits_manual#%E9%96%8B%E7%99%BA%E7%92%B0%E5%A2%83%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)に参照してください．

<p align="right">(<a href="#readme-top">上に戻る</a>)</p>


### インストール方法

**AWS Small House Worldを使用するローカル環境，またはDockerコンテナ内でのセットアップ内容**
1. ROSの`src`フォルダに移動します．
    ```sh
    $ cd ~/colcon_ws/src/
    ```

2. 本レポジトリをcloneします．
    ```sh
    $ git clone -b humble-devel https://github.com/TeamSOBITS/aws_small_house_world
    ```
3. パッケージをコンパイルします．
    ```sh
    $ cd ~/colcon_ws/
    $ colcon build --symlink-install
    $ source ~/colcon_ws/install/setup.sh
    ```
4. `source install/setup.bash`で本パッケージの`models/`が`GZ_SIM_RESOURCE_PATH`に追加されます（環境フック）．`~/.bashrc`への追記は不要です．

<!-- 実行・操作方法 -->
## 実行方法

1. Small House WorldモデルをGazebo Sim上で起動します．
    ```sh
    $ ros2 launch aws_small_house_world small_house.launch.py
    ```

## 写真立ての写真を差し替える方法

写真立てモデルでは2つのテクスチャを使用しています:
 - `aws_portraitA_01.png` - フレームのテクスチャ
 - `aws_portraitA_02.png` - 写真のテクスチャ

写真を変更するには，`aws_portraitA_02.png` ファイルを置き換える必要があります．
新しい画像は，差し替える元の画像と同じアスペクト比にすると最もきれいに表示されます．

以下は，ポートレートの種類ごとの解像度データと photos/ 内のカスタム画像を示す表です．

<details>
<summary>ポートレートモデル</summary>

| Portrait Model | Resolution | Photo |
| --- | --- | --- |
| DeskPortraitA_01 | 650x1024 | |
| DeskPortraitA_02 | 650x1024 | doug |
| DeskPortraitB_01 | 650x1024 | |
| DeskPortraitB_02 | 650x1024 | |
| DeskPortraitC_01 | 1024x1024 | |
| DeskPortraitC_02 | 1024x1024 | |
| DeskPortraitD_01 | 1024x1024 | |
| DeskPortraitD_02 | 1024x1024 | |
| DeskPortraitD_03 | 1024x1024 | |
| DeskPortraitD_04 | 1024x1024 | ray |
| PortraitA_01 | 700x1024 | tim |
| PortraitA_02 | 700x1024 | anamika |
| PortraitB_01 | 700x1024 | renato |
| PortraitB_02 | 700x1024 | brandon |
| PortraitB_03 | 700x1024 | miaofei |
| PortraitC_01 | 650x1024 | sean |
| PortraitD_01 | 1024x450 | |
| PortraitD_02 | 1024x450 | |
| PortraitE_01 | 700x1024 | maggie |
| PortraitE_02 | 700x1024 | iftach |

</details>


## ライセンス

本ソフトウェアは，MIT Licenseの下で提供されています．[LICENSE](license-url)を確認してください．


現時点のバッグや新規機能の依頼を確認するために[Issueページ][issues-url] をご覧ください．


<!-- 参考文献 -->
## 参考文献

* [Gazebo Sim](https://gazebosim.org)
* [aws-robomaker-small-house-world](https://github.com/aws-robotics/aws-robomaker-small-house-world)


<p align="right">(<a href="#readme-top">上に戻る</a>)</p>

<!-- MARKDOWN LINKS & IMAGES -->
<!-- https://www.markdownguide.org/basic-syntax/#reference-style-links -->
[contributors-shield]: https://img.shields.io/github/contributors/TeamSOBITS/aws_small_house_world.svg?style=for-the-badge
[contributors-url]: https://github.com/TeamSOBITS/aws_small_house_world/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/TeamSOBITS/aws_small_house_world.svg?style=for-the-badge
[forks-url]: https://github.com/TeamSOBITS/aws_small_house_world/network/members
[stars-shield]: https://img.shields.io/github/stars/TeamSOBITS/aws_small_house_world.svg?style=for-the-badge
[stars-url]: https://github.com/TeamSOBITS/aws_small_house_world/stargazers
[issues-shield]: https://img.shields.io/github/issues/TeamSOBITS/aws_small_house_world.svg?style=for-the-badge
[issues-url]: https://github.com/TeamSOBITS/aws_small_house_world/issues
[license-shield]: https://img.shields.io/github/license/TeamSOBITS/aws_small_house_world.svg?style=for-the-badge
[license-url]: LICENSE