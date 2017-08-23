# Configuração ambiente backend

**Atualize sua maquina**
```bash
$ apt-get update
```

**Instale o Python Index Package(pip)**
```bash
$ apt install python-pip python3-pip
```

**Instale um ambiente virtual**
```bash
$ pip install virtualenv virtualenvwrapper
```

**Coonfigurando o ambiente**
```bash
$ mkdir ~/.virtualenvs
$ echo "export WORKON_HOME=$HOME/.virtualenvs" >> ~/.bashrc
$ echo "export PROJECT_HOME=$HOME/Devel" >> ~/.bashrc
$ echo "source /usr/local/bin/virtualenvwrapper.sh" >> ~/.bashrc
```

**Instale o sass**
```bash
$ apt-get install sass
```

**Instale o redis-server**
```bash
$ apt-get install redis-server
```

**Crie um ambiente virtual**
```bash
# Use o nome que preferir, remova "<" e ">" quando for criar o seu ambiente
# EX: mkvirtualenv cspyenv -p /usr/bin/python3
mkvirtualenv <nome_do_ambiente> -p /usr/bin/python3
```

Agora sempre que for usar esse ambiente, basta fazer:
```bash
workon <nome_do_ambiente>
```

**Intalando pacotes do python**
Apos clonar cs-server, entre em sua pasta e execute:
> É necessário que se esteja na branch ng...

```bash
pip install -e .[dev]
pip install -r requirements.txt
pip install pandas
```

**Executando**
Estando na branch ng, basta usar o comando "inv"

```bash
inv db # Cria o banco e faz as migrações iniciais
inv run # inicia o servidor
```
