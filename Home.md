# Descrição

O sistema "For Sale" é uma plataforma de e-commerce que conecta compradores e vendedores de quaisquer seguimentos. Ele permitirá o cadastro de produtos, transações comerciais e comunicação direta entre comerciantes e cosumidores. 

A ideia é possibilitar acesso às lojas de uma forma centralizada e sem necessidade de deslocamento para consultar produtos e valores ou até mesmo realizar compras e pagamento. Esta solução visa entregar de uma forma acessiva e de fácil utilização um meio para que o usuário faça suas compras de forma prática e rápida.

Da mesma forma otimizar a maneira com a qual a loja oferece e comercializa seu produto, agilizando processos e otimizando o tempo de todas as partes interessadas.

# Estrutura da Arquitetura

Aqui definiremos a estrutura a ser seguida na implementação da aplicação. Como serão divididas as partes para melhor organizar o desenvolvimento e processos de entrega e integração do código.

## Camadas do Sistema

Frontend:

## Módulo de Autenticação
Lib de frontend que seja responsável pela autenticação e autorização do sistema.

## Módulo de Componentes
Lib frontend que seja responsável pela organização dos componentes compartilhados da aplicação.

* Responsável pela interface com o usuário (UI).

* Desenvolvido em Angular utilizando Angular Material para componentes visuais.

Backend:

* API responsável pela lógica de negócios e manipulação de dados.

* Desenvolvido em Node.js com NestJS (estrutura modular e escalável).

Banco de Dados:

* Gerencia os dados de usuários, produtos, vendas, etc.

* Banco relacional: PostgreSQL, utilizando Sequelize ou TypeORM como ORM.

Armazenamento de Arquivos:

* Fotos de produtos armazenadas em Azure Blob Storage ou AWS S3.

Serviços de Pagamento:

* Integração com gateways como Mercado Pago, PagSeguro e suporte ao Pix.

Infraestrutura:

* Contêinerização com Docker.

* Hospedagem na Azure para backend, frontend e banco de dados.
