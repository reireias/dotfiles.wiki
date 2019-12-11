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
$ asdf plugin-add python
$ asdf install python 3.7.5
$ asdf global python 3.7.5
$ pip install pynvim
# start neovim and install plugins
$ vi
# set plugins
:UpdateRemotePlugin
```