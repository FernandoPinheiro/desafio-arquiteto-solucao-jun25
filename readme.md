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
    - [Arquitetura de Solução](./doc/Desenho%20de%20Solução.drawio) - neste desenho temos o melhor detalhamento da arquitetura funcional, a primeira aba [Visão Funcional (C4 Model)] com os diagramas de contexto (c4) e container (c4). Na aba [Deploy], temos a visão de instalação, ambiente de execução e segregação de redes, para essa solução. Obs.: para esse desenho foi utilizada a ferramenta Draw.io\

### ADRs

- ADR-0001: O Controle do fluxo de caixa é de responsabilidade do sistema contábil.
    - Justificativa: Considerando que o controle de fluxo de caixa é uma capacidade corporativa e atrelada à contabilidade, não somente ao front de vendas, separamos essa funcionalidade para um sistema contábil corporativo. Para fins de simplificação da arquitetura, ele deve concentrar todas as movimentações financeiras, para gerar as visões gerenciais consolidadas, para que a alta gestão possa tomar decições com base na performance financeira da empresa.

- ADR-0002: Casos de uso de checkout não exaustivo 
    - Justificativa: O sistema de checkout tem apenas a finalidade de ilustrar dois casos de uso escolhidos para o desafio, logo, o foco será no detalhamento e construção do Sistema contábil.

- ADR-0003: Modelo de contabilidade com base em eventos cotábeis e roteiros contábeis
    - Justificativa: No sistema contábil utilizaremos o conceito de evento contábil, onde um evento contábil (uma venda, por exemplo) será recebido pelo sistema contábil que terá internamente o conceito de roteiros contábies, que são efetivamente as movientações de débito e credito nas contas contábeis, inclusive Caixa. Com isso, não precisaremos vazar o domínio contábil para sistemas que não são especializados em contabilidade e assim mantemos a responsabilidade centralizada e privada ao sistema contábil. Logo, o sistema contábil fornecerá uma interface simples e intuitiva para os demais sistemas, como o sistema de checkout, por exemplo.