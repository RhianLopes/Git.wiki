## 💻 Comandos do Git

Com nosso repositório já em nossa máquina, irei criar um documento de texto para exemplificar um projeto ou código...

![](https://cdn.discordapp.com/attachments/576875163686010911/661652644321820707/unknown.png)

Feito isso, iremos utilizar um comando para acessar dentro do nosso repositório...

```
cd [nome do repositório/pasta]
```

![](https://cdn.discordapp.com/attachments/576875163686010911/661963765239119903/unknown.png)

Feito isso, estamos dentro do nosso repositório. Agora vamos rodar um comando para validarmos o que foi feito dentro do nosso repositório, se modificamos, adicionamos ou deletamos algum documento...

```
git status
```

![](https://cdn.discordapp.com/attachments/576875163686010911/661964993654423603/unknown.png)

Podemos ver que foi adicionado em nosso repositório um documento de texto e que ele está vermelho, isso significa que ele não foi adicionado em nenhum commit. Commit é a meneira que adicionamos algo para o repositório que está na hospedagem, por meio dos commits, vamos adicionando lá

Para adicionarmos o nosso documento de texto iremos rodar o seguinte comando...

```
git add .
```

Nesse comando, adicionamos todos os documentos que foram modificados, adicionados ou deletado, caso queira adicionar algum arquivo específico ou adicionar arquivo por arquivo, basta rodar o seguinte comando...

```
git add [local onde está o arquivo... ex: docs/teste/classA.txt]
```

Feito o comando, se rodarmos novamente o comando ``` git status ```, veremos que o nome do arquivo está verde, representando que ele foi adicionado... 

![](https://cdn.discordapp.com/attachments/576875163686010911/661966752548388864/unknown.png)

Feito isso, sabemos que nosso arquivo adicionado de teste, foi adicionado em nosso commit, agora vamos enfim rodar o comando para fazer o commit em si...

```
git commit -m "sua mensagem"
```

Em sua mensagem, existem diversos padrões de commit, dependendo de cada projeto, empresa ou equipe, o importante é sempre seguir um padrão. Em meu caso, sigo o [Semantic Commit Messages](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716)...

![](https://cdn.discordapp.com/attachments/576875163686010911/662005818455228467/unknown.png)

Feito o commit, rodei o comando ```git status```, onde podemos ver que não aparece o nosso arquivo modificado, pois, agora ele está no commit, mas o commit não está no GitHub ainda, está apenas localmente em seu computador OBS: Podem ser feitos vários commits localmente.

Para enviar nossos commits que estão apenas localmente em seu computador precisamos rodar o comando...

```
git push
```

Depois disso, o seu hospedador irá fazer algum tipo de autenticação com seu email e senha por exemplo, em meu caso eu informo meu email e após isso, aparece um campo na tela para que eu possa informar minha senha do GitHub... Mas isso não significa que será exatamente assim, pode mudar dependendo das versões da máquina por exemplo...

![](https://cdn.discordapp.com/attachments/576875163686010911/662009940352958474/unknown.png)

![](https://cdn.discordapp.com/attachments/576875163686010911/662010282524147714/unknown.png)

Feito isso, nosso commit já está no GitHub, acessando novamente nossa tela do repositório no GitHub, podemos acessar nossos commits...

![](https://cdn.discordapp.com/attachments/576875163686010911/662010810033373205/unknown.png)

![](https://cdn.discordapp.com/attachments/576875163686010911/662011022047051816/unknown.png)

Onde teremos dois commits, sendo o primeiro quando damos o nosso ```git clone [sua url]``` e último o nosso que fizemos agora... Ainda podemos ver o que foi feito no commit, basta apenas acessa-lo...

![](https://cdn.discordapp.com/attachments/576875163686010911/662011716015620116/unknown.png)