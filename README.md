ï»¿# SIL Loop R

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


**[PortuguêÂªs](README.md) êÂ· [English](README.en.md) êÂ· [EspaêÂ±ol](README.es.md)**

Framework local para transformar ocorrêÂªncias em aprendizados revisêÂ¡veis: registre evidêÂªncias, proponha melhorias, decida em lote e acompanhe a validade das regras.

[Guia de uso](https://linnoff88-dev.github.io/arckhe-/guia/) êÂ· [Arquitetura e decisêÂµes](docs/architecture.md) êÂ· [Skill](skills/arckhe-sil-loop-r/SKILL.md)

ê°Å¸Å½Â¬ VêÂ­deo: https://www.youtube.com/shorts/Y7VrT6ljwlM

## O que estêÂ¡ implementado

- CLI Python sem dependêÂªncias externas e sem chamadas de API.
- OcorrêÂªncias, propostas, experimentos com prazo e regras permanentes com decisêÂ£o explêÂ­cita.
- SolicitaêÂ§êÂ£o de aprovaêÂ§êÂ£o por frequêÂªncia em dias, releases ou quantidade de propostas.
- RevisêÂ£o por idade, ausêÂªncia de citaêÂ§êÂµes e mudanêÂ§a de arquivos associados.
- PromoêÂ§êÂ£o das regras vinculantes para um bloco delimitado no AGENTS.md (ou outro arquivo de instruêÂ§êÂ£o), vigiada pelo `check`; degrau de proteêÂ§êÂ£o e vazamento conhecido por regra (v1.1).
- HistêÂ³rico de decisêÂµes e evidêÂªncias, armazenamento SQLite transacional e exportaêÂ§êÂ£o JSON.
- Skill e templates distribuêÂ­dos no repositêÂ³rio, sem instalaêÂ§êÂ£o automêÂ¡tica.

## ComeêÂ§ar

Requer Python 3.10 ou mais recente e Git para clonar. NêÂ£o exige servidor, conta ou chave.

```bash
git clone https://github.com/linnoff88-dev/sil-loop-r.git
cd sil-loop-r
python3 sil.py --help
python3 scripts/demo.py
python3 -m unittest discover -s tests -v
```

A demonstraêÂ§êÂ£o usa um diretêÂ³rio temporêÂ¡rio e decisêÂµes fictêÂ­cias identificadas. NêÂ£o instala nem configura o framework em seus projetos.

Para acompanhar um projeto escolhido por vocêÂª:

```bash
python3 sil.py --project /caminho/do/projeto init
python3 sil.py --project /caminho/do/projeto occurrence \
  --title "Teste acessou serviêÂ§o incorreto" \
  --evidence "Log local: a porta jêÂ¡ estava ocupada" \
  --cause "Servidor iniciou sem validar a porta"
python3 sil.py --project /caminho/do/projeto lesson \
  --occurrence O0001 --proposal "Abortar quando a porta estiver ocupada" \
  --scope "InicializaêÂ§êÂ£o do servidor de testes"
python3 sil.py --project /caminho/do/projeto status
```

Use os IDs retornados pela CLI; O0001 e L0001 sêÂ£o os primeiros IDs de um projeto vazio. Acrescente `--watch caminho/relativo` ao criar uma liêÂ§êÂ£o para monitorar arquivos existentes. O framework detecta mudanêÂ§a de conteêÂºdo, nêÂ£o julga automaticamente seu significado.

## AprovaêÂ§êÂ£o e frequêÂªncia

PadrêÂ£o: solicitar decisêÂ£o apêÂ³s **7 dias, 2 releases ou 5 novas propostas**, o que ocorrer primeiro. `request` prepara o lote e registra o lembrete; o agente apresenta a pergunta ao usuêÂ¡rio. NêÂ£o hêÂ¡ notificaêÂ§êÂµes em segundo plano nem envio de mensagens.

```bash
python3 sil.py --project /caminho/do/projeto config \
  --approval-days 7 --approval-releases 2 --approval-batch 5 \
  --review-days 30 --uncited-releases 5
python3 sil.py --project /caminho/do/projeto request
```

Somente depois de aprovaêÂ§êÂ£o explêÂ­cita para a proposta:

```bash
python3 sil.py --project /caminho/do/projeto decide L0001 adopt \
  --approved-by "ResponsêÂ¡vel" --reason "Aprovado apêÂ³s revisar a evidêÂªncia"
```

Alternativas: `reject`, `defer --until AAAA-MM-DD` ou `trial --until AAAA-MM-DD --criterion "critêÂ©rio verificêÂ¡vel"`. Datas precisam ser futuras; a pendêÂªncia vence no prêÂ³prio dia. Um experimento permanece identificado como provisêÂ³rio atêÂ© adoêÂ§êÂ£o ou rejeiêÂ§êÂ£o.

O nome em `--approved-by` êÂ© uma declaraêÂ§êÂ£o registrada, nêÂ£o autenticaêÂ§êÂ£o. A skill deve respeitar a decisêÂ£o humana. Nunca aprovar pelo silêÂªncio. Registrar um lembrete nêÂ£o resolve a pendêÂªncia nem faz `check` passar.

## Evitar regras obsoletas

Regras permanentes sêÂ£o sinalizadas para revisêÂ£o em **30 dias**, apêÂ³s **5 releases sem citaêÂ§êÂ£o** ou quando um arquivo associado muda/desaparece. A ausêÂªncia de uso nêÂ£o retira uma regra automaticamente.

```bash
python3 sil.py --project /caminho/do/projeto context
python3 sil.py --project /caminho/do/projeto check
python3 sil.py --project /caminho/do/projeto review R0001 keep \
  --approved-by "ResponsêÂ¡vel" --reason "Ainda protege um caso raro; teste revisado"
```

`review` tambêÂ©m aceita `revise --text "nova regra"` e `retire`. Cada decisêÂ£o mantêÂ©m o histêÂ³rico. Uma revisêÂ£o renova a data; alterar o texto ou a impressêÂ£o dos arquivos invalida o registro anterior de verificaêÂ§êÂ£o. MudanêÂ§as de `review-days` valem na prêÂ³xima adoêÂ§êÂ£o/revisêÂ£o, sem reescrever datas jêÂ¡ registradas.

`cite` registra uma aplicaêÂ§êÂ£o real da regra. `verify` registra os resultados positivos e negativos de testes jêÂ¡ executados; nêÂ£o executa comandos nem certifica que um relato êÂ© verdadeiro. Consulte a ajuda dos subcomandos.

## Como o agente participa

Leia ou instale voluntariamente [skills/arckhe-sil-loop-r/SKILL.md](skills/arckhe-sil-loop-r/SKILL.md) no seu assistente. No comeêÂ§o, ele consulta `context`; durante o trabalho, registra ocorrêÂªncias e propêÂµe liêÂ§êÂµes; no fechamento, consulta `status` e apresenta aprovaêÂ§êÂµes vencidas. O framework nêÂ£o observa conversas por conta prêÂ³pria nem treina modelos.

Regras nêÂ£o alteram cêÂ³digo, hooks ou CI. O arquivo de instruêÂ§êÂ£o sêÂ³ muda quando vocêÂª executa `promote --write` (prêÂ³xima seêÂ§êÂ£o). Uma regra nova nêÂ£o pode substituir as instruêÂ§êÂµes de maior prioridade do usuêÂ¡rio.

## PromoêÂ§êÂ£o: a regra chega êÂ  prêÂ³xima sessêÂ£o

Uma regra guardada sêÂ³ no banco nêÂ£o êÂ© lida por uma sessêÂ£o nova. Para cada regra ativa, responda: *quebrar esta regra numa sessêÂ£o que nunca consulta o SIL causa dano real?* Se sim, marque-a como vinculante. Registre tambêÂ©m o degrau de proteêÂ§êÂ£o (`prose`, `checklist`, `test`, `probe`, `hook`, `server`) e como ela pode ser contornada.

```bash
python3 sil.py --project /caminho/do/projeto enforce R0001 \
  --binding yes --rung hook --leak "git push --no-verify" \
  --approved-by "ResponsêÂ¡vel" --reason "Deploy errado derruba o app"
python3 sil.py --project /caminho/do/projeto promote          # mostra o diff, nêÂ£o grava
python3 sil.py --project /caminho/do/projeto promote --write  # grava o bloco no AGENTS.md
```

O bloco fica entre `<!-- sil-loop-r:begin ê¢â¬Â¦ -->` e `<!-- sil-loop-r:end -->`; o resto do arquivo êÂ© preservado. Use `--file CLAUDE.md` (ou outro caminho relativo) se preferir; o êÂºltimo arquivo gravado passa a ser o padrêÂ£o. No Claude Code, um `CLAUDE.md` cuja primeira linha êÂ© `@AGENTS.md` carrega o mesmo bloco.

Depois da primeira regra vinculante, `check` retorna 1 enquanto o bloco estiver ausente, desatualizado (regra revisada, retirada ou desvinculada) ou corrompido, e quando o arquivo nêÂ£o pode ser lido. `status` lista em `prose_binding` as regras vinculantes que ainda dependem sêÂ³ de texto: candidatas a subir um degrau.

Opcional, sem instalaêÂ§êÂ£o automêÂ¡tica: `context --brief` imprime um resumo curto para um hook de inêÂ­cio de sessêÂ£o do seu agente.

## Dados e limites

O estado fica em `.sil/state.sqlite3` dentro do projeto escolhido. Essa pasta êÂ© privada por convenêÂ§êÂ£o e deve ser ignorada no Git do projeto consumidor. O comando `init` nêÂ£o altera seu `.gitignore`: confira-o antes de publicar. Guarde apenas evidêÂªncias apropriadas, nunca credenciais ou logs sensêÂ­veis.

```bash
python3 sil.py --project /caminho/do/projeto export > historico-sil.json
```

Revise a exportaêÂ§êÂ£o antes de compartilhar. Para backup restaurêÂ¡vel, copie `.sil/state.sqlite3` com a CLI parada. JSON êÂ© uma exportaêÂ§êÂ£o de auditoria; importaêÂ§êÂ£o/mesclagem ainda nêÂ£o existe. SQLite serializa gravaêÂ§êÂµes locais, mas nêÂ£o oferece sincronizaêÂ§êÂ£o entre mêÂ¡quinas ou autenticaêÂ§êÂ£o multiusuêÂ¡rio.

SaêÂ­das de `check`: **0** sem pendêÂªncias vencidas, revisêÂµes sinalizadas ou promoêÂ§êÂ£o desatualizada; **1** requer decisêÂ£o, revisêÂ£o ou `promote --write`; **2** erro de armazenamento, entrada ou configuraêÂ§êÂ£o. A CLI nêÂ£o instala bloqueios de publicaêÂ§êÂ£o. FrequêÂªncias sêÂ£o avaliadas quando alguêÂ©m executa os comandos; nêÂ£o existe daemon ou agendamento instalado.

## LicenêÂ§a

CêÂ³digo e documentaêÂ§êÂ£o autorais sob MIT. Materiais privados usados como referêÂªncia nêÂ£o integram a distribuiêÂ§êÂ£o.

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>