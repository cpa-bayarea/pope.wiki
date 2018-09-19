# POPE 
  
Portal de Pesquisas para o Tribunal de Justiça do Distrito Federal e Territórios (TJDFT)

# Sobre o Projeto

O Portal tem a finalidade de facilitar o acesso a determinadas informações sobre serviços do GDF para a comunidade.

> O Projeto de Pesquisa se encontra ainda em fase de desenvolvimento e por isso pode apresentar alguns bugs de aplicação. Este projeto esta sob licença e supervisão  da CPA BAY-AREA IESB OEST (http://bayareacpa.com.br/).

### Ferramentas Utilizadas

* [Python3] - Linguagem principal do sistema;
* [Django] - framework para o backend (parte de administração do portal, responsável pela manipulação dos dados);
* [Materialize] - para o frontend (parte visual do software);
* [Nginx] - ferramenta responsável por fornecer as informações ao portal;
* [Postgresql] - Banco de Dados;
* [GitHub] - Repositório de Dados, onde está alocado o código fonte do sistema.

# Instalação

Para fazer o clone do projeto
 
```bash
git clone https://github.com/cpa-bayarea/pope.git
```

## Virtualenv

O virtualenv do python isola as dependências de cada `ambiente` criado por ele, aconselha-se seu uso para esse projeto.
```bash
cd /path/to/project
virtualenv env
source env/bin/activate
```

> Ver mais: [virtualenv](https://virtualenv.pypa.io/en/stable/)


## Para instalar as dependências do projeto

```bash
./setup.py install
pip3 install -r requirements.txt
```

## Para rodar a aplicação local

A aplicação, por default, fica disponível em `localhost:8000`

```bash

cd /path/to/project

./manage.py runserver

```

## Para rodar os testes

```bash

cd /path/to/project

./manage.py test
```


   [Python3]: <https://www.python.org/>
   [Django]: <https://www.djangoproject.com/>
   [Bootstrap]: <https://getbootstrap.com/>
   [Materialize]: <https://materializecss.com/>
   [Nginx]: <https://www.nginx.com/resources/wiki/>
   [Postgresql]: <https://www.postgresql.org/>
   [GitHub]: <https://github.com/cpa-bayarea/pope>

   [PlDb]: <https://github.com/joemccann/dillinger/tree/master/plugins/dropbox/README.md>
   [PlGh]: <https://github.com/joemccann/dillinger/tree/master/plugins/github/README.md>
   [PlGd]: <https://github.com/joemccann/dillinger/tree/master/plugins/googledrive/README.md>
   [PlOd]: <https://github.com/joemccann/dillinger/tree/master/plugins/onedrive/README.md>
   [PlMe]: <https://github.com/joemccann/dillinger/tree/master/plugins/medium/README.md>
   [PlGa]: <https://github.com/RahulHP/dillinger/blob/master/plugins/googleanalytics/README.md>
