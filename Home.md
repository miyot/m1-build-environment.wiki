1. homebrew install <br>
`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`
2. nodejs install <br>
`brew install -v node yarn git gnupg`
3. pipenv install <br>
`brew install pipenv`
4. azure cli install <br>
`brew update && brew install azure-cli`
5. htop install <br>
`brew install htop`
6. pyenv install <br>
`brew install pyenv`<br>
`echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc`<br>
`echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc`<br>
`echo 'eval "$(pyenv init -)"' >> ~/.zshrc`<br>
`source ~/.zshrc`
7. zshrc 消した
`brew uninstall pipenv pyenv azure-cli python@3.9 python@3.8` <br>
homebrewでpipenv入れるとPythonは3.9系も入る path上書きされて困るので削除 
8. pipenv install <br>
`python3 -m pip install pipenv` <br>
`export PIPENV_VENV_IN_PROJECT=true` <br>
`export PATH="$PATH:/Users/$(username)/Library/Python/3.8/bin` <br>
pipenvのパスを通してvenv/ディレクトリをプロジェクト内に作るように変更