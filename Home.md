# Introdução

A Arquitetura REST (Representational State Transfer) é um estilo arquitetural para sistemas distribuídos, introduzido por Roy Fielding em sua tese de doutorado em 2000. REST é baseado nos princípios da World Wide Web e é projetado para funcionar com a infraestrutura existente da web. Ao contrário de um protocolo, REST é um conjunto de restrições e diretrizes que ditam como os serviços web devem ser construídos, incluindo a representação e transferência de dados pela internet.

## Definição de REST e seu histórico

REST é um estilo arquitetural que se baseia em quatro princípios fundamentais:

- **Statelessness**: O servidor não armazena informações sobre a sessão do cliente.
- **Cacheability**: As respostas do servidor podem ser armazenadas em cache pelo cliente.
- **Layered System**: O sistema é dividido em camadas, cada uma com sua própria responsabilidade.
- **Hypermedia as the Engine of Application State (HATEOAS)**: As respostas do servidor podem conter links que descrevem operações ou etapas de fluxo de trabalho relevantes para o recurso em questão.

## Diferença entre REST e outros estilos arquiteturais (SOAP, GraphQL, etc.)

REST é frequentemente comparado a outros estilos arquiteturais, como **SOAP** e **GraphQL**.

- **SOAP** (Simple Object Access Protocol) é um protocolo de comunicação que define como os dados são estruturados e transferidos entre sistemas.
- **GraphQL** é um estilo arquitetural que permite que os clientes especifiquem exatamente quais dados precisam, ao invés de receber uma resposta pré-definida.

### REST vs SOAP

Em comparação com SOAP, REST é considerado mais leve e flexível, pois utiliza métodos HTTP simples (GET, POST, PUT, DELETE) e URLs para expor recursos e permitir a interação dos clientes. Além disso, REST é projetado para ser escalável e fácil de usar, tornando-o mais adequado para aplicações web modernas.

### REST vs GraphQL

Já em comparação com GraphQL, REST é visto como mais simples e fácil de implementar, mas menos flexível em termos de personalização de respostas. GraphQL, por sua vez, é mais poderoso e flexível, porém pode ser mais complexo de implementar e gerenciar.

## Referências

- Fielding, R. T. (2000). *Architectural Styles and the Design of Network-based Software Architectures*. Tese de doutorado, University of California, Irvine.
- *RESTful Web Services*. (s.d.). Recuperado de [O'Reilly](https://www.oreilly.com/library/view/restful-web-services/9780596529260/)
- *GraphQL vs REST: Choosing the Right Protocol for Your Web APIs*. (s.d.). Recuperado de [ProgrammableWeb](https://www.programmableweb.com/news/graphql-vs-rest-choosing-right-protocol-your-web-apis/brief/2019/07/25)
