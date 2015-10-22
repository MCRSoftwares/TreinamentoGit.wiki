### Observações iniciais

```
<valor> - indicam que o argumento é obrigatório.
[valor] - indicam que o argumento é opcional.
```

### Baixando um repositório para sua máquina e acessando-o

```
git clone <link_do_repositório>
cd <nome_do_repositório>
```
Exemplo:

```
git clone git@github.com:MCRSoftwares/Projetao.git
cd Projetao
```

### Criando e acessando uma Branch (local)

```
git branch <nome_da_branch>
git checkout <nome_da_branch>
```

Ou, para criar e mudar para a nova branch:

```
git checkout -b <nome_da_branch>
```

Exemplo:

```
git branch PROJETAO-10
git checkout PROJETAO-10
```

Ou

```
git checkout -b PROJETAO-10 
```

### Removendo uma Branch (local)

```
git branch -d <nome_da_branch>
```

Exemplo:

```
git branch -d PROJETAO-10
```

### Baixando alterações do repositório

```
git pull [--ff-only] [origin <nome_da_branch>]
```

Exemplos:

```
git pull
git pull origin master
git pull origin develop
git pull --ff-only origin feature/PROJETAO-10
```

### Enviando alterações para o repositório

Repetir o comando abaixo para os arquivos que serão adicionados:

```
git add <caminho_e_nome_do_arquivo>
```

Ou, se for adicionar todos os arquivos alterados:

```
git add .
```

Faça um commit local:

```
git commit -m <mensagem_do_commit>
```

Envie para o repositório no GitHub:

```
git push [origin <nome_da_branch>]
```

### Mergear sua branch com a branch develop

```
git checkout <sua_branch>
git merge origin develop
```
