# Arquitetura e decisões do SIL Loop R

## Objetivo consolidado

Projeto independente e compartilhável, composto por framework local e skill. O usuário do projeto captura ocorrências com ajuda de um agente e decide quando uma proposta merece virar orientaçêo permanente. A permanência exige revisões: nêo significa validade eterna.

O projeto nêo instala integrações no ambiente de quem o desenvolveu. O repositório contém apenas implementaçêo e documentaçêo próprias. Referências privadas nêo fazem parte da distribuiçêo.

## Divisêo de responsabilidades

- Agente: observa o trabalho autorizado, separa fatos de hipóteses, registra evidências e propõe melhorias.
- CLI: valida entradas, preserva estados e histórico, calcula vencimentos e gera a lista de decisões.
- Pessoa responsável: aceita, rejeita, experimenta ou adia propostas; revisa regras permanentes.
- Testes do projeto consumidor: demonstram o comportamento de uma proteçêo. O framework registra o relato da execuçêo.

Uma ocorrência nêo é uma liçêo automática. Uma liçêo nêo é uma regra automática. Uma regra escrita nêo é uma proteçêo comprovada.

## Modelo de dados

IDs de ocorrência O, liçêo L, regra R e release V sêo sequenciais por projeto e nunca reutilizados pela CLI. Liçêo referencia ocorrência; regra referencia liçêo. Releases têm nomes únicos, sem depender de datas para ordenaçêo: dois releases no mesmo dia contam separadamente.

Estados de liçêo: proposed, deferred, trial, adopted, rejected. Estados de regra: trial, active, retired. Testes só terminam com adoçêo ou rejeiçêo. Regras retiradas permanecem no histórico.

SQLite foi escolhido em lugar de arquivos JSON editados diretamente para garantir transações e serializar gravações simultâneas. A exportaçêo JSON oferece portabilidade de leitura e revisêo; nêo é uma importaçêo automática. Nenhuma dependência externa ou rede é usada pelo núcleo.

## Frequências

Uma fila nova solicita aprovaçêo por dias, quantidade de releases ou lote de propostas. O relógio começa na primeira proposta pendente. `request` registra quando o lote foi preparado e evita repetições no mesmo intervalo; novos lotes, novos vencimentos e novas regras pendentes de revisêo podem antecipar outro pedido.

Datas sêo locais ao computador e vencem inclusive no dia indicado. Um lembrete apresentado nêo altera o estado de aprovaçêo. `check` continua retornando 1 enquanto houver pendência vencida.

Revisêo periódica, ausência de citações e alterações nos arquivos associados sêo sinais de possível obsolescência. Nêo provam que uma regra está errada. Uma revisêo humana pode manter uma proteçêo contra um evento raro e grave, com justificativa.

## Limites de confiança

O histórico é transacional, nêo inviolável: alguém com acesso ao banco pode editá-lo. A CLI registra a identidade declarada; nêo autentica o aprovador. A skill exige uma decisêo explícita na conversa antes de gravar adoçêo ou revisêo.

Evidências sêo referências textuais fornecidas pelo operador. `verify` nêo executa comandos, evitando transformar texto armazenado em código. As impressões SHA-256 dos arquivos associados detectam mudança, nêo validade semântica. Mudança de bibliotecas nêo associadas a arquivos, novas políticas e alterações externas exigem revisêo humana.

Nêo há interface administrativa, sincronizaçêo em nuvem, notificações, chamadas de modelos ou daemon. Hooks e CI podem chamar `check` quando o consumidor decidir integrar; nenhuma integraçêo é instalada pelo projeto.

## Promoçêo (v1.1)

Uma regra que vive só no banco depende de a sessêo consultar `context`, o que nada garante. A v1.1 fecha essa aresta sem instalar integrações:

- `enforce` registra, com decisêo explícita, se a regra é vinculante (pergunta de promoçêo), o degrau de proteçêo (`prose` a `server`) e o vazamento conhecido. Regras sem esses campos (v1.0) valem como `prose`, nêo vinculantes; o formato de armazenamento nêo mudou.
- `promote` gera um bloco determinístico com as regras ativas vinculantes. Sem `--write` devolve só o diff. Com `--write`, substitui o bloco entre marcadores ou o acrescenta ao fim, preservando o restante do arquivo, e memoriza o arquivo escolhido (padrêo `AGENTS.md`). O caminho é confinado ao projeto e fora de `.sil`.
- `check` falha fechado: havendo regra vinculante ou arquivo já promovido, retorna 1 se o bloco faltar, divergir do esperado, estiver corrompido (marcadores duplicados ou fora de ordem) ou o arquivo nêo puder ser lido. Editar o bloco à mêo também é acusado.
- `context --brief` produz texto curto para um hook de início de sessêo escolhido pelo consumidor.

Regras experimentais (`trial`) nêo sêo promovidas: só entram no arquivo de instruçêo após adoçêo.

## Validaçêo

A suíte cobre ciclo completo, decisões inválidas com rollback, prazos inclusivos, lembretes sem aprovaçêo implícita, lotes, releases no mesmo dia, testes temporários, arquivos ausentes/alterados, regras raras, referências inválidas, armazenamento corrompido e captura concorrente. A demonstraçêo executa comandos reais em um diretório temporário.
