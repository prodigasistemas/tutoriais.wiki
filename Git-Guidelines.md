# Pródiga Git Guidelines

* Crie um feature branch para sua tarefa;
* Nomeie seus branchs usando - para separar palavras;

  ```Shell
  $ git checkout -b my-feature-branch
  ```

* Sempre que você precisar atualizar o upstream no seu feature branch, use rebase, a menos que outra pessoa esteja trabalhando no mesmo branch (nesse caso, discuta com a pessoa quando será o melhor momento para fazer rebase);

  ```Shell
  $ git checkout master
  $ git pull --rebase
  $ git checkout my-feature-branch
  $ git rebase master
  ```

* Quando mergear seu branch de volta para o master, tenha certeza de criar um commit de merge. Isso facilita a rastreabilidade, evita a perda de informação sobre a existência de um feature branch e facilita reverter funcionalidades adicionadas ao master. Execute o merge com o seguinte comando:
  
  ```Shell
  $ git checkout master
  $ git merge --no-ff my-feature-branch
  ```
o parametro --no-ff cria um commit de merge mesmo quando o git faz fast-forward.


* Para não esquecer de adicionar --rebase quando fizer pull e --no-ff quando fizer merge, é recomendável setá-los nas configurações globais do git como abaixo:

  ```Shell
    $ git config --global pull.rebase true
    $ git config --global merge.ff false
  ```

* Delete feature branchs tanto local quanto no remote, após fazer merge
* Use simple no opção push.default. Isso irá fazer você dar push para o branch remoto com o mesmo nome, sem necessidade de especificar o branch.

  ```Shell
   $ git config --global push.default simple
  ```
* Faça commits pequenos e significativos, sempre.