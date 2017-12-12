Primeiramente é necessário [instalar o NodeJS e NPM](https://nodejs.org/en/)

Cheque se você já não possui `node` e `npm` instalados. Execute os seguintes trechos de código no seu terminal:

> NodeJS
> ```cmd
> node -v
> npm -v
> ```

Projeto completo feito nesse tutorial para [download](https://github.com/ingoguilherme/nodeExample/tree/master/simpleNodeProject).

## Criando primeiros arquivos

Para inicio, vamos criar a pasta e inicializar o `npm` onde vamos trabalhar no nosso projeto.

1. Cria pasta do projeto (Ex.: simpleNodeProject)
2. Entra na pasta criada
3. Cria arquivo `index.js` dentro da pasta
4. Cria o arquivo `package.json` sem perguntas

> Windows
> ```cmd
> mkdir simpleNodeProject
> cd simpleNodeProject
> type nul > index.js
> npm init -y
> ```

> Linux
> ```cmd
> mkdir simpleNodeProject
> cd simpleNodeProject
> touch index.js
> npm init -y
> ```

Caso queira criar o `package.json` sem a criação automática, basta tirar o `-y` do comando:

> NodeJS
> ```cmd
> npm init
> ```

Ele te pedira as seguintes informações (as informações mostradas dentro dos parenteses será a informação usada por padrão caso aperte `ENTER`):

1. package name: (nome_da_pasta)
> Nome do pacote/projeto
2. version: (1.0.0)
> Atual versão do seu projeto
3. description:
> Descrição do seu projeto. Não é obrigatório.
4. entry point: (index.js)
> Entry point é o arquivo javascript que será invocado inicialmente, onde a execução começa.
5. test command:
> Comando que será executado para testes `npm test`. Não é obrigatório, inicialmente não vamos utilizar.
6. git repository:
> Link do repositório do git utilizado. Não é obrigatório.
7. keywords:
> São as palavras chave do seu projeto. Não é obrigatório. Insira separando as palavras por vígula.
8. author:
> Nome do autor do projeto. Não é obrigatório.
9. license: (ISC)
> Tipo de licença utilizada no seu projeto. Por padrão os novos projetos utilizam ISC, que é uma licença de software livre.
10. Is this ok?
> Confirmação dos dados, ´ENTER´ para finalizar (´yes´), digite ´no´ caso não.

## Pacotes

Agora que temos nossa pasta pronta e o `npm` iniciado, vamos instalar alguns pacotes nos ajudar a utilizar o NodeJS:

1. Instala os pacotes express, morgan e consign para a aplicação.
2. Instala o pacote Nodemon pra usarmos no desenvolvimento.

> NodeJS
> ```cmd
> npm i express morgan consign --save 
> npm i nodemon --save-dev
> ```

### [Express](http://expressjs.com/pt-br/)
[:octocat: GitHub Link](https://github.com/expressjs) 

Para aplicativos da web o Express é um framework para aplicativo da web do Node.js mínimo e flexível que fornece um conjunto robusto de recursos para aplicativos web e móvel. E para APIS, o Express, com uma miríade de métodos utilitários HTTP e middleware a seu dispor, criar uma API robusta é rápido e fácil.

Não é obrigatório, mas facilita muito a vida de quem vai programar utilizando NodeJS.

### [Morgan](https://www.npmjs.com/package/morgan)
[:octocat: GitHub Link](https://github.com/expressjs/morgan) 

Morgan é um [middleware](https://udgwebdev.com/entendendo-como-funciona-os-middlewares-do-express/) para NodeJS responsável por gerar logs de requisição (HTTP request), também não é obrigatório.

### [Nodemon](https://nodemon.io/)
[:octocat: GitHub Link](https://github.com/remy/nodemon) 

O Nodemon é um utilitário que acompanha e identifica alterações feitas no código fonte do seu projeto, e reinicia automaticamente o servidor, é muito útil para quando estamos utilizando o servidor para desenvolver, vai nos poupar tempo de ficar reiniciando o servidor toda vez que fizer uma alteração e precise testar.

### [Consign](https://www.npmjs.com/package/consign)
[:octocat: GitHub Link](https://github.com/jarradseers/consign) 

O Consign facilita o desenvolvimento de aplicativos com separação lógica de arquivos e carregamento automático de scripts. Ele pode ser usado para autoload de modelos, rotas, esquemas, configurações, controladores, mapas de objetos, entre muitas outras funções.

## Exemplo de Hello World!

Coloque esse trecho de código no arquivo criado anteriormente `index.js`

### index.js
```javascript
//Importamos o módulo express
var express = require('express'); 

//Invocamos a função express e passamos ela pra variável app.
//A partir de agora app vai ser um objeto com todos os métodos
//públicos de express.
var app = express(); 

//Dizemos que a variável port precisa receber o valor de 'process.env.PORT'
//ou, se esse valor não existir é igual a '3000'
var port = process.env.PORT || 3000;

//Configuramos nossa primeira rota app.get. Definimos que quando o usuário 
//acessar a rota '/' ou seja 'http://localhost:3000/', ele vai receber como 
//resposta o nosso 'Hello World!'.
app.get('/', function (request, response) {
    response.send('Hello World!');
});

//Dizemos ao nosso servidor pra escutar na porta 3000 com o app.listen
app.listen(port, function () {
    console.log('Servidor rodando em http://localhost:%s', port);
});
```

E para executar/rodar nosso servidor, basta executar o comando abaixo no terminal:

> NodeJS
> ```cmd
> node index.js
> ```

## Organizando o projeto

1. Criar pasta `bootstrap` e uma `routes` dentro da pasta do projeto
2. Criar arquivo `app.js` dentro da pasta `bootstrap`
3. Criar arquivo `index.js` dentro da pasta `routes`

> Windows
> ```cmd
> mkdir bootstrap
> mkdir routes
> cd bootstrap
> type nul > app.js
> cd.. 
> cd routes
> type nul > index.js
> ```

> Linux
> ```cmd
> mkdir bootstrap
> mkdir routes
> touch bootstrap/app.js
> touch routes/index.js
> ```

Em seguida modificar nossos novos arquivos `bootstrap/app.js` e `routes/index.js`. E nosso arquivo `index.js que está na pasta principal`

### bootstrap/app.js
```javascript
var express = require('express');
var app = express();

var port = process.env.PORT || 3000;

app.listen(port, function () {
    console.log('Servidor rodando em http://localhost:%s', port);
});

module.exports = app;
```

### routes/index.js
```javascript
module.exports = function (app) {
   app.get('/', function (request, response) {
      response.send('Hello World!');
   });
}
```
Aqui criamos nossa rota e exportamos uma função que recebe como parâmetro `app` que deve ser nossa instancia do Express, no arquivo ´bootstrap/app.js´

### index.js
```javascript
var express = require('./bootstrap/app');
```
Agora nosso arquivo `index.js` (da pasta principal) fica responsável apenas por iniciar nosso servidor e a configuração fica lá no `bootstrap/app.js`.

Mas já que nosso arquivo `index.js` (da pasta principal) é responsável por subir nosso servidor vamos renomeá-lo para `server.js`, agora pra subir deveríamos rodar `node server.js`, mas por termos renomeado para o arquivo para `server.js`, agora podemos executar somente `npm start` no terminal, esse comando quando não é declarado no seu `package.json` ele roda `node server.js` por padrão.

> Windows
> ```cmd
> ren index.js server.js
> ```

> Linux
> ```cmd
> mv index.js server.js
> ```

> NodeJS
> ```cmd
> npm start
> ```

Apesar de funcionar sem precisar realizar essa alteração, é uma boa trocar o nome do `main` no arquivo `package.json` de `index.js` para `server.js`

> NodeJS
> ```javascript
> "main": "server.js",
> ```

## Criando scripts

Quando alterarmos nosso código teríamos que reiniciar nosso servidor toda vez, e foi pra evitar isso que instalamos o Nodemon, vamos criar um script para facilitar a inicialização dele. Dentro do arquivo `package.json`, na parte de scripts, adicione a linha de código:

> NodeJS
> ```javascript
> "dev": "nodemon server.js"
> ```

Ao fim seu arquivo `package.json` deve estar algo parecido com isso na parte de scripts:

> NodeJS
> ```javascript
> "scripts": {
>    "test": "echo \"Error: no test specified\" && exit 1",
>    "dev": "nodemon server.js"
> }
> ```

Pra começarmos a desenvolver podemos apenas rodar:

> NodeJS
> ```cmd
> npm run dev
> ```

## Configurando Logs

Para isso vamos usar o Morgan que instalamos anteriormente. Vamos configurar nosso pacote para logs, e ele é bem simples, ele funciona como um middleware para o `express`, então pra deixarmos ele funcionando vamos alterar nosso arquivo `bootstrap/app.js`, adicionando o seguinte (linhas com comentários do lado):

### bootstrap/app.js
```javascript
var logger = require('morgan') // Primeiro chamamos o pacote
var express = require('express');
var app = express();

app.use(logger('dev')) // Depois definimos como middleware

var port = process.env.PORT || 3000;

app.listen(port, function () {
    console.log('Servidor rodando em http://localhost:%s', port);
});

module.exports = app;
```

Basicamente ele irá imprimir uma mensagem no console (terminal) onde está rodando o servidor de acordo com as configurações passadas, no caso como estamos usando `app.use(logger('dev'))`, ele vai imprimir as requisições feitas, etc. Por exemplo, quando acessamos o diretório raiz onde ele nós mostra o `Hello World!`, no console aparece algo assim: `GET / 304 2.445 ms - -`, que seria `:method :url :status :response-time ms - :res[content-length]`

É possível ver outras configurações de uso no [github do Morgan](https://github.com/expressjs/morgan).

## Configurando Rotas

Lembra do nosso arquivo de rotas criado anteriormente `routes/index.js`? Vamos configurá-lo para que funcione. Agora que vamos usar o Consign. No arquivo ´bootsrap/app.js´, adiocione os trechos de código (os que possuem comentário):

### bootstrap/app.js
```javascript
var logger = require('morgan');
var express = require('express');
var consign = require('consign'); // Primeiro chamamos o módulo

var app = express();

app.use(logger('dev'));

//Antes de exportarmos o app configuramos o consign
consign().include('routes').into(app);

module.exports = app;

var port = process.env.PORT || 3000;

app.listen(port, function () {
    console.log('Servidor rodando em http://localhost:%s', port);
});
```

Basicamente, invocamos o Consign e dizemos pra ele carregar todas as funções estão dentro da pasta `routes`, passando o `app` como parâmetro, assim não é necessário ficar carregando todos os arquivos de rotas manualmente no arquivo `bootstrap/app.js`.

O Consign pode ser utilizado também para fazer o autoloads de outras configurações, controladores, etc.

Projeto completo feito nesse tutorial para [download](https://github.com/ingoguilherme/nodeExample/tree/master/simpleNodeProject).



