## 概要

Vagrantを使用し、CentOSのサーバを構築するスクリプトです。  
また、構築したサーバをServerspecを使用し、試験します。

## 使用方法

1. 「vagrant up」を実行します
2. 「rake spec」を実行します

## フォルダ構成

|フォルダ名|内容|
|--------- |---------------------------------|
|group_vars|グループ単位で使用する定数を定義する|
|host_vars |ホスト単位で使用する定数を定義する  |
|roles     |ロールを定義する                  |
|spec      |server specの試験項目を定義する    |

## Vagrant仕様時の注意点

Windowsで使用する場合、Hyper-Vをoffにすること。

```
# Hyper-V ON
bcdedit /set hypervisorlaunchtype auto

# Hyper-V OFF
bcdedit /set hypervisorlaunchtype off
```