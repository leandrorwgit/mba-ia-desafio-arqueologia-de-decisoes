# Arqueologia de decisões da Horalis

Este fork reconstrói decisões e arquitetura atual usando o código, o histórico Git e os rastros entregues. Mantive as afirmações ligadas às evidências; quando elas não explicam um motivo, marquei `Needs Input` em vez de completar a lacuna com uma hipótese.

## Ferramentas de IA e papéis

Usei **Codex (GPT)** como assistente de leitura e redação. Pedi sínteses de evidências, organizei o formato das ADRs, HLD e C4 e revisei cada afirmação contra arquivos, commits e rastros locais. O terminal Git foi a fonte para hashes e cronologia; a IA não foi tratada como fonte factual. Não usei gerador autônomo de diagramas nem agentes paralelos.

## Como conduzi a investigação

1. Li `contexto/LEIA-ME.md` antes dos demais rastros para entender lacunas e limitações.
2. Conferi o documento de arquitetura de 2019, as atas, e-mail, Slack e postmortem; extraí decisões, motivos, alternativas e divergências.
3. Cruzei cada evento com `git log`, arquivos alterados e estado atual. Excluí versões e pilotos revertidos do retrato atual.
4. Escrevi ADRs cronológicas e relacionei substituição/dependência; onde o histórico não sustenta razão, usei `Needs Input`.
5. Inspecionei rotas, configuração, modelos e compose no HEAD para elaborar HLD e C4.
6. Listei candidatos não documentados como ADR pela regra dos 3 Es: estrutural, evidente e estável.

## Prompts usados/adaptados

```text
Leia os arquivos de contexto e extraia somente decisões explicitamente sustentadas.
Para cada uma, informe: data, alternativas registradas, motivo textual, consequências
registradas, caminhos e commits candidatos. Separe fato de inferência; onde a fonte
não responde, escreva Needs Input. Não transforme uma correção ou ajuste operacional
em decisão arquitetural sem evidência.
```

```text
Compare esta proposta de ADR com os rastros e o git. Verifique se há uma decisão
única, se cada motivo e alternativa tem fonte, se data está dentro da janela entre
discussão e implementação, se hash e caminho existem, e se outra fonte diverge.
Aponte frases sem evidência e proponha remoção ou Needs Input; não complete lacunas.
```

```text
Descreva o estado atual apenas com base no HEAD: compose, rotas, configuração,
models e serviços. Liste containers atuais e fluxos/protocolos. Não inclua serviços
removidos e não infira infraestrutura de produção além dos rastros explícitos.
```

## Erros de IA identificados

- **Tratar Meilisearch como parte atual.** Uma síntese inicial destacou a integração de busca como arquitetura vigente. O Slack de `contexto/slack/geral.md` (09/05 a 07/06/2023) registra piloto e reversão; os commits `307e564` e `c99efbb` removem as mudanças. Corrigi o HLD e os diagramas para não incluir o serviço.
- **Atribuir economia de RDS como motivo da unificação.** O comentário de Helena em `contexto/slack/geral.md` (17/10/2023) sugere esse motivo. A ata contemporânea `contexto/atas/2022-05-20-reuniao-tenancy.md` diz explicitamente que economia era efeito colateral e que o motivo era o deploy longo/estado misto, corroborado pelo postmortem. Registrei a divergência na ADR-008 e adotei a ata da decisão.
- **Confundir armazenamento de sessão com mecanismo atual do banco.** O documento de 2019 descreve arquivos locais; a thread de `contexto/slack/arquitetura.md` (10/08/2021) registra migração das sessões para Redis. Mantive Redis como estado atual com base também em `config/session.php`.

## Navegação sugerida

1. [Índice e linha do tempo das ADRs](docs/adrs/README.md)
2. ADRs individuais em `docs/adrs/` (cada uma tem evidências e consequências)
3. [HLD do estado atual](docs/HLD.md)
4. Diagramas C4: [C1 contexto](docs/c4/horalis-c1.puml), [C2 containers](docs/c4/horalis-c2.puml), [C3 componentes](docs/c4/horalis-c3.puml)

O enunciado original foi substituído por este relato, conforme solicitado. O contexto preservado em `contexto/` e os commits anteriores são as fontes primárias desta entrega.
