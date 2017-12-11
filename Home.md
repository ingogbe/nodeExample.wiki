# Criando o projeto básico com NodeJS

Fazer introdução aqui!!!

## Criando primeiros arquivos

1. Cria pasta do projeto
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

## Pacotes
Instalar alguns pacotes que irão facilitar nossa vida na hora de utilizar o NodeJS:

1. Instala os pacotes express, morgan e consign para a aplicação.
2. Instala o pacote Nodemon pra usarmos no desenvolvimento.

```cmd
npm i express morgan consign --save 
npm i nodemon --save-dev
```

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

```cmd
node index.js
```

## Organizando o projeto

1. Criar pasta `bootstrap` dentro da pasta do projeto
2. Criar arquivo app.js dentro da basta `bootstrap`

> Windows
> ```cmd
> mkdir bootstrap
> cd bootstrap
> type nul > app.js
> ```

Em seguida modificar nosso novo arquivo `app.js` e nosso antigo arquivo `index.js`

### app.js
```javascript
var express = require('express');
var app = express();

var port = process.env.PORT || 3000;

app.get('/', function (request, response) {
    response.send('hello world!');
});

app.listen(port, function () {
    console.log('Servidor rodando em http://localhost:%s', port);
});

module.exports = app;
```

### index.js
```javascript
var express = require('./bootstrap/app');
var app = express();

module.exports = app;
```

Agora nosso arquivo `index.js` fica responsável apenas por iniciar nosso servidor e a configuração fica lá no `bootstrap/app.js`.

Mas já que nosso arquivo `index.js` é responsável por subir nosso servidor vamos renomeá-lo para `server.js`, agora pra subir deveríamos rodar `node server.js`, mas por termos renomeado para o arquivo para `server.js`, agora podemos executar somente `npm start` no terminal, esse comando quando não é declarado no seu `package.json` ele roda `node server.js` por padrão.

> Windows
> ```cmd
> ren index.js server.js
> ```

```cmd
npm start
```
