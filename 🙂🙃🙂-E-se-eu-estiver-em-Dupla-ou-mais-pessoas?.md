## 🙂🙃🙂 E se eu estiver em Dupla ou mais pessoas?

É muito comum trabalharmos em um projeto em mais pessoas, "Então eu vou ter que rodar ```git clone``` toda vez que meu colega adicionar um commit novo dele?". Nada disso, para isso temos o comando...

```
git pull
```

Com esse comando, atualizamos a nossa branch "Tá Rhian, denovo essa palavra? O que é isso?", calma lá estamos chegando nela. Mas voltando, podemos atualizar com esse comando, em nosso caso, se rodarmos esse comando, não será adicionado nada...

![](https://cdn.discordapp.com/attachments/576875163686010911/662013309326721030/unknown.png)

E finalmente chegamos no termo ```branch```, na tradução literal "Ramo" ou "Galho". No git, podemos trabalhar em tempos diferentes, imagine que você trabalha em um projeto com mais outras 3 pessoas, cada um pega uma tarefa e depois de terminar todos adicionam ao mesmo tempo as suas tarefas, mas caso você modificar o mesmo arquivo que um outro colega modificou, isso gera um conflito, pois, em cada um dos commits existe uma linha diferente para a mesma linha.

Então as branchs vieram para nos ajudar com isso, sendo assim, o nosso versionamento. Na maioria dos projetos, temos algumas branchs padrão, sendo assim a branch ```master``` que é a branch principal, ela normalmente é a que está com código que está "Em Produção", termo usado para denominar o código que já está sendo usado por usuários e rodando em um servidor...

Depois temos a branch ```develop``` que é a branch que está em desenvolvimento, sendo assim, a branch principal para os desenvolvedores. A branch ```develop``` possui o mesmo código que a master mais todos os códigos que foram desenvolvidos pelos desenvolvedores e depois será adicionado na branch ```master```, onde as novas funcionalidades ou soluções de Bugs da branch ```develop``` irão para a branch ```master```. Como a brach ```develop``` é exatamente igual a master, mas adicionada de mais código desenvolvido, não irá gerar conflito com a ```master``` caso ela seja atualizada com a ```develop```.

🧪
```
o --> master
|  o --> develop
|  |
|  |o --> a branch de feature/user-login é adicionada na develop
|  | \
|  |  | --> feature/user-login
|  | /
|  |/
|  o  --> é criada uma branch chamada feature/user-login com base na develop
|  |
| /
|/
o
``` 

Como foi dito antes... A branch ```develop``` é a branch principal para os desenvolvedores, então caso você queira criar uma uma nova ```feature``` para o usuário fazer seu login, você deve como desenvolvedor criar uma branch a partir da ```develop``` e criar a nova funcionalidade e por fim, atualizar sua branch com a ```develop``` caso algum colega seu tenha adicionado código que possa gerar conflito, caso isso aconteça, basta resolver o conflito e por fim adicionar sua branch na ```develop```