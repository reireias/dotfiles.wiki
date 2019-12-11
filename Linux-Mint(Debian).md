## install ansible

```console
$ sudo apt install python-pip
$ pip install setuptools
$ pip install ansible
$ echo 'export PATH="${PATH}:${HOME}/.local/bin"' >> ~/.bashrc
$ source ~/.bashrc
```

## clone and exec make task

```console
$ mkdir ~/dev/src/github.com/reireias
$ git clone https://github.com/reireias/dotfiles ~/dev/src/github.com/reireias/dotfiles
$ cd ~/dev/src/github.com/reireias/dotfiles
$ make dotfiles && make dependencies
```

## setup for neovim

```console
# python
$ asdf plugin-add python
$ asdf install python 3.7.5
$ asdf global python 3.7.5
$ pip install pynvim

# Node.js
$ asdf plugin-add nodejs
$ bash ~/.asdf/plugins/nodejs/bin/import-release-team-keyring
$ asdf install nodejs 12.9.1
$ asdf global nodejs 12.9.1
$ npm i -g yarn

# start neovim and install plugins
$ vi
# set plugins
:UpdateRemotePlugin
```