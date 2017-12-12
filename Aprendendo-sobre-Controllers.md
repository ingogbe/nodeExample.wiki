Caso não tenha visto a primeira parte, peço que dê uma pequena pausa e dê uma olhada nela, já que vamos dar continuidade a partir daquele.

Projeto completo feito nesse tutorial para [download](https://github.com/ingoguilherme/nodeExample/tree/master/simpleNodeControllers).

## Retorno de dados

Atualmente o nosso `localhost:3000` retorn apenas a mensagem `Hello World!`, mas quando realizamos uma requisição ao servidor não esperamos apenas uma mensagem simples, e sim dados um tanto mais robustos, vamos fazer com que nossa rota retorne uma lista de tarefas ao invés de uma simples frase.

No arquivo `routes/index.js` remova o trecho:

### routes/index.js
```javascript
response.send('Hello world')
```

E adicione o seguinte código, ficando desta maneira:

### routes/index.js
```javascript 
module.exports = function (app) {
	app.get('/', function (request, response) {
		response.json({
			data: [
				{_id: 1, title: 'Limpar a casa', status: 0, created_at: new Date()},
				{_id: 2, title: 'Lavar o carro', status: 0, created_at: new Date()}
			]
		});
	});
}
```

Pronto, agora ao invés de retornar uma simples frase a requisição a nossa rota retorna uma lista de tarefas em formato `JSON`.

Mas isto parece errado, por quê nossa rota deveria lidar com dados desta forma? Desta maneira ela quebra o princípio da responsabilidade única, pois está atribuindo mais de uma tarefa para a rota. E para isso que existem os `Controllers`

> O princípio da responsabilidade única é um dos princípios SOLID, você pode saber mais sobre [aqui](https://www.devmedia.com.br/arquitetura-o-principio-da-responsabilidade-unica/18700)

## Controllers

Utilizando o padrão [MVC (Model-View-Controller)](https://www.devmedia.com.br/introducao-ao-padrao-mvc/29308), os `controllers` são os responsáveis por manipular os dados entre a camada de modelos (Model) e o cliente (View), basicamente ele é responsável em enviar os dados do cliente ao model, realizando alterações no estado da aplicação.

Para começar, vamos criar uma nova pasta chamada `controllers` dentro do diretório raiz do nosso projeto, e dentro dela o arquivo `controllers/tasks.js` (Lembrando que estamos chamando esse controller de "tasks" porque ele será responsavel por manipular os dados da nossa lista de tarefas, mas em outros casos poderia ser qualquer coisa, como por exemplo "users" para manipular os dados de usuarios do sistema).

> Windows
> ```cmd
> mkdir controllers
> cd controllers
> type nul > tasks.js
> ```

> Linux
> ```cmd
> mkdir controllers
> touch controllers/index.js
> ```

Em seguida cole o segundo trecho de código dentro do arquivo `controllers/index.js`:

### controllers/index.js
```javascript
function index (request, response) {
	response.json({
		data: [
			{_id: 1, title: 'Limpar a casa', status: 0, created_at: new Date()},
			{_id: 2, title: 'Lavar o carro', status: 0, created_at: new Date()}
		]
	});
}

module.exports = {index}
```

Basicamente o que fizemos aqui foi criar a função `index` e exportamos ela através do `module.exports`. Mas agora precisamos corrigir nossa rota. O arquivo `routes/index.js` ficará assim:

### routes/index.js
```javascript
var tasks = require('../controllers/tasks');

module.exports = function (app) {
	app.get('/', tasks.index);
}
```

Caso haja a possibilidade de outro `controller` usar o mesmo arquivo de rota, teremos então que importar ele para este outro `controller`, mas como estamos usando o `Consing` (veja a primeira parte onde [explicamos sobre o Consign](https://github.com/ingoguilherme/nodeExample/wiki/Criando-o-projeto-b%C3%A1sico-com-NodeJS#consign)), podemos apenas dar um autoload nos controllers em nosso arquivo `bootstrap/app.js` também, ficando assim:

### bootstrap/app.js
```javascript
var logger = require('morgan');
var express = require('express');
var consign = require('consign');

var app = express();

app.use(logger('dev'));

consign()
	.include('controllers')
	.then('routes')
	.into(app);

module.exports = app;

var port = process.env.PORT || 3000;

app.listen(port, function () {
    console.log('Servidor rodando em http://localhost:%s', port);
});
```

Sendo assim não é mais necessário o `require` no arquivo `routes/index.js`, já que demos um autoload nos controllers. Ficando assim:

### routes/index.js
```javascript
module.exports = function (app) {
	app.get('/', app.controllers.tasks.index)
}
```

Você pode testar o que fizemos apenas abrindo `localhost:3000` que o `GET` é feito automaticamente e o `JSON` é retornado na sua tela do navegador, mas uma maneira legal de testar, `GETs` e posteriormente `POSTs` e afins, é utilizar o [Postman](https://www.getpostman.com/).

### [Postman](https://www.getpostman.com/)

É uma poderosa plataforma GUI para tornar seu desenvolvimento de API mais rápido e fácil, desde a criação de solicitações da API, através de testes, documentação e compartilhamento. Com ele você poderá então testar e até mesmo criar métodos `GET`, `POST`, `PUT`, `DELETE`, etc, em várias linguagens, inclusive NodeJS.

Projeto completo feito nesse tutorial para [download](https://github.com/ingoguilherme/nodeExample/tree/master/simpleNodeControllers).





