<p align="center">
  <a href="https://aluiziodeveloper.com.br/">
    <img alt="Caio Santos Dev" src="https://aluiziodeveloper.com.br/assets/img/icon.png" width="200" />
  </a>
</p>

# Criação do projeto

Inicializando projeto package.json
```
npm init -y
```

Fazer a instalação do Typescript na pasta do projeto, como uma dependência de desenvolvimento. Como o código final é convertido para javascript antes de ser disponibilizado online, só precisaremos do Typescript em ambiente de desenvolvimento.
```
npm install typescript ts-node-dev @types/node tsconfig-paths -D
```

Foi adicionado o pacote tsconfig-paths para também ser instalado. Esse pacote servirá para criação de atalhos para os paths de arquivos ao usar o import.

Criar o arquivo "tsconfig.json" que conterá as configurações do Typescript, com o comando:
```
npx tsc --init --rootDir src --outDir build --esModuleInterop --resolveJsonModule --lib es6 --module commonjs --allowJs true --noImplicitAny true
```

Em resumo, os parâmetros passados são:

* rootDir: É aqui que o TypeScript procura nosso código.

* outDir: Onde o TypeScript coloca nosso código compilado.

* esModuleInterop: Se estiver usando commonjs como sistema de módulo (recomendado para aplicativos Node), então esse parâmetro deve ser definido como true.

* resolveJsonModule: Se usarmos JSON neste projeto, esta opção permite que o TypeScript o use.

* lib: Esta opção adiciona tipos de ambiente ao nosso projeto, permitindo-nos contar com recursos de diferentes versões do Ecmascript, bibliotecas de teste e até mesmo a API DOM do navegador. Usaremos recursos es6 da linguagem.

* module: commonjs é o sistema de módulo Node padrão.

* allowJs: Se você estiver convertendo um projeto JavaScript antigo em TypeScript, esta opção permitirá que você inclua arquivos .js no projeto.

* noImplicitAny: Em arquivos TypeScript, não permita que um tipo seja especificado inexplicitamente. Cada tipo precisa ter um tipo específico ou ser declarado explicitamente any.

Usaremos a biblioteca ts-node-dev para execução da aplicação em desenvolvimento.

Incluir o script para rodar o ts-node-dev no arquivo package.json.
```
"scripts": {
  "dev": "ts-node-dev --inspect --transpile-only --ignore-watch node_modules src/server.ts"
}
```

Compilando o Typescript

Para compilar nosso código, precisaremos executar o comando tsc, que irá ler o arquivo tsconfig.json no diretório atual e aplicará a configuração ao compilador TypeScript para gerar o código JavaScript compilado.
```
npx tsc
```
O código compilado foi gerado na pasta build.

# Estrutura de Pastas

> API Restful com Node.js, Express, Typescript, TypeORM, Postgres, Redis, Docker...

`config` - configurações de bibliotecas externas, como por exemplo, autenticação, upload, email, etc.

`modules` - abrangem as áreas de conhecimento da aplicação, diretamente relacionados com as regras de negócios. A princípio criaremos os seguintes módulos na aplicação: customers, products, orders e users.

`shared` - módulos de uso geral compartilhados com mais de um módulo da aplicação, como por exemplo, o arquivo principal de rotas, conexão com banco de dados, etc.

- A senha deve ser armazenada com criptografia;
- Não pode haver mais de um produto com o mesmo nome;
- Não pode haver um mesmo email sendo usado por mais de um usuário;

# Configurando as importações

Podemos usar um recurso que facilitará o processo de importação de arquivos em nosso projeto.

Iniciamos configurando o objeto `paths` do `tsconfig.json`, que permite criar uma base para cada `path` a ser buscado no projeto, funcionando de forma similar a um atalho:

```json
"paths": {
  "@config/*": ["src/config/*"],
  "@modules/*": ["src/modules/*"],
  "@shared/*": ["src/shared/*"]
}
```

> Instalar a biblioteca que irá indicar ao nosso script do `ts-node-dev`, como interpretar os atalhos que configuramos iniciando com o caracter `@`.

O nome dessa biblioteca é `tsconfig-paths`, e para instalar execute o seguinte comando no terminal (na pasta do projeto):

```shell
yarn add -D tsconfig-paths
```

Depois de instalar o `tsconfig-paths`, ajustar o script `dev` no arquivo `package.json`, incluindo a opção `-r tsconfig-paths/register`. Deverá ficar assim:

```json
"dev": "ts-node-dev -r tsconfig-paths/register --inspect --transpile-only --ignore-watch node_modules src/shared/http/server.ts"
```

> Observação: o comando acima deve ser incluído como uma linha única do script `dev`.


Agora, para importar qualquer arquivo no projeto, inicie o caminho com um dos `paths` configurados, usando o `CTRL+SPACE` para usar o autocomplete.

## Instalação do TypeORM
> Dependência para mapeamento objeto-relacional com o banco de dados. Utilizaremos o postgres.

O passo a passo está descrito no arquivo README.md do repositório: https://github.com/typeorm/typeorm

O arquivo de configuração:
```
import 'reflect-metadata';
import { DataSource } from "typeorm";

const AppDataSource = new DataSource({
    type: "postgres",
    host: "localhost",
    port: 5432,
    username: "admin",
    password: "admin",
    database: "forsale ",
    entities: [
        "./src/modules/**/typeorm/entities/*.ts"
    ],
    migrations: [
        "./src/shared/typeorm/migrations/*.ts"
    ],
    synchronize: true,
    logging: false,
});

// to initialize the initial connection with the database, register all entities
// and "synchronize" database schema, call "initialize()" method of a newly created database
// once in your application bootstrap
AppDataSource.initialize()
    .then(() => {
        // here you can start to work with your database
    })
    .catch((error) => console.log(error))
```

## Docker Compose
> Foi criado o arquivo docker-compose.yml na raiz do projeto para estruturar a configuração do ambiente (variáveis de ambiente, volumes, redes, etc.) e ser facilmente replicável em qualquer máquina.

```
version: "3.9"

services:
  postgres:
    image: postgres:latest
    container_name: forsale_container
    environment:
      POSTGRES_USER: forsale
      POSTGRES_PASSWORD: admin
      POSTGRES_DB: forsale
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Após criar o arquivo `docker-compose.yml`, você pode criar e iniciar os containers com o seguinte comando:

```bash
docker-compose up -d
```

Esse comando faz o seguinte:
- **`up`**: Cria e inicia os containers definidos no `docker-compose.yml`.
- **`-d`**: Inicia os containers em segundo plano (modo "detached").

Se você quiser reconstruir os containers, pode usar:

```bash
docker-compose up -d --build
```

Isso irá forçar o Docker a reconstruir as imagens antes de iniciar os containers.