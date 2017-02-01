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
**Pronto**, nós já podemos sincronizar com o github. Agora você pode dar o **git pull** para enviar sua branch e continuar o trabalho