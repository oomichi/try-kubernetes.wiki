Terraformもアレなため、AnsibleでIaCをする必要があった。
Azure AKSは簡単にIaCできたが、AWS EKSはいろいろと大変そうなのでココに整理する。

IAMの作成
---------

作業中: 既存のIAMがあったので本章は中断

EKSクラスタを作成する前に、そのためのIAMを作成する必要がある。
AnsibleでIAM作成を行う場合、community.aws.iam_role モジュールで行う。

このモジュールで問題となるのが必須パラメータ assume_role_policy_document である。
AssumeRole とは、AWS STS（Security Token Service）の一機能であり、IAMロールに設定した権限を一時的に使えるようにするためのToken（認証情報）を発行するものである。この一時的な認証情報は「アクセスキー」、「シークレットキー」、「セッショントークン」で構成される。

この AssumeRole 自体、Ansibleモジュール [[amazon.aws.sts_assume_role>https://docs.ansible.com/ansible/latest/collections/amazon/aws/sts_assume_role_module.html]] があるので、それを使って発行してみる。

