# Como contribuir

## Contribuição via código

Para contribuir via código com este repositório é importante conhecer como o **git** funciona e como o **Merge Request Flow**. Basicamente o merge request flow trabalha com branchs (ramificações) e com a integração dessas branchs com o seu código.

Ai vão algumas dicas de como trabalhar com o git e evitar dores de cabeças nas horas de integrar seu código com o dos outros colegas.


* Se você já tiver uma cópia, é importante SEMPRE que antes de trabalhar, você atualize sua branch **master**.
```bash
git checkout master && git pull
```

*  Suponha que você vai implementar a funcionalidade de "criar tela de login". Então você cria uma branch a partir da master com o nome de sua funcionalidade.
```bash
git checkout -b AdicionarTelaDeLogin
```
* Pronto agora você já pode começar a desenvolver o seu código normalmente. E a medida que você for trabalhando, deverá gerar commits **atômicos** para cada grupo de funcionalidades que você desenvolver.

* É importante que durante o desenvolvimento você rode os testes para saber se algo está quebrado ou não.

* Quando terminar o desenvolvimento basta enviar o seu código para o repositório, observar se os testes vão passar e criar o merge request.
```bash
git push --set-upstream origin AdicionarTelaDeLogin
```
**Atenção: Os seus commits nunca devem ser feitos diretamente na MASTER**

## Só código?
É de suma importância que todos os envolvidos com o projeto possam contribuir de alguma maneira. A contribuição não precisa ser apenas via código, você também pode criar issues, sugerir maneiras de realizar procedimentos e dar dicas de implementação e arquitetura.


## Link informativo sobre o Gitlab Flow
- https://about.gitlab.com/2014/09/29/gitlab-flow/
