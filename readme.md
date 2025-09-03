# Fernando Pinheiro Campos

## Desafio Arquiteto de Soluções - OpenCircle

### Premissas:

- Compreensão dos Requisitos de Negócios: O Arquiteto de Soluções deve entender profundamente os requisitos funcionais e não funcionais da organização. Isso inclui compreender as capacidades necessárias para gerarvalor.
- Arquitetura Corporativa: O foco deve estar na criação de arquiteturas que se alinhem com o contexto de cada negócio. Isso envolve definir processos, etapas e responsabilidades de forma isolada ou integrada.
- Escalabilidade: Garanta que a arquitetura possa lidar com o aumentoda carga de trabalho sem degradação significativa do desempenho. Considere dimensionamento horizontal, balanceamento de carga e estratégias de cache.
- Resiliência: Projete para a recuperação de falhas. Isso inclui redundância, failover, monitoramento proativo e estratégias de recuperação.
- Segurança: Proteja os dados e sistemas contra ameaças. Implemente autenticação, autorização, criptografia e mecanismos de proteção contra ataques.
- Padrões Arquiteturais:  Escolha padrões adequados, como microsserviços, monolitos, SOA ou serverless. Considere trade-offs entre simplicidade e flexibilidade.
- Integração: Defina como os componentes se comunicarão. Avalie protocolos, formatos de mensagem e ferramentas de integração.
- Requisitos Não-Funcionais: Otimize para desempenho, disponibilidade e confiabilidade. Defina métricas e metas claras.
- Documentação: Registre decisões arquiteturais, diagramas e fluxos de dados. Isso facilita a comunicação e a manutenção.

### Entregas:
- Mapeamento de domínios funcionais e capacidades de negócio
- Refinamento do Levantamento de requisitos funcionais e não funcionais
- Desenho da solução completo (Arquitetura Alvo)
- Justificativa na decisão/escolha de ferramentas/tecnologias e de tipo de arquitetura
- Hospedar em repositório publico (GitHub)
    - Todas as documentações de projeto devem estar no repositório

- Plus
    - Desenho da solução da Arquitetura de Transição (se necessária, con-siderando uma migração de legado)
    - Monitoramento e Observabilidade


### Solução 

Para termos uma visão mais contextualizada, vamos imaginar as capacidades especificas sendo utilizadas em dois casos de uso.
-   vendas
-   devoluções

Os Desenhos estão nos seguintes caminhos:\
    - [Arquitetura de Negócio](./doc/desafio-arquiteto-solucao-jun25-FernandoPinheiro.html) - neste desenho é apresentada uma visão integradas das necessidades do negócio, da estratégia do negócio, através do mapa de capacidades, da arquitetura do negócio, essencial para esse desafio e a conexão com a arquitetura funcional(aplicacional). Obs.: para esse desenho foi utilizada a ferraemnta architool, com a linguagem archimate\
    - [Arquitetura de Solução](./doc/Desenho%20de%20Solução.drawio) - neste desenho temos o melhor detalhamento da arquitetura funcional, a primeira aba [Visão Funcional (C4 Model)] com os diagramas de contexto (c4) e container (c4). Na aba [Deploy], temos a visão de instalação, ambiente de execução e segregação de redes, para essa solução. Obs.: para esse desenho foi utilizada a ferramenta Draw.io

Para melhor experiencie, clone esse repositório e abra os arquivos localmente. 

No caso do archimate, pode ser aberto o arquivo desafio-arquiteto-solucao-jun25-FernandoPinheiro.html diretamente no browser ou se preferir abrir no architool, pode baixar e instalar a ferramenta gratuitamente no site do [archimate](https://www.archimatetool.com/download/), para então abrir o desafio-arquiteto-solucao-jun25-2.archimate.

No caso do draw.io, a melhor opção é baixar e instalar o [Draw.io](https://github.com/jgraph/drawio-desktop/releases/tag/v28.1.2)

### ADRs

- ADR-0001: O Controle do fluxo de caixa é de responsabilidade do sistema contábil.
    - Justificativa: Considerando que o controle de fluxo de caixa é uma capacidade corporativa e atrelada à contabilidade, não somente ao front de vendas, separamos essa funcionalidade para um sistema contábil corporativo. Para fins de simplificação da arquitetura, ele deve concentrar todas as movimentações financeiras, para gerar as visões gerenciais consolidadas, para que a alta gestão possa tomar decições com base na performance financeira da empresa.

- ADR-0002: Casos de uso de checkout não exaustivo 
    - Justificativa: O sistema de checkout tem apenas a finalidade de ilustrar dois casos de uso escolhidos para o desafio, logo, o foco será no detalhamento e construção do Sistema contábil.

- ADR-0003: Modelo de contabilidade com base em eventos cotábeis e roteiros contábeis
    - Justificativa: No sistema contábil utilizaremos o conceito de evento contábil, onde um evento contábil (uma venda, por exemplo) será recebido pelo sistema contábil que terá internamente o conceito de roteiros contábies, que são efetivamente as movientações de débito e credito nas contas contábeis, inclusive Caixa. Com isso, não precisaremos vazar o domínio contábil para sistemas que não são especializados em contabilidade e assim mantemos a responsabilidade centralizada e privada ao sistema contábil. Logo, o sistema contábil fornecerá uma interface simples e intuitiva para os demais sistemas, como o sistema de checkout, por exemplo.

- ADR-0004: Utilização do Opentelemetry como padrão de monitoramento, com um cluster em modo gateway como coletor.
    - Justificativa: O opentelemetry é um padrão aberto suportado por várias ferramentas de observabilidade. com ele conseguimos padronizar o modelo de coleta e ingestão de sinais de aplicações e ambientes a direcionar as a ferramenta que desejar, diminuindo o lockin com fornecedor e os custos de manutenção

- ADR-0005: Utilização do Datadog como ferramenta de observabilidade, plugada ao Opentelemetry gateway
    - Justificativa: O datadog é uma solução robusta e completa, de mercado, que pode ser adquirida de maneira modular, para as necessidades específicas, podendo, neste caso, ser planejada a aquisição de cada modulo conforme a evolução do grau de maturidade do monitoramento.

- ADR-0005: Utilização de fila mensageria P2P para processamento dos eventos contábeis. 
    - Justificativa: A fim de evitar indisponibilidade na integração com o sistema contábil, utilizaremos o armazenamento e comunicação das mensagens através de uma fila P2P. O uso de uma API na frente é para que não tenhamos que expor a fila diretamente para fora do domínio, considerando a possivel evolução do serviço para uso na internet, antecipando a possibilidade de distribuição geografica dos serviços da empresa. Através da fila, podemos manter o serviço funcional e escalavel, mesmo com um aumento significativo de eventos contábies, sem impactar o sistema de checkout. O serviço responsável pelo processamento dos eventos pode ser escalado horizontalmente, idependentemente do sistema de checkout.

- ADR-0005: Manter o sistema Legado contábil isolado das demais aplicações, expondo as funcionalidades atráves de APIs ou Filas de mensageria. 
    - Justificativa: Como normalmente sistemas legados têm várias interfaces de formatos distintos (nesse caso, representamos um sistema em cobol no maninframe, trocando arquivo sequencial), o importante é mapear essas interfaces e ir migrando-as para para estruturas padronizadas via apis ou filas de mensageria, estrangulando gradativamente a integração dos demais sistemas com o legado, isolando cada vez mais o legado.

- ADR-0006: Fornecer relatórios contábeis à partir de uma base analitica dentro do domínio contábil.
    - Justificativa: Para simplificar a definição do desafio, optai pela criação de relatórios dentro do próprio contexto contábio, porém através de uma base NoSQL de documentos (mongoDB) com as projetções na estrutura necessária para os relatório, reduzindo o custo de processamento e separando a base transacional da base informacional. A idéia de manter a base gerencial segregada da transacional, porém dentro do domínio da contabilidade, provendo serviço de dados por meio de uma API (ou poderia ser outro tipo de interface de integração de dados) segue alguns principios de Data Mesh, onde temos dentro do próprio domínio a responsabilidade pelo processamento e qualidade dos dados informacionais. O que precisamos evoluir aqui é um modelo de governança e integração corporativa, para que mesmo de maneira segregada, as estruturas sejam mapeadas e compartilhadas com os demais times. Aqui também temos o ganho de ter cada time responsável por toodo o domínio, eliminando a necessidade de um time de engenharia de dados centralizado. O ponto de atenção aqui é ter uma forte governaça para terntar mitigar o risco de despadronização e falta de documentação.

- ADR-0007: O serviço deve estar disponivel 99,999% do tempo, 24/7, porém não dever ser parte crítica do negćio
    - Justificativa: Por não ser um sistema de missão crítica, o serviço de contabilização terá seu risco de idisponibilidade mitigado atráves de monitoramenteo pró ativo das aplicações e filas, dentro do padrão definido com OpenTelemetry e DataDog. Além disso, utilizaremos uma Fila P2P para fazer a quebra de dependencia entre os serviços de missão crítica, que integram com o serviço contábil e o processamento contábil em si. Com isso, podemos ter SLAs de disponibilidade distintas para os serviços e não impactar os serviço com maior disponibilidade.

- ADR-0008: Utilizar kubernetes como ambiente de execução, para escalabilidade horizontal de aplicações stateless.
    - Justificativa: A infra utilizada será um cluster kuberntes, para portar a aplicação stateless escalavel horizontalmente, recebendo as requisições via fila de mensageria. A api que recebe os eventos e enfileira deve escalar de acordo com a carga. O serviço de processamento de eventos contábies deve escalar de acordo com o volume de mensagens a ser processadas na fila.

- ADR-0009: Trabalharemos com uma rede privada onde o serviço de contabilidade firacá restrito, para comunicação com os demais serviços, geograficamente distribuídos.
    - Justificativa: Por ser um serviço de uso corporativo, exclusivo do time de finanças e gerencial, recomenda-se que esse serviço fique em rede privada corporativa e as integrações com outras redes sejam gerenciadas aprovadas em fluxo definido pelo time de infra/telecom 

- ADR-0010: Web Application Firewall, para mitigar ataques externos ou mesmo ataques internos
    - Justificativa: Por mais que o ambiente esteja em uma rede privada, recomenda-se fortemente o uso de um web application firewall, para evitar ataques, mesmo que sejam internos, ou acessos indevidos de equipamentos não autorizados, através de uma white-list, sendo os demais acesso bloqueados por padrão.

- ADR-0011: Toda comunicação com o domínio de contabilidade deverá ser feita atráves de certificado cruzado, assinado.
    - Justificativa: como mecanismo de segurança adicional, utilizaremos um certificado cruzado, assinado, entre o sistema contábil e os serviços consumidores, para que não corramos o risco de fraude interna utilizando esse serviço.

- ADR-0011: Todo uso dos sistemas deve ser feito por pessoas autenticadas em serviço de IAM e autorizado por policies devidamente segregadas por função e geridas por time de Gestão de Acessos. 
    - Justificativa: seguindo o princípio da ISO 27001 de não repudio, toda pessoa deverá ter usuário no serviço de gestão de identidades corporativo e atrelado a esse usuário as devidas permissẽos, geridas pelo time de controle de acessos. Cada funcionalidade deverá verificar tanto identidade quanto autoridade, para permitir ou negar o uso do serviço.