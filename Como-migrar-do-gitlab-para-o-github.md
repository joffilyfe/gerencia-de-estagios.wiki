O git trabalha com um esquema chamado remote, onde o remote é a indicação de qual servidor você usa para sincronizar os dados remotos.

Rode o comando abaixo para visualizar a sua origem remota
```bash
git remote -v
```
Você deve receber a informação que sua origem é igual a essa
```bash
origin https://gitlab.com/joffily/sistema-de-gerencia-de-estagios.git (fetch)
origin https://gitlab.com/joffily/sistema-de-gerencia-de-estagios.git (push)
```
Para que possamos utilizar o servidor do github nós precisamos deletar esse remote e adicionar um novo.
Para remover a nossa _origem_ utilizamos o comando
```bash
git remote remove origin
```
Agora adicionamos o novo
```bash
git remote add origin https://github.com/joffilyfe/gerencia-de-estagios.git
```
### Etapa importante

Se tentarmos agora rodar um git pull nós iremos receber a seguinte mensagem
```bash
git pull                                                                              master ✭ ✱ ◼
There is no tracking information for the current branch.
Please specify which branch you want to merge with.
See git-pull(1) for details.

    git pull <remote> <branch>

If you wish to set tracking information for this branch you can do so with:

    git branch --set-upstream-to=origin/<branch> master
```

Para resolver isso nós precisamos setar o upstream na branch master.
```bash
git checkout master
git branch --set-upstream master origin/master
git push -u origin master
```

**Pronto**, nós já podemos sincronizar com o github. Agora você pode dar o **git pull** para baixar os dados atualizados do servidor e continuar trabalhando.