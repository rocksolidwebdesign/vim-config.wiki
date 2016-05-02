If you are using Ubuntu, you will probably need to compile vim yourself if you want the latest version and wide scripting support.

Here are instructions for Ubuntu 16.04 Xenial. These instructions should mostly work on other flavors and versions like Mint or 14.04 Trusty.

## Setup

#### Remove default vim

Remove the version of vim installed by Ubuntu, if present.

```bash
sudo apt-get remove --purge 'vim*'
```

#### Scripting support

Install dependencies for Python, Perl, Ruby and tcl scripting.

```bash
sudo apt-get install libgtk-3-dev cscope python libpython-dev libpython3-dev python3 perl libperl-dev tcl tcl-dev tk tk-dev ruby ruby-dev
```

#### Lua scripting support

Required for plugins like `Neocomplete`.

Install Lua from source.

Detailed instructions [https://www.lua.org/manual/5.3/readme.html](https://www.lua.org/manual/5.3/readme.html)

NOTE: It is recommended to **NOT** install the lua 5.3 dev libs package from ubuntu or the `./configure` script will not properly recognize the version built from source.

NOTE: The `./configure` script only appears to work when **NOT** using dynamically linked lua.

```bash
wget https://www.lua.org/ftp/lua-5.3.2.tar.gz
tar -zxf lua-5.3.2.tar.gz
cd lua-5.3.2/
make linux
sudo make install
```

#### Lisp scripting support

Install Racket (formerly PLT Scheme) from source for lisp scripting integration.

See [https://download.racket-lang.org/](https://download.racket-lang.org/) for the latest source version.

```bash
# compile racket from source and install in --prefix=/usr/local
wget https://mirror.racket-lang.org/installers/6.5/racket-6.5-src.tgz
tar -zxf racket-6.5-src.tgz
cd racket-6.5

# recommended configure options if only using for vim integration
./configure --disable-futures --disable-places --disable-docs --disable-gracket --prefix=/usr/local
make
sudo make install # this might take a very long time
```

NOTE: Vim is currently incompatible with futures and places in Racke 5.x and greater. To ensure compatibility, you must build from source and disable these options.

NOTE: Installing to `/usr/local` seems already compatible with the vim `./configure` script out of the box.

WARNING: Compiling and installing Racket may take a *very* long time, up to 30 minutes, depending on your system speed. It is recommended to disable building of the docs and GUI unless you absolutely need them.

## Build and Install Vim

Download the vim source and compile.

```bash
git clone https://github.com/vim/vim.git
cd vim
make distclean && ./configure \
    --prefix=/usr \
    --with-features=huge \
    --enable-gui=gtk3 \
    --enable-cscope \
    --enable-pythoninterp=dynamic \
    --enable-python3interp=dynamic \
    --enable-tclinterp=dynamic \
    --enable-rubyinterp=dynamic \
    --enable-perlinterp=dynamic \
    --enable-luainterp \
    --with-lua-prefix=/usr/local \
    --enable-mzschemeinterp

make && sudo make install
```

NOTE If you would like to customize the configure command you may list all available options with:

```
./configure --help
```