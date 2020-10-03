# Desenvolvendo
Utilizaremos o padrão de desenvolvimento conhecido como **Gitflow**. Ele é utlizado para padronizar o nome de nossas branchs assim como o fluxo de trabalho, para evitar conflitos e garantir uma harmonia durante o desenvolvimento.
Basicamente consiste em três etapas:
1- Baixar atualizações da branch de origem (geralmente apartir da develop);
2- Criar uma nova [Branch](#branches) relacionado com o que você pretende desenvolver;
3- Fazer o commit com uma mensagem clara do que está sendo feito;

> É recomendável que cada commit seja feito de forma objetiva e clara para facilitar o seu propósito e entendimento de suas alterações.

## Branches

As branches são as vertentes do código podendo conter códigos diferentes da sua branch original (branch master). Algumas delas podem ser criadas temporariamente para implementar ou corrigir alguma funcionalidade.

### Tipos de Branches

👑**master -** Branch primeira e principal de todos os projetos. Nela deverá a versão estável da aplicação.

👨🏻‍💻**develop -** Branch de desenvolvimento descendente da branch master. Nela será depositada as novas features criada pelos programadores. Quando houver uma versão estável poderar ser incuída na branch master (ação chamada de *merge*).

✨**feature/* -** Toda nova feature deverá ser criado uma nova branch descendente da develop com o nome iniciando com "feature/" (ex: feature/auth-page). Após ser desenvovida e testada poderá ser incluida na branch develop.

🐞**hot-fix/* -** Caso tenha alguma correção urgente de alguma funcionalidade presente na branch master, poderá ser criada uma nova branch descendente dela comecando com "hot-fix/" (ex: hot-fix/create-user)

# Workflow

### Baixar novo projeto

Siga as instruções do arquivo [README.md](https://github.com/flaviofilipe/bsi-ifba-backend/blob/master/readme.md) para configurar após a instalação.

```bash
git clone https://github.com/flaviofilipe/bsi-ifba-backend
```

### Utilize a branch develop

```bash
git checkout develop
```

### Crie uma nova branch para nova feature

```bash
git checkout -b feature/new-feature
```

### Adicione as alterações, faça o commit e envie para o Gitlab

```bash
git add . 
git commit -m "Description of changes"
git push origin feature/new-feature
```