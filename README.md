# SIL Loop R

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


**[PortuguÃªs](README.md) Â· [English](README.en.md) Â· [EspaÃ±ol](README.es.md)**

Framework local para transformar ocorrÃªncias em aprendizados revisÃ¡veis: registre evidÃªncias, proponha melhorias, decida em lote e acompanhe a validade das regras.

[Guia de uso](https://inematds.github.io/sil-loop-r/guia/) Â· [Arquitetura e decisÃµes](docs/architecture.md) Â· [Skill](skills/sil-loop-r/SKILL.md)

ðŸŽ¬ VÃ­deo: https://www.youtube.com/shorts/Y7VrT6ljwlM

## O que estÃ¡ implementado

- CLI Python sem dependÃªncias externas e sem chamadas de API.
- OcorrÃªncias, propostas, experimentos com prazo e regras permanentes com decisÃ£o explÃ­cita.
- SolicitaÃ§Ã£o de aprovaÃ§Ã£o por frequÃªncia em dias, releases ou quantidade de propostas.
- RevisÃ£o por idade, ausÃªncia de citaÃ§Ãµes e mudanÃ§a de arquivos associados.
- PromoÃ§Ã£o das regras vinculantes para um bloco delimitado no AGENTS.md (ou outro arquivo de instruÃ§Ã£o), vigiada pelo `check`; degrau de proteÃ§Ã£o e vazamento conhecido por regra (v1.1).
- HistÃ³rico de decisÃµes e evidÃªncias, armazenamento SQLite transacional e exportaÃ§Ã£o JSON.
- Skill e templates distribuÃ­dos no repositÃ³rio, sem instalaÃ§Ã£o automÃ¡tica.

## ComeÃ§ar

Requer Python 3.10 ou mais recente e Git para clonar. NÃ£o exige servidor, conta ou chave.

```bash
git clone https://github.com/inematds/sil-loop-r.git
cd sil-loop-r
python3 sil.py --help
python3 scripts/demo.py
python3 -m unittest discover -s tests -v
```

A demonstraÃ§Ã£o usa um diretÃ³rio temporÃ¡rio e decisÃµes fictÃ­cias identificadas. NÃ£o instala nem configura o framework em seus projetos.

Para acompanhar um projeto escolhido por vocÃª:

```bash
python3 sil.py --project /caminho/do/projeto init
python3 sil.py --project /caminho/do/projeto occurrence \
  --title "Teste acessou serviÃ§o incorreto" \
  --evidence "Log local: a porta jÃ¡ estava ocupada" \
  --cause "Servidor iniciou sem validar a porta"
python3 sil.py --project /caminho/do/projeto lesson \
  --occurrence O0001 --proposal "Abortar quando a porta estiver ocupada" \
  --scope "InicializaÃ§Ã£o do servidor de testes"
python3 sil.py --project /caminho/do/projeto status
```

Use os IDs retornados pela CLI; O0001 e L0001 sÃ£o os primeiros IDs de um projeto vazio. Acrescente `--watch caminho/relativo` ao criar uma liÃ§Ã£o para monitorar arquivos existentes. O framework detecta mudanÃ§a de conteÃºdo, nÃ£o julga automaticamente seu significado.

## AprovaÃ§Ã£o e frequÃªncia

PadrÃ£o: solicitar decisÃ£o apÃ³s **7 dias, 2 releases ou 5 novas propostas**, o que ocorrer primeiro. `request` prepara o lote e registra o lembrete; o agente apresenta a pergunta ao usuÃ¡rio. NÃ£o hÃ¡ notificaÃ§Ãµes em segundo plano nem envio de mensagens.

```bash
python3 sil.py --project /caminho/do/projeto config \
  --approval-days 7 --approval-releases 2 --approval-batch 5 \
  --review-days 30 --uncited-releases 5
python3 sil.py --project /caminho/do/projeto request
```

Somente depois de aprovaÃ§Ã£o explÃ­cita para a proposta:

```bash
python3 sil.py --project /caminho/do/projeto decide L0001 adopt \
  --approved-by "ResponsÃ¡vel" --reason "Aprovado apÃ³s revisar a evidÃªncia"
```

Alternativas: `reject`, `defer --until AAAA-MM-DD` ou `trial --until AAAA-MM-DD --criterion "critÃ©rio verificÃ¡vel"`. Datas precisam ser futuras; a pendÃªncia vence no prÃ³prio dia. Um experimento permanece identificado como provisÃ³rio atÃ© adoÃ§Ã£o ou rejeiÃ§Ã£o.

O nome em `--approved-by` Ã© uma declaraÃ§Ã£o registrada, nÃ£o autenticaÃ§Ã£o. A skill deve respeitar a decisÃ£o humana. Nunca aprovar pelo silÃªncio. Registrar um lembrete nÃ£o resolve a pendÃªncia nem faz `check` passar.

## Evitar regras obsoletas

Regras permanentes sÃ£o sinalizadas para revisÃ£o em **30 dias**, apÃ³s **5 releases sem citaÃ§Ã£o** ou quando um arquivo associado muda/desaparece. A ausÃªncia de uso nÃ£o retira uma regra automaticamente.

```bash
python3 sil.py --project /caminho/do/projeto context
python3 sil.py --project /caminho/do/projeto check
python3 sil.py --project /caminho/do/projeto review R0001 keep \
  --approved-by "ResponsÃ¡vel" --reason "Ainda protege um caso raro; teste revisado"
```

`review` tambÃ©m aceita `revise --text "nova regra"` e `retire`. Cada decisÃ£o mantÃ©m o histÃ³rico. Uma revisÃ£o renova a data; alterar o texto ou a impressÃ£o dos arquivos invalida o registro anterior de verificaÃ§Ã£o. MudanÃ§as de `review-days` valem na prÃ³xima adoÃ§Ã£o/revisÃ£o, sem reescrever datas jÃ¡ registradas.

`cite` registra uma aplicaÃ§Ã£o real da regra. `verify` registra os resultados positivos e negativos de testes jÃ¡ executados; nÃ£o executa comandos nem certifica que um relato Ã© verdadeiro. Consulte a ajuda dos subcomandos.

## Como o agente participa

Leia ou instale voluntariamente [skills/sil-loop-r/SKILL.md](skills/sil-loop-r/SKILL.md) no seu assistente. No comeÃ§o, ele consulta `context`; durante o trabalho, registra ocorrÃªncias e propÃµe liÃ§Ãµes; no fechamento, consulta `status` e apresenta aprovaÃ§Ãµes vencidas. O framework nÃ£o observa conversas por conta prÃ³pria nem treina modelos.

Regras nÃ£o alteram cÃ³digo, hooks ou CI. O arquivo de instruÃ§Ã£o sÃ³ muda quando vocÃª executa `promote --write` (prÃ³xima seÃ§Ã£o). Uma regra nova nÃ£o pode substituir as instruÃ§Ãµes de maior prioridade do usuÃ¡rio.

## PromoÃ§Ã£o: a regra chega Ã  prÃ³xima sessÃ£o

Uma regra guardada sÃ³ no banco nÃ£o Ã© lida por uma sessÃ£o nova. Para cada regra ativa, responda: *quebrar esta regra numa sessÃ£o que nunca consulta o SIL causa dano real?* Se sim, marque-a como vinculante. Registre tambÃ©m o degrau de proteÃ§Ã£o (`prose`, `checklist`, `test`, `probe`, `hook`, `server`) e como ela pode ser contornada.

```bash
python3 sil.py --project /caminho/do/projeto enforce R0001 \
  --binding yes --rung hook --leak "git push --no-verify" \
  --approved-by "ResponsÃ¡vel" --reason "Deploy errado derruba o app"
python3 sil.py --project /caminho/do/projeto promote          # mostra o diff, nÃ£o grava
python3 sil.py --project /caminho/do/projeto promote --write  # grava o bloco no AGENTS.md
```

O bloco fica entre `<!-- sil-loop-r:begin â€¦ -->` e `<!-- sil-loop-r:end -->`; o resto do arquivo Ã© preservado. Use `--file CLAUDE.md` (ou outro caminho relativo) se preferir; o Ãºltimo arquivo gravado passa a ser o padrÃ£o. No Claude Code, um `CLAUDE.md` cuja primeira linha Ã© `@AGENTS.md` carrega o mesmo bloco.

Depois da primeira regra vinculante, `check` retorna 1 enquanto o bloco estiver ausente, desatualizado (regra revisada, retirada ou desvinculada) ou corrompido, e quando o arquivo nÃ£o pode ser lido. `status` lista em `prose_binding` as regras vinculantes que ainda dependem sÃ³ de texto: candidatas a subir um degrau.

Opcional, sem instalaÃ§Ã£o automÃ¡tica: `context --brief` imprime um resumo curto para um hook de inÃ­cio de sessÃ£o do seu agente.

## Dados e limites

O estado fica em `.sil/state.sqlite3` dentro do projeto escolhido. Essa pasta Ã© privada por convenÃ§Ã£o e deve ser ignorada no Git do projeto consumidor. O comando `init` nÃ£o altera seu `.gitignore`: confira-o antes de publicar. Guarde apenas evidÃªncias apropriadas, nunca credenciais ou logs sensÃ­veis.

```bash
python3 sil.py --project /caminho/do/projeto export > historico-sil.json
```

Revise a exportaÃ§Ã£o antes de compartilhar. Para backup restaurÃ¡vel, copie `.sil/state.sqlite3` com a CLI parada. JSON Ã© uma exportaÃ§Ã£o de auditoria; importaÃ§Ã£o/mesclagem ainda nÃ£o existe. SQLite serializa gravaÃ§Ãµes locais, mas nÃ£o oferece sincronizaÃ§Ã£o entre mÃ¡quinas ou autenticaÃ§Ã£o multiusuÃ¡rio.

SaÃ­das de `check`: **0** sem pendÃªncias vencidas, revisÃµes sinalizadas ou promoÃ§Ã£o desatualizada; **1** requer decisÃ£o, revisÃ£o ou `promote --write`; **2** erro de armazenamento, entrada ou configuraÃ§Ã£o. A CLI nÃ£o instala bloqueios de publicaÃ§Ã£o. FrequÃªncias sÃ£o avaliadas quando alguÃ©m executa os comandos; nÃ£o existe daemon ou agendamento instalado.

## LicenÃ§a

CÃ³digo e documentaÃ§Ã£o autorais sob MIT. Materiais privados usados como referÃªncia nÃ£o integram a distribuiÃ§Ã£o.

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>