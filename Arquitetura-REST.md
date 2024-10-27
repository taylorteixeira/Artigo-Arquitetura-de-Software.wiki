## 1 INTRODUÇÃO
Vinda para resolver alguns problemas que não eram tratados por outras arquiteturas e para facilitar o trabalho, compreensão e desempenho, foi criado uma nova arquitetura no mercado chamada de REST, que quer dizer em nossa língua Transferência de Estado Representacional. Esse novo modelo vei principalmente para os sistemas distribuídos, criada por Roy Fielding no ano de 2000. Essa organização foi baseada na formatação WWW (World Wide Web) e foi pensada para funcionar sem acarretar problemas com a estrutura que já era utilizada na web. Sem ter tantas das limitações de métodos anteriores como o SOAP, o REST permite o uso de um conjunto de restrições e diretrizes que já existem e que já ditam como os serviços web devem ser construídos, incluindo a comunicação de dados pela internet. Como é simples e flexível, acabou se tornando uma abordagem muito utilizada para a construção das novas APIs, fazendo com que a comunicação entre clientes e servidores sejam mais rápidas e eficientes que anteriormente.

## 2 BENEFÍCIOS
De acordo com Guilherme Lima, professor da plataforma Alura, uma das principais vantagens do sistema REST é a capacidade de o cliente acessar e renderizar os recursos no lado cliente de forma mais transparente. Além disso, o uso de formatos como XML, JSON, e imagens amplia sua versatilidade. REST também possibilita operações como adição, alteração e exclusão de registros, oferecendo grande flexibilidade para o desenvolvimento de aplicações.

## 3 DEFINIÇÕES E HISTÓRICO
De acordo com Ivan de Souza, Rock Content, a arquitetura REST se baseia em cinco princípios fundamentais que definem sua estrutura e funcionamento, o que faz com que ela seja leve e eficiente para a web, o que ajuda na comunicação entre diferentes sistemas e o desenvolvimento de APIs mais escaláveis e flexíveis. São eles:
**3.1	Stateles:** O servidor não mantém informações sobre as sessões dos clientes entre requisições. Cada solicitação do cliente contém todas as informações necessárias para o servidor processar a requisição.

**3.2	Cacheable:** As respostas do servidor podem ser armazenadas em cache pelo cliente, melhorando o desempenho e reduzindo a carga no servidor.

**3.3	Layered System:**  Ela é composta por camadas, cada uma com responsabilidades distintas, aumentando a escalabilidade e a modularidade do sistema.

**3.4	Hypermedia as the Engine of Application State (HATEOAS):** As respostas do servidor podem conter links que descrevem operações ou etapas de fluxo de trabalho relacionadas ao recurso, permitindo uma navegação dinâmica pelo estado da aplicação.

**3.5	Uniform Interface:** A configuração realizada em uma tela deve ser seguida e mantida nas próximas.

## 4 DIFERENÇA PARA OUTRAS ARQUITETURAS
Comparando arquiteturas famosas com o REST podemos ter os seguintes resultados:

 **4.1. 	REST vs SOAP:** SOAP é um protocolo de comunicação que define como os dados devem ser estruturados e transferidos entre sistemas. Ao contrário de REST, que usa métodos HTTP simples (GET, POST, PUT, DELETE) e URLs para expor recursos, SOAP utiliza uma estrutura mais complexa e formal, geralmente empregando XML para troca de mensagens. Embora SOAP ofereça maior segurança e suporte a transações, REST é considerado mais leve, flexível e fácil de usar, tornando-se uma escolha mais comum em novas aplicações web.

 **4.2.	REST vs GraphQL:** GraphQL, por outro lado, é um estilo arquitetural que permite aos clientes especificar exatamente quais dados precisam, ao invés de receber uma resposta pré-definida como ocorre em REST. Enquanto REST segue uma abordagem mais simples e fácil de implementar, GraphQL é mais poderoso e flexível em termos de personalização de respostas, permitindo ao cliente solicitar dados de forma mais eficiente. No entanto, essa flexibilidade pode aumentar a complexidade da implementação e manutenção da API, especialmente em grandes aplicações.

## 5 CONCLUSÃO
A arquitetura REST foi de grande ajuda no desenvolvimento de APIs, pois oferece uma abordagem simples, escalável e compatível com a forma que a web trabalha no momento. Seus princípios fundamentais tornam REST uma escolha popular para construir sistemas distribuídos e serviços web, fazendo com que seja muito adotada para novos projetos, o que reflete sua eficácia em aplicações web modernas.

## 6 REFERENCIAS BIBLIOGRÁFICAS
LIMA, Guilherme. REST: Conceito e fundamentos, 2020. Disponível em:[ https://www.alura.com.br/artigos/rest-conceito-e-fundamentos](https://www.alura.com.br/artigos/rest-conceito-e-fundamentos). Acesso em: 26 out. 2024.

Sousa, Ivan: Saiba o que é REST (Representational State Transfer) e como usá-lo neste tutorial, 2020. Disponível em: https://rockcontent.com/br/blog/rest/. Acesso em: 26 out. 2024.

Ferreira, Willian: Estruturação de Aplicações Distribuídas com a Arquitetura REST, 2016. Disponível em: https://seer.uniacademia.edu.br/index.php/cesi/article/view/812. Acesso em:  26 out 2024.

Junior, Antonio: ARQUITETURA REST API E DESENVOLVIMENTO DE UMA APLICAÇÃO WEB SERVICE. 2019. Disponível em: https://raam.alcidesmaya.com.br/index.php/projetos/article/view/97. Acesso em: 26 out. 2024.