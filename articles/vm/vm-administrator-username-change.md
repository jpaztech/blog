---
title: Azure Windows VM のビルトイン Administrator アカウントの名前変更および無効化について
date: 2022-12-22 00:00:00
updated: 2026-04-09 12:00:00
tags:
  - VM
  - Windows
  - HowTo
---

こんにちは、Azure テクニカル サポート チームです。  
Azure VM (Windows OS) 作成時には、OS 内で “ビルトイン Administrator” として 管理者アカウント のユーザー名をご指定いただくことになりますが、こちらのユーザー名の変更が可能であるかとのお問い合わせをいただくことがあります。  
本記事ではそのユーザー名を OS 上から変更する方法および関連の留意事項についてご案内します。  

> [!TIP]
> こちらの記事では変更について解説させていただいておりますが、別のアカウントを作成して、VM 作成時のビルトイン Administrator アカウントを無効化することも可能です。  
> なお、ビルトイン Administrator アカウントは以下のドキュメントに記載の通り削除は叶いませんものとなります。  
> [https://learn.microsoft.com/ja-jp/windows/security/identity-protection/access-control/local-accounts#administrator](https://learn.microsoft.com/ja-jp/windows/security/identity-protection/access-control/local-accounts#administrator)

---

## 変更対象

本記事にて案内しております手順は、以下のように作成されたユーザーを後から変更するものとなります。

■ 確認例 - Azure ポータル画面
![](./vm-administrator-username-change/vm-administrator-username-change-01.png)
※ Azure VM の管理者アカウントのユーザー名として、azureadmin を指定します。

■ 確認例 - OS 上の画面
![](./vm-administrator-username-change/vm-administrator-username-change-02.png)
※ Windows OS のビルトイン Administrator として azureadmin のユーザーが生成されます。  
※ こちらのユーザー名の変更に関しまして、以下にご案内します。  

## 管理者アカウント ユーザー名を変更する

管理者アカウントのユーザー名は従来の Windows の動作のように Windows の [コンピューターの管理] で変更が可能です。  
詳細手順に関しましては以下をご確認ください。

## ■ 手順

### 1. 現在の管理者 (ビルドイン Administrator) のユーザー名を確認します。

1-1. 画面左下側の Windows アイコンを右クリックし、[コンピューターの管理] を開きます。
![](./vm-administrator-username-change/vm-administrator-username-change-03.png)

1-2. [ローカル ユーザーとグループ] - [ユーザー] を選択し、"Built-in account for administering the computer" にて 該当するユーザー名を確認します。
![](./vm-administrator-username-change/vm-administrator-username-change-04.png)
※ この例では、[azureadmin] になります。

### 2. 管理者のユーザー名を変更します。

2-1. 当該名前を右クリックし、[名前の変更] をクリックします。
![](./vm-administrator-username-change/vm-administrator-username-change-05.png)

2-2. ご希望のユーザー名を入力し、変更が可能です。
![](./vm-administrator-username-change/vm-administrator-username-change-06.png)
※ この例では、[azureadminnew] に変更しました。

## ユーザー名変更の影響および対処について

Windows OS のユーザーにつきましては、[C:\ユーザー] 配下にユーザー名でフォルダーが作成されますが、上記の手順で管理者のユーザー名をご変更いただいた際に、フォルダーの名前が自動で変更される動作はありません。  
フォルダ名とログオン ユーザー名が異なっていても通常は問題ないためご放念いただく形となりますが、お客様でご利用のアプリケーションでの影響はご自身にてご確認をお願い申し上げます。

## 管理者アカウント名の注意事項

ユーザー名をご指定いただく際の注意事項に関しましては、以下のドキュメントにてご案内しております。  
詳細内容をご確認いただいた上で、変更する名前をご決定いただけますようお願い申し上げます。

> ご参考) [VM を作成する際のユーザー名の要件は何ですか。](https://learn.microsoft.com/ja-jp/azure/virtual-machines/windows/faq#vm----------------------)
> --- 抜粋 ---
> ユーザー名は最大 20 文字の長さまで指定できますが、末尾を句点 (".") にすることはできません。  
> 次のユーザー名を指定することはできません。

一方で、VM 作成後にゲスト OS 上の操作でユーザー名を変更した場合には、Azure としての制約が適用されないため、上記の要件以外のユーザー名を指定しても OS の動作は可能です。

ただし、Azure VM 作成時に登録する管理者アカウントは、Azure Portal からそのパスワードをリセットする機能がありますが、ドキュメントに記載のユーザー名の要件に従っていない場合にはそのユーザー名を指定したリセット操作が不可になりますため、その点ご留意くださいますようお願いします。

## 管理者アカウントの追加

なお、 VM 構築後にゲスト OS 上の操作にて Administrator ユーザーを追加で作成いただくことも Azure としての制約はなく、ご利用いただける方法となります。

ただし、ゲスト OS 上で "Administrator" ユーザーを作成いただいた場合に関しましても、Azure Portal にて当該ユーザーのパスワード リセットの操作は叶いませんので、その点についてご留意くださいますようお願いします。

本稿が皆様のお役に立てれば幸いです。
