## Command Line Installs

Software and tools that you install via the command line. Not all of them are listed here. The main critical ones are listed here. The others ones are listed in a [gist](https://gist.github.com/byronmansfield/0d34447fcbd050f72a9e2a2e4883974c) which has links to the other individual manual compile from source gists.

### pip

If you have Python3 installed already (see the [Download to install docs](https://github.com/byronmansfield/dotfiles/wiki/MacOS-Download-Installs) for instructions on how to do this)

```
curl -O https://bootstrap.pypa.io/get-pip.py
python3 get-pip.py --user
```

Or follow the instructions for the aws cli in the next steps link

Yet another way you can install pip is through `easy_install` shown in [this article](https://hvops.com/articles/ansible-mac-osx/) like so:

```
sudo easy_install pip
```

### AWS cli

[AWS Official Install Instructions](https://docs.aws.amazon.com/cli/latest/userguide/cli-install-macos.html)

or if Python3 and pip3 are installed

```
pip3 install awscli --upgrade --user
```

### Oh-my-zsh

```
sh -c "$(curl -fsSL https://raw.github.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
```

or follow their instructions from their [official site](http://ohmyz.sh/)

### VIM 8

[gist compile from source instructions](https://gist.github.com/byronmansfield/e73ee8e12a85ae5c4793f30ced2b59ce)

### Tmux

I don't really recall how I installed it without `brew` but apparently I have. Here are a few links to get started

[https://howchoo.com/g/ytkwotvkztq/using-the-iterm-2-and-tmux-integration](https://howchoo.com/g/ytkwotvkztq/using-the-iterm-2-and-tmux-integration)

[http://fideloper.com/mac-vim-tmux](http://fideloper.com/mac-vim-tmux)

### HTOP

[install HTOP from source gist](https://gist.github.com/byronmansfield/6c558ecd1a9ac8c0270a63c4298000a9)

### Tig

[install tig from source gist](https://gist.github.com/byronmansfield/29ad3638014afd5356e3782b2247e32a)

### Tree

[install foo from source gist](https://gist.github.com/byronmansfield/27de6ea2b1a4e6a6f69f219daccc3cc6)

### Ansible

[ansible install](https://hvops.com/articles/ansible-mac-osx/)

Install with pip
```
sudo pip install ansible --quiet
```

### Keychain

[github repo](https://github.com/funtoo/keychain)
[official website](https://www.funtoo.org/Welcome)
[release download page](https://github.com/funtoo/keychain/releases)

### Password Store

[gist compile from source instructions](https://gist.github.com/byronmansfield/435bd98993ccfc8a532e44a3f2558473)

### Keep

```
pip install keep
```

[keep - hackernoon](https://hackernoon.com/keep-a-personal-shell-command-keeper-dac3ab488626)

[keep - github](https://github.com/Orkohunter/keep)

### Netcat

[netcat - gist](https://gist.github.com/byronmansfield/b5ef771531e2c301f06bc3b201d0e716)

### Homebrew

Before installing anything with `brew install foo` please check the long list of how to compile and install from source on mac found in [this gist](https://gist.github.com/byronmansfield/0d34447fcbd050f72a9e2a2e4883974c)

```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

or read on their [official site](https://brew.sh/)

### goreleaser

```
go get github.com/goreleaser/goreleaser
```

or check out other alternatives [here](https://goreleaser.com/)

### Todo list cli tool

[Website with download](http://todolist.site/)

or 

```
go install github.com/gammons/todolist
```

### Arch + Deluge + Split tunnel VPN docker container

```
docker pull binhex/arch-delugevpn
```

[github repo](https://github.com/binhex/arch-delugevpn)

### Tor cli

```
git clone https://git.torproject.org/tor.git
```

I don't have the details right now, you will have to research this, it's like the compile from source `./configure`, `make`, and `make install`

### Torsocks

```
git clone https://git.torproject.org/torsocks.git
```

Don't forget to check out torify as well

### FFMPEG

Instructions of how to compile it from source is [here](https://trac.ffmpeg.org/wiki/CompilationGuide/macOS)
