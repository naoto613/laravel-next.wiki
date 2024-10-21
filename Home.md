
Node.js v12.9 以降（LTS 推奨）を下記のいずれかの方法でインストールしてください。

- [asdf](https://github.com/asdf-vm/asdf) + [asdf-nodejs](https://github.com/asdf-vm/asdf-nodejs) を使用してインストール<details><summary>インストール方法詳細</summary><pre>
\$ git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.8.0
</pre><pre>
// bash
$ echo -e '\n. $HOME/.asdf/asdf.sh' >> ~/.bash_profile
$ echo -e '\n. $HOME/.asdf/completions/asdf.bash' >> ~/.bash_profile
$ source ~/.bash_profile
<br />// zsh
% echo -e '\n. $HOME/.asdf/asdf.sh' >> ~/.zshrc
% echo -e '# append completions to fpath' >> ~/.zshrc
% echo -e 'fpath=(${ASDF_DIR}/completions $fpath)' >> ~/.zshrc
% echo -e '# initialise completions with ZSH compinit' >> ~/.zshrc
% echo -e 'autoload -Uz compinit' >> ~/.zshrc
% echo -e 'compinit' >> ~/.zshrc
% source ~/.zshrc
</pre><pre>
$ brew install coreutils
$ brew install gpg
</pre><pre>
$ asdf plugin-add nodejs https://github.com/asdf-vm/asdf-nodejs.git
$ bash ~/.asdf/plugins/nodejs/bin/import-release-team-keyring
</pre><pre>
// .tool-versionsに記載されたバージョンをインストール
$ asdf install
</pre>
</details>

* [公式サイト](https://nodejs.org/) からダウンロードしてインストール

ナース専科 転職「お友達紹介キャンペーン」の登録で紹介した方に3,000円分のギフト券をプレゼント！
（※）当社サービスのご紹介にあたり交通費や軽食など実費相当として
https://development.nursejinzaibank.com/entry/PC_3/?action=spor_introduce_line_id_thanks&friend_id=a06F6000008H2PkIAKCCDDE&sms_id=0055F000005vpwaABC12345
お電話でのご登録は0120-515-269　＜平日9:30〜18:30＞


累計登録者数100万人以上！

【ナース専科 転職】のご紹介を受けた方は、
以下のURLからご登録をお願いします。
http://127.0.0.1/entry/PC_3/?action=spor_introduce_line_id_thanks&friend_id=a06F6000007kd3IIAQABCDE&sms_id=005Ie000000lAagAAAAA
お電話でのご登録は0120-515-269　＜平日9:30〜18:30＞