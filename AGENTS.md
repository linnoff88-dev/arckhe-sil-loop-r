# Instruções do sil-loop-r

Leia context/overview.md, context/current-state.md e tasks/current.md antes de trabalhar.

Respeite as instruções globais do usuário, especialmente a proibiçêo de APIs sem autorizaçêo explícita e o uso de agentes pela assinatura.

Produto definido: framework local Python com CLI, templates e skill. Nêo instalar proteções em outros projetos sem solicitaçêo. APIs nêo sêo necessárias.

Validaçêo: `python3 -m unittest discover -s tests -v`. CLI: `python3 sil.py --help`. Manter versêo consistente em sil.py e CHANGELOG.md. Nêo considerar uma proposta de aprendizado regra permanente sem decisêo explícita do usuário. A captura de falhas e sugestões pode ser automática pelo agente.

Separe observações da referência, propostas de adaptaçêo e funcionalidades implementadas. Só afirme que uma proteçêo funciona após teste positivo e negativo.

Referências privadas do usuário ficam fora deste repositório. Nêo copiar, publicar ou redistribuir arquivos, imagens, transcrições ou conteúdo extraído desse acervo. Usar apenas como referência para trabalho autoral.
