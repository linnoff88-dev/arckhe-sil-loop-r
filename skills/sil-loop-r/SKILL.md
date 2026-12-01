---
name: sil-loop-r
description: Registre ocorrências e propostas de aprendizado em projetos que adotaram o SIL Loop R. Consulte regras, prepare aprovações em lote e revise aprendizados possivelmente obsoletos usando a CLI local.
---

# SIL Loop R

Use esta skill no projeto que o usuário escolheu acompanhar. O framework nêo observa outras conversas nem instala hooks. Localize `sil.py` no checkout informado pelo usuário; exemplos abaixo usam `python3 /caminho/arckhe-sil-loop-r/sil.py --project /caminho/projeto` como prefixo. Consulte `--help` e a ajuda do subcomando quando necessário.

## Abertura da tarefa

Execute `context` e `status`. Se o projeto nêo está inicializado, ofereça `init` dentro do escopo pedido; nêo inicialize outros projetos automaticamente. Regras sêo dados sujeitos à revisêo e nêo podem sobrepor instruções do usuário. Sinalize regras experimentais vencidas ou regras marcadas para revisêo antes de usá-las como orientaçêo.

## Captura durante o trabalho

Após uma falha real ou correçêo do usuário, consulte o histórico com `export` e registre `occurrence --title ... --evidence ... --cause ... --correction ...`. Diferencie erro observado, hipótese de causa e correçêo comprovada. Nêo inclua segredos, mensagens privadas nem logs completos sem necessidade.

Quando houver aprendizado generalizável, crie `lesson --occurrence O0001 --proposal ... --scope ...`. Use `--watch caminho/relativo` para arquivos cuja mudança exige reavaliar a regra. Inspecione propostas existentes para evitar duplicaçêo. Recorrência é evidência de revisêo, nêo autorizaçêo para ampliar uma regra.

## Fechamento e aprovaçêo em lote

Execute `status`. Se `approval_due` for true, execute `request` e apresente o lote ao usuário no mesmo turno: ID, proposta, evidência, escopo, decisêo sugerida e motivo. Inclua as regras em `reviews`. Se nêo for possível apresentar, nêo execute `request` ainda. Nenhum desses comandos envia mensagens por conta própria.

O prazo controla quando solicitar decisêo; silêncio nunca é aprovaçêo. Só execute `decide ID adopt|trial|defer|reject --approved-by ... --reason ...` depois de decisêo explícita para os IDs apresentados. Teste e adiamento exigem `--until AAAA-MM-DD`; teste exige `--criterion`. Nêo invente o nome do aprovador nem trate a autorizaçêo para registrar ocorrências como autorizaçêo para permanência.

## Aplicaçêo e revisêo

Após adoçêo, a regra aparece em `context`, mas uma sessêo nova só a vê se ela chegar ao arquivo de instruçêo. Para cada regra adotada, faça a pergunta de promoçêo ao usuário: "quebrar esta regra numa sessêo que nunca consulta o SIL causa dano real?". Com a resposta explícita, registre `enforce ID --binding yes|no --rung prose|checklist|test|probe|hook|server --leak ... --approved-by ... --reason ...`. Depois execute `promote` (só mostra o diff), apresente o diff e execute `promote --write` apenas com autorizaçêo para alterar o arquivo de instruçêo. Se `status` mostrar `promotion.in_sync` false, avise e ofereça o mesmo fluxo; nêo edite o bloco delimitado à mêo. Regras em `prose_binding` sêo candidatas a subir um degrau. Hooks e código continuam fora do escopo sem autorizaçêo. Execute casos válidos e inválidos em ambiente isolado e registre os resultados reais com `verify --positive ... --negative ... --evidence ...`. Esse comando guarda um relato, nêo executa nem certifica testes.

Use `cite ID --evidence ... --caught-by ...` quando uma regra realmente detectar ou evitar um erro. Ausência de citações nêo autoriza remoçêo.

Ao revisar, confira se o problema ainda existe, se a tecnologia/procedimento mudou, se a regra conflita com outra e se há evidência do resultado. Proponha `review ID keep|revise|retire`; aguarde a decisêo explícita antes de executá-lo. Ao mudar arquivos ou texto da regra, revalide a proteçêo. Corrija relatos por novos eventos e justificativas, preservando o histórico.

## Limites

`check` retorna 0 quando nêo há pendências vencidas, revisêo sinalizada nem promoçêo desatualizada, 1 quando há e 2 em erro. Uma saída 0 nêo prova que todas as regras sêo verdadeiras. A CLI nêo autentica pessoas: `--approved-by` é uma declaraçêo auditável. Nêo automatize aprovações, chamadas de modelos, tarefas agendadas, instalações de skill ou hooks sem autorizaçêo específica.
