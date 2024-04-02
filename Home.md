Welcome to the laravel-next wiki!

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