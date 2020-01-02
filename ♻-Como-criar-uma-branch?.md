Para criar uma branch é simples, como exemplo, vamos criar a branch ```develop``` a partir, em nosso caso já estamos na branch master, pois ela é criada automaticamente com o commit inicial... 

```
git checkout -b develop
```

O comando ```git checkout [sua branch]``` nos possibilita acessarmos outras branchs e navegar entre as branchs, já o comando ```git checkout -b [sua branch]``` cria uma nova branch...

![](https://cdn.discordapp.com/attachments/576875163686010911/662021668218077214/unknown.png)

Na imagem, podemos ver que criei a branch ```develop``` com o comando ```git checkout -b develop``` e automaticamente acessei ela, após isso voltei para a branch ```master``` com o comando ```git checkout master```... Nesse momento, a branch ```develop``` possui exatamente o mesmo conteúdo que a branch ```master```

Para exemplificar irei criar uma nova branch a partir da ```develop``` e alterar nosso texto de teste, commitar e após isso adicionar as modificações feitas nessa nova branch para a develop...

![](https://cdn.discordapp.com/attachments/576875163686010911/662024146061885442/unknown.png)

Voltei para a branch ```develop``` e criei uma nova branch chamada ```feature/new-line``` a partir da branch ```develop```, nesse caso, minha nova branch é exatamente igual a ```develop```...

![](https://cdn.discordapp.com/attachments/576875163686010911/662027713581809724/unknown.png)

Mas a branch ```develop``` ainda não estava no GitHub, então rodei o comando...

```
git push --set-upstream origin develop
```

Para adicionar a branch ```develop``` no GitHub

![](https://cdn.discordapp.com/attachments/576875163686010911/662024842844831815/unknown.png)

![](https://cdn.discordapp.com/attachments/576875163686010911/662025379577462795/unknown.png)

Fiz a modificação em nosso documento de texto e após fiz o commit, mas na hora do commit apareceu uma mensagem, explicando essa nossa nova branch ainda não está no GitHub, para adicionarmos essa nova branch, basta rodar o commando informado na mensagem...

```
git push --set-upstream origin feature/new-line
```

![](https://cdn.discordapp.com/attachments/576875163686010911/662026340358160421/unknown.png)

Após rodarmos o comando, enfim, adicionamos nosso commit na nova branch, podemos vizualizar esse commit via GitHub...

![](https://cdn.discordapp.com/attachments/576875163686010911/662028278499901473/unknown.png)

![](https://cdn.discordapp.com/attachments/576875163686010911/662028508607807488/unknown.png)

Podemos ver nossas ambas branchs, ao lado da branch ```feature/new-line``` podemos criar um novo Pull Request, ele serve para passar tudo o que existe de uma branch para outra. Mas antes de fazermos isso, iremos atualizar nossa branch ```feature/new-line``` com base na branch develop, imaginando o caso de um outro colega tenha alterado a branch develop, para atualizar iremos usar o comando...

```
git pull origin develop
```

O comando ```git pull``` já haviamos conhecido, mas o ```git pull origin develop``` eu referencio que ele deve atualizar com a ```origin develop``` no caso ele irá atualizar com base na branch da develop que está no GitHub... Feito isso, não temos nenhum conflito, entrão iremos criar um Pull Request...

![](https://cdn.discordapp.com/attachments/576875163686010911/662028508607807488/unknown.png)

![](https://cdn.discordapp.com/attachments/576875163686010911/662030661376278530/unknown.png)

No caso iremos adicionar as modificações da branch ```feature/new-line``` para a branch ```develop```, então devemos modificar isso como mostra a imagem acima...

![](https://cdn.discordapp.com/attachments/576875163686010911/662031099660337172/unknown.png)

No Pull Request, podemos ver todos os commits e todos os arquivos modificados, adicionados ou deletados... Após conferirmos que é os arquivos corretos que modificamos e iremos adicionar na ```develop```, podemos clicar no botão verde e criar o pull request para adicionar na ```develop```.

![](https://cdn.discordapp.com/attachments/576875163686010911/662032027356495892/unknown.png)

Criado o Pull Request, nossa branch ainda não está na branch ```develop```, nesse momento, montamos a request apenas, agora o correto é nossos colegas revisarem nossas modificações, realizando assim o [Code Review](https://medium.com/trainingcenter/qual-o-real-valor-do-code-review-para-uma-equipe-de-desenvolvimento-f43f894c0a04), que resumidamente é um momento onde um colega seu revisa seu código e pode te ajudar com sua solução propondo alguma outra solução ou te lembrar de algo que faltou em sua solução... Isso pode gerar uma troca de conhecimento para ambos os lados e aumentando o nível de qualidade e conhecimento da equipe...

Após revisado e aprovado o Pull Request, podemos vizualizar que nossa branch develop possui nossas modificações...

![](https://cdn.discordapp.com/attachments/576875163686010911/662033715010076714/unknown.png)

![](https://cdn.discordapp.com/attachments/576875163686010911/662033837630423070/unknown.png)

![](https://cdn.discordapp.com/attachments/576875163686010911/662034005243461669/unknown.png)

![](https://cdn.discordapp.com/attachments/576875163686010911/662034103910137887/unknown.png)

![](https://cdn.discordapp.com/attachments/576875163686010911/662034218637066268/unknown.png)

![](https://cdn.discordapp.com/attachments/576875163686010911/662034340246716426/unknown.png)