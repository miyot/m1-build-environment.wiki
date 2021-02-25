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
`brew install pyenv`
`echo 'export PYENV_ROOT="$HOME/.pyenv"' >> ~/.zshrc`
`echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> ~/.zshrc`
`echo 'eval "$(pyenv init -)"' >> ~/.zshrc`
`source ~/.zshrc`