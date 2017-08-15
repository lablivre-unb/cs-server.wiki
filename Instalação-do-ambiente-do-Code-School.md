# Instalação do ambiente do Code School

**Atualize sua maquina**
```bash
$ apt-get update
```

**Instale o Python Index Package**
```bash
$ apt install python-pip python3-pip 
```

**Instale um ambiente virtual**
```bash
$ pip install virtualenv virtualenvwrapper
```

**Coonfigurando o ambiente**
```bash
$ gedit .bashrc
# Cole depois da ultima linha:
export WORKON_HOME=$HOME/.virtualenvs
export PROJECT_HOME=$HOME/Devel
source /usr/local/bin/virtualenvwrapper.sh
```

**Instale o sass**
```bash
$ apt-get install sass
```

**Instalando o elm**
```bash
$ npm install elm create-elm-app
```

**​Clone o repositório oficial​**
```
$ git clone https://github.com/lappis-unb/cs-server
$ cd cs-server
```



