1. homebrew install <br>
`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
1. nodejs install <br>
`brew install -v node yarn git gnupg`
1. pipenv install <br>
`brew install pipenv`
1. azure cli install <br>
`brew update && brew install azure-cli`
1. htop install <br>
`brew install htop`
1. pyenv install <br>
`brew install pyenv`<br>
`echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc`<br>
`echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc`<br>
`echo 'eval "$(pyenv init -)"' >> ~/.zshrc`<br>
`source ~/.zshrc`
1. zshrc 消した
`brew uninstall pipenv pyenv azure-cli python@3.9 python@3.8` <br>
homebrewでpipenv入れるとPythonは3.9系も入る
1. pipenv install <br>
`python3 -m pip install pipenv` <br>
`export PIPENV_VENV_IN_PROJECT=true` <br>
`export PATH="$PATH:/Users/$(username)/Library/Python/3.8/bin` <br>
pipenvのパスを通してvenv/ディレクトリをプロジェクト内に作るように変更
1. miniforge install <br>
`zsh Miniforge3-MacOSX-arm64.sh` <br>
プリインストールされたpythonではpandasを`pip install`不可(2021/03/04) <br>
miniforgeならpandas入る https://github.com/conda-forge/miniforge <br>
`conda config --set auto_activate_base false` <br>
terminal起動時に`conda activate base`が自動で実行されるのを防ぐ <br>
1. `brew install postgresql`


