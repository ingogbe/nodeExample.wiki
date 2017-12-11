Primeiramente é necessário [instalar o NodeJS e NPM](https://nodejs.org/en/)

## Criando primeiros arquivos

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

## Pacotes

Instalar alguns pacotes que irão facilitar nossa vida na hora de utilizar o NodeJS:

1. Instala os pacotes express, morgan e consign para a aplicação.
2. Instala o pacote Nodemon pra usarmos no desenvolvimento.

> NodeJS
> ```cmd
> npm i express morgan consign --save 
> npm i nodemon --save-dev
> ```

### Express
Express vai ser nosso framework web, ele não é obrigatório pra se criar uma aplicação web com NodeJS mas ele facilita esse trabalho.

### Morgan
Morgan é um pacote que vai cuidar dos nossos logs na aplicação, também não é obrigatório.

### Nodemon
Nodemon é o que vai nos poupar tempo de verdade aqui. Pra cada alteração que fizermos no nosso código precisariamos reiniciar nosso servidor, o Nodemon faz isso de forma automática pra gente.

### Consign
Consign é módulo, um autoload, que vai nos ajudar na hora de adicionar novas rotas a nossa aplicação.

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
//resposta o nosso 'hello world'.
app.get('/', function (request, response) {
    response.send('hello world!');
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

### index.js
```javascript
var express = require('./bootstrap/app');
```

### routes/index.js
```javascript
module.exports = function (app) {
   app.get('/', function (request, response) {
      response.send('hello world');
   });
}
```

Aqui criamos nossa rota e exportamos uma função que recebe como parâmetro app que deve ser nossa instancia do Express, no arquivo ´bootstrap/app.js´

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

Para isso vamos usar o Morgan que instalamos anteriormente. Vamos configurar nosso pacote pra logs, e ele é bem simples, ele funciona como um middleware para o `express`, então pra deixarmos ele funcionando vamos alterar nosso arquivo `bootstrap/app.js`, adicionando o seguinte (linhas com comentários do lado):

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

Explicando rapidinho, invocamos o Consign e dizemos pra ele carregar todas as funções que são exportadas dentro de routes, passando o app como parâmetro, assim, não precisaremos ficar carregando cada rota nova aqui.





