# AI CoE Playbook

[![ORCID](https://img.shields.io/badge/ORCID-0009--0006--0765--4201-A6CE39?logo=orcid&logoColor=white)](https://orcid.org/0009-0006-0765-4201)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.20357199.svg)](https://doi.org/10.5281/zenodo.20357199)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Last commit](https://img.shields.io/github/last-commit/EdneiMonteiro/ai-coe-playbook)](https://github.com/EdneiMonteiro/ai-coe-playbook/commits)

Guia prático, artigos e artefatos operacionais para estruturar, governar e evoluir Centros de Excelência em Inteligência Artificial (AI CoE / CoE de IA).

Este repositório começou com o artigo **Centro de Excelência em Inteligência Artificial (CoE de IA)** e evoluiu como um playbook vivo: artigo principal + artefatos operacionais (charter, RACI, avaliação de risco) + mecanismo de assessment de maturidade + diagramas + referências consolidadas.

**Primeira visita?** Comece por [`COMECE-AQUI.md`](COMECE-AQUI.md): o caminho mínimo para cada perfil de leitor, sem precisar ler tudo.

## Conteúdo principal

### Artigo

- [`artigos/coe-ia-playbook.md`](artigos/coe-ia-playbook.md): artigo principal em Markdown
- [`artigos/coe-ia-playbook.html`](artigos/coe-ia-playbook.html): versão HTML standalone

### Artefatos operacionais

- [`artefatos/charter-coe-ia.md`](artefatos/charter-coe-ia.md): charter-modelo resumido
- [`artefatos/raci-coe-ia.md`](artefatos/raci-coe-ia.md): RACI de referência
- [`artefatos/template-avaliacao-risco-ia.md`](artefatos/template-avaliacao-risco-ia.md): template de avaliação de risco operacional

### Assessment de maturidade

- [`assessment/README.md`](assessment/README.md): mecanismo de assessment de maturidade com gates go/no-go, modos diagnóstico/auditoria e board pack executivo
- [`assessment/modelo-maturidade-coe-ia.md`](assessment/modelo-maturidade-coe-ia.md): modelo de 10 dimensões × 4 níveis
- [`assessment/questionario-assessment.md`](assessment/questionario-assessment.md): 50 perguntas com rubrica observável e marcações de criticidade
- [`assessment/criterios-pontuacao.md`](assessment/criterios-pontuacao.md): escala, regras de contenção, gates operacionais e amostragem anti-gaming
- [`assessment/relatorio-template.md`](assessment/relatorio-template.md): relatório auditável completo
- [`assessment/board-pack-template.md`](assessment/board-pack-template.md): destilação executiva de uma página
- [`assessment/exemplo-preenchido.md`](assessment/exemplo-preenchido.md): assessment completo de uma organização fictícia, do questionário ao board pack
- [`assessment/calculadora/`](assessment/calculadora/): script que aplica escala, contenções, pesos e sensibilidade sobre um CSV de notas

### Diagramas (Mermaid)

- [`diagramas/01-hub-spoke-federado.md`](diagramas/01-hub-spoke-federado.md): modelo hub-and-spoke + direitos de decisão
- [`diagramas/02-fluxo-intake-handoff.md`](diagramas/02-fluxo-intake-handoff.md): ciclo de vida operacional com gates
- [`diagramas/03-modelo-maturidade.md`](diagramas/03-modelo-maturidade.md): maturidade em 4 níveis e sinais de transição
- [`diagramas/04-arquitetura-plataforma.md`](diagramas/04-arquitetura-plataforma.md): plataforma corporativa de IA
- [`diagramas/05-pipeline-llmops.md`](diagramas/05-pipeline-llmops.md): pipeline LLMOps/MLOps
- [`diagramas/06-regimes-dados.md`](diagramas/06-regimes-dados.md): regimes de dados (treino × inferência/RAG × logs)
- [`diagramas/07-fluxo-incidente.md`](diagramas/07-fluxo-incidente.md): fluxo de resposta a incidente IA
- [`diagramas/08-matriz-risco-controles.md`](diagramas/08-matriz-risco-controles.md): matriz risco × controles + gates go/no-go

### Charges

As tiras de abertura dos capítulos ficam em `charges/`.

Versão atual das charges: **regeneração de 18/10/2026, v05**, fornecida somente em PDF. A composição A4/A5 importa esses PDFs nativamente, preservando texto vetorial, imagens embutidas e proporções. Os SVGs, PNGs e PDFs anteriores permanecem identificados como versões anteriores, não como matrizes desta regeneração.

- Capítulo 1, “Por que governar o uso de IA”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-01-fusivel-do-sistema.pdf). Versão anterior: [`SVG`](charges/capitulo-01-fusivel-do-sistema.svg), [`PNG`](charges/capitulo-01-fusivel-do-sistema.png) e [`PDF`](charges/capitulo-01-fusivel-do-sistema.pdf). O [`JPG anterior`](charges/capitulo-01-fusivel-do-sistema.jpg) está preservado.
- Capítulo 2, “Do modelo à aplicação”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-02-seguranca-por-forca-de-vontade.pdf). Versão anterior: [`SVG`](charges/capitulo-02-seguranca-por-forca-de-vontade.svg), [`PNG`](charges/capitulo-02-seguranca-por-forca-de-vontade.png) e [`PDF`](charges/capitulo-02-seguranca-por-forca-de-vontade.pdf). O [`JPG anterior`](charges/capitulo-02-seguranca-por-forca-de-vontade.jpg) está preservado.
- Capítulo 3, “Como desenhar um Centro de Excelência”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-03-participacao-opcional.pdf). Versão anterior: [`SVG`](charges/capitulo-03-ouvidoria-sem-caneta.svg), [`PNG`](charges/capitulo-03-ouvidoria-sem-caneta.png) e [`PDF`](charges/capitulo-03-ouvidoria-sem-caneta.pdf). O [`JPG anterior`](charges/capitulo-03-ouvidoria-sem-caneta.jpg) está preservado.
- Capítulo 4, “Quem decide, executa, avalia e responde”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-04-bombeiro-com-acesso-de-visitante.pdf). Versão anterior: [`SVG`](charges/capitulo-04-bombeiro-com-acesso-de-visitante.svg), [`PNG`](charges/capitulo-04-bombeiro-com-acesso-de-visitante.png) e [`PDF`](charges/capitulo-04-bombeiro-com-acesso-de-visitante.pdf). O [`JPG anterior`](charges/capitulo-04-bombeiro-com-acesso-de-visitante.jpg) está preservado.
- Capítulo 5, “Políticas, riscos e decisões de aprovação”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-05-saiu-do-papel.pdf). Versão anterior: [`SVG`](charges/capitulo-05-saiu-do-papel.svg), [`PNG`](charges/capitulo-05-saiu-do-papel.png) e [`PDF`](charges/capitulo-05-saiu-do-papel.pdf).
- Capítulo 6, “Dados e conhecimento sob governança”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-06-tempo-de-casa.pdf). Versão anterior: [`SVG`](charges/capitulo-06-tempo-de-casa.svg), [`PNG`](charges/capitulo-06-tempo-de-casa.png) e [`PDF`](charges/capitulo-06-tempo-de-casa.pdf).
- Capítulo 7, “Da demanda à transferência para operação”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-07-ferias-do-sistema.pdf). Versão anterior: [`SVG`](charges/capitulo-07-ferias-do-sistema.svg), [`PNG`](charges/capitulo-07-ferias-do-sistema.png) e [`PDF`](charges/capitulo-07-ferias-do-sistema.pdf).
- Capítulo 8, “Plataforma: oferecer controles e demonstrar seu uso”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-08-tudo-verde.pdf). Versão anterior: [`SVG`](charges/capitulo-08-tudo-verde.svg), [`PNG`](charges/capitulo-08-tudo-verde.png) e [`PDF`](charges/capitulo-08-tudo-verde.pdf).
- Capítulo 9, “Recuperação, agentes e ferramentas: preservar o controle até o resultado”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-09-aprovacao-retroativa.pdf). Versão anterior: [`SVG`](charges/capitulo-09-aprovacao-retroativa.svg), [`PNG`](charges/capitulo-09-aprovacao-retroativa.png) e [`PDF`](charges/capitulo-09-aprovacao-retroativa.pdf).
- Capítulo 10, “Avaliar mudanças, controlar custos e medir sustentabilidade”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-10-economia-terceirizada.pdf). Versão anterior: [`SVG`](charges/capitulo-10-economia-terceirizada.svg), [`PNG`](charges/capitulo-10-economia-terceirizada.png) e [`PDF`](charges/capitulo-10-economia-terceirizada.pdf).
- Capítulo 11, “Operar o serviço, responder a incidentes e autorizar a retomada”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-11-reclamacao-recebida.pdf). Versão anterior: [`SVG`](charges/capitulo-11-reclamacao-recebida.svg), [`PNG`](charges/capitulo-11-reclamacao-recebida.png) e [`PDF`](charges/capitulo-11-reclamacao-recebida.pdf).
- Capítulo 12, “Como conduzir uma avaliação que possa ser conferida”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-12-independencia-condicionada.pdf). Versão anterior: [`SVG`](charges/capitulo-12-independencia-condicionada.svg), [`PNG`](charges/capitulo-12-independencia-condicionada.png) e [`PDF`](charges/capitulo-12-independencia-condicionada.pdf).
- Capítulo 13, “Como interpretar as perguntas e confrontar suas respostas”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-13-quem-tem-veto.pdf). Versão anterior: [`SVG`](charges/capitulo-13-quem-tem-veto.svg), [`PNG`](charges/capitulo-13-quem-tem-veto.png) e [`PDF`](charges/capitulo-13-quem-tem-veto.pdf).
- Capítulo 14, “Como calcular a maturidade sem perder as condições de uso”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-14-maturidade-ajustavel.pdf). Versão anterior: [`SVG`](charges/capitulo-14-maturidade-ajustavel.svg), [`PNG`](charges/capitulo-14-maturidade-ajustavel.png) e [`PDF`](charges/capitulo-14-maturidade-ajustavel.pdf).
- Capítulo 15, “Como transformar o diagnóstico em relatório e decisão”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-15-resumo-conveniente.pdf). Versão anterior: [`SVG`](charges/capitulo-15-resumo-conveniente.svg), [`PNG`](charges/capitulo-15-resumo-conveniente.png) e [`PDF`](charges/capitulo-15-resumo-conveniente.pdf).
- Capítulo 16, “Implantar a governança com condições de passagem”: [`PDF v05`](charges/regeneracao-2026-10-18-v05/capitulo-16-calendario-de-plantao.pdf). Versão anterior: [`SVG`](charges/capitulo-16-calendario-de-plantao.svg), [`PNG`](charges/capitulo-16-calendario-de-plantao.png) e [`PDF`](charges/capitulo-16-calendario-de-plantao.pdf).

### Diagramas dos tópicos (SVG)

Os diagramas dos tópicos ficam em `diagrams/`. Essa pasta é distinta de `diagramas/`, que mantém os diagramas Mermaid do playbook.

- [`diagrams/topico-1-1.svg`](diagrams/topico-1-1.svg): tópico 1.1, “Quando uma saída passa a influenciar o trabalho”.
- [`diagrams/topico-1-2.svg`](diagrams/topico-1-2.svg): tópico 1.2, “O que precisa estar sob controle”.
- [`diagrams/topico-1-3.svg`](diagrams/topico-1-3.svg): tópico 1.3, “Das intenções aos meios de agir”.
- [`diagrams/topico-1-4.svg`](diagrams/topico-1-4.svg): tópico 1.4, “A contribuição de um Centro de Excelência”.
- [`diagrams/topico-1-5.svg`](diagrams/topico-1-5.svg): tópico 1.5, “Capacidade institucional e autorização de uso”.
- [`diagrams/topico-2-1.svg`](diagrams/topico-2-1.svg): tópico 2.1, “Treinamento e inferência no uso de dados”.
- [`diagrams/topico-2-2.svg`](diagrams/topico-2-2.svg): tópico 2.2, “Como a aplicação constrói uma resposta”.
- [`diagrams/topico-2-3.svg`](diagrams/topico-2-3.svg): tópico 2.3, “Quando a resposta depende de documentos”.
- [`diagrams/topico-2-4.svg`](diagrams/topico-2-4.svg): tópico 2.4, “Da resposta à execução de uma ação”.
- [`diagrams/topico-2-5.svg`](diagrams/topico-2-5.svg): tópico 2.5, “O que avaliar antes de depender do resultado”.
- [`diagrams/topico-3-1.svg`](diagrams/topico-3-1.svg): tópico 3.1, “Começar pelas decisões e capacidades necessárias”.
- [`diagrams/topico-3-2.svg`](diagrams/topico-3-2.svg): tópico 3.2, “Quando concentrar a execução”.
- [`diagrams/topico-3-3.svg`](diagrams/topico-3-3.svg): tópico 3.3, “Quando a orientação pode substituir a execução direta”.
- [`diagrams/topico-3-4.svg`](diagrams/topico-3-4.svg): tópico 3.4, “Como combinar capacidades comuns e conhecimento de domínio”.
- [`diagrams/topico-3-5.svg`](diagrams/topico-3-5.svg): tópico 3.5, “Integrar capacidades organizacionais existentes”.
- [`diagrams/topico-3-6.svg`](diagrams/topico-3-6.svg): tópico 3.6, “Transformar o desenho em mandato”.
- [`diagrams/topico-3-7.svg`](diagrams/topico-3-7.svg): tópico 3.7, “Verificar se a distribuição funciona”.
- [`diagrams/topico-4-1.svg`](diagrams/topico-4-1.svg): tópico 4.1, “Identificar a decisão antes de distribuir os papéis”.
- [`diagrams/topico-4-2.svg`](diagrams/topico-4-2.svg): tópico 4.2, “Distinguir o resultado de negócio da autorização técnica”.
- [`diagrams/topico-4-3.svg`](diagrams/topico-4-3.svg): tópico 4.3, “Tornar utilizáveis as fronteiras entre produto, dados e plataforma”.
- [`diagrams/topico-4-4.svg`](diagrams/topico-4-4.svg): tópico 4.4, “Examinar o trabalho sem aprovar a própria conclusão”.
- [`diagrams/topico-4-5.svg`](diagrams/topico-4-5.svg): tópico 4.5, “Representar atos de decisão em uma matriz RACI”.
- [`diagrams/topico-4-6.svg`](diagrams/topico-4-6.svg): tópico 4.6, “Manter independência, recurso e substituição”.
- [`diagrams/topico-4-7.svg`](diagrams/topico-4-7.svg): tópico 4.7, “Fazer a autoridade funcionar durante uma falha”.
- [`diagrams/topico-5-1.svg`](diagrams/topico-5-1.svg): tópico 5.1, “Quando a autorização anterior deixa de responder à pergunta”.
- [`diagrams/topico-5-2.svg`](diagrams/topico-5-2.svg): tópico 5.2, “Transformar compromissos em condições verificáveis”.
- [`diagrams/topico-5-3.svg`](diagrams/topico-5-3.svg): tópico 5.3, “Determinar quais regras alcançam a mudança proposta”.
- [`diagrams/topico-5-4.svg`](diagrams/topico-5-4.svg): tópico 5.4, “Decidir que avaliação de impacto precisa ser realizada”.
- [`diagrams/topico-5-5.svg`](diagrams/topico-5-5.svg): tópico 5.5, “Descrever o risco antes de lhe atribuir um rótulo”.
- [`diagrams/topico-5-6.svg`](diagrams/topico-5-6.svg): tópico 5.6, “Decidir com a evidência que existe”.
- [`diagrams/topico-6-1.svg`](diagrams/topico-6-1.svg): tópico 6.1, “Por que apagar a origem pode não corrigir a resposta”.
- [`diagrams/topico-6-2.svg`](diagrams/topico-6-2.svg): tópico 6.2, “Autorizar a origem e o uso pretendido”.
- [`diagrams/topico-6-3.svg`](diagrams/topico-6-3.svg): tópico 6.3, “Separar o que responde, o que registra e o que aprende”.
- [`diagrams/topico-6-4.svg`](diagrams/topico-6-4.svg): tópico 6.4, “Preservar validade e contexto nas transformações”.
- [`diagrams/topico-6-5.svg`](diagrams/topico-6-5.svg): tópico 6.5, “Aplicar a permissão antes de expor o conteúdo”.
- [`diagrams/topico-6-6.svg`](diagrams/topico-6-6.svg): tópico 6.6, “Saber o que o fornecedor conserva e onde trata”.
- [`diagrams/topico-6-7.svg`](diagrams/topico-6-7.svg): tópico 6.7, “Retirar dados sem permitir que a restauração os devolva”.
- [`diagrams/topico-7-1.svg`](diagrams/topico-7-1.svg): tópico 7.1, “Reconhecer quando começa o uso real”.
- [`diagrams/topico-7-2.svg`](diagrams/topico-7-2.svg): tópico 7.2, “Receber o problema antes de escolher a solução”.
- [`diagrams/topico-7-3.svg`](diagrams/topico-7-3.svg): tópico 7.3, “Encerrar o experimento com uma conclusão utilizável”.
- [`diagrams/topico-7-4.svg`](diagrams/topico-7-4.svg): tópico 7.4, “Delimitar o piloto e preparar a primeira exposição”.
- [`diagrams/topico-7-5.svg`](diagrams/topico-7-5.svg): tópico 7.5, “Reunir evidência e decidir a liberação”.
- [`diagrams/topico-7-6.svg`](diagrams/topico-7-6.svg): tópico 7.6, “Demonstrar que a equipe receptora consegue operar”.
- [`diagrams/topico-7-7.svg`](diagrams/topico-7-7.svg): tópico 7.7, “Interromper, recuperar e autorizar a retomada”.
- [`diagrams/topico-7-8.svg`](diagrams/topico-7-8.svg): tópico 7.8, “Rever o uso e concluir a desativação”.
- [`diagrams/topico-8-1.svg`](diagrams/topico-8-1.svg): tópico 8.1, “Contratar infraestrutura não transfere a responsabilidade pelo uso”.
- [`diagrams/topico-8-2.svg`](diagrams/topico-8-2.svg): tópico 8.2, “Organizar a arquitetura pelas responsabilidades que precisam cooperar”.
- [`diagrams/topico-8-3.svg`](diagrams/topico-8-3.svg): tópico 8.3, “Manter a identidade do serviço e os direitos do usuário”.
- [`diagrams/topico-8-4.svg`](diagrams/topico-8-4.svg): tópico 8.4, “Separar ambientes e controlar o percurso dos dados”.
- [`diagrams/topico-8-5.svg`](diagrams/topico-8-5.svg): tópico 8.5, “Distribuir o trabalho entre plataforma, produto e governança”.
- [`diagrams/topico-8-6.svg`](diagrams/topico-8-6.svg): tópico 8.6, “Automatizar mudanças sem automatizar uma autorização indevida”.
- [`diagrams/topico-8-7.svg`](diagrams/topico-8-7.svg): tópico 8.7, “Registrar condições de uso e dependências de substituição”.
- [`diagrams/topico-8-8.svg`](diagrams/topico-8-8.svg): tópico 8.8, “Observar a aplicação que usa a capacidade comum”.
- [`diagrams/topico-8-9.svg`](diagrams/topico-8-9.svg): tópico 8.9, “O que permite aceitar o consumo da plataforma”.
- [`diagrams/topico-9-1.svg`](diagrams/topico-9-1.svg): tópico 9.1, “Escolher o grau de geração e de autonomia pela tarefa”.
- [`diagrams/topico-9-2.svg`](diagrams/topico-9-2.svg): tópico 9.2, “Definir quais fontes podem sustentar a resposta”.
- [`diagrams/topico-9-3.svg`](diagrams/topico-9-3.svg): tópico 9.3, “Preparar trechos sem separar uma regra de suas condições”.
- [`diagrams/topico-9-4.svg`](diagrams/topico-9-4.svg): tópico 9.4, “Recuperar informação relevante dentro do escopo autorizado”.
- [`diagrams/topico-9-5.svg`](diagrams/topico-9-5.svg): tópico 9.5, “Compor uma resposta sustentada pelas fontes selecionadas”.
- [`diagrams/topico-9-6.svg`](diagrams/topico-9-6.svg): tópico 9.6, “Propagar atualização, revogação e eliminação aos derivados”.
- [`diagrams/topico-9-7.svg`](diagrams/topico-9-7.svg): tópico 9.7, “Limitar as escolhas do agente e a autoridade de sua memória”.
- [`diagrams/topico-9-8.svg`](diagrams/topico-9-8.svg): tópico 9.8, “Autorizar a ferramenta, o objeto e a ação proposta”.
- [`diagrams/topico-9-9.svg`](diagrams/topico-9-9.svg): tópico 9.9, “Conter instruções indevidas e efeitos de execução”.
- [`diagrams/topico-9-10.svg`](diagrams/topico-9-10.svg): tópico 9.10, “Verificar o percurso completo e localizar a falha”.
- [`diagrams/topico-9-11.svg`](diagrams/topico-9-11.svg): tópico 9.11, “Relacionar a resposta à fonte e a ação ao efeito confirmado”.
- [`diagrams/topico-10-1.svg`](diagrams/topico-10-1.svg): tópico 10.1, “Avaliar a aplicação ao longo do ciclo de vida”.
- [`diagrams/topico-10-2.svg`](diagrams/topico-10-2.svg): tópico 10.2, “Identificar o que foi efetivamente avaliado”.
- [`diagrams/topico-10-3.svg`](diagrams/topico-10-3.svg): tópico 10.3, “Construir referências que representem a tarefa”.
- [`diagrams/topico-10-4.svg`](diagrams/topico-10-4.svg): tópico 10.4, “Medir recuperação, resposta e comportamento permitido”.
- [`diagrams/topico-10-5.svg`](diagrams/topico-10-5.svg): tópico 10.5, “Proteger o procedimento e decidir a liberação”.
- [`diagrams/topico-10-6.svg`](diagrams/topico-10-6.svg): tópico 10.6, “Reavaliar mudanças e acompanhar a implantação”.
- [`diagrams/topico-10-7.svg`](diagrams/topico-10-7.svg): tópico 10.7, “Atribuir custos ao produto e à unidade de resultado”.
- [`diagrams/topico-10-8.svg`](diagrams/topico-10-8.svg): tópico 10.8, “Controlar consumo sem prometer um teto inexistente”.
- [`diagrams/topico-10-9.svg`](diagrams/topico-10-9.svg): tópico 10.9, “Comparar otimizações sem perder qualidade”.
- [`diagrams/topico-10-10.svg`](diagrams/topico-10-10.svg): tópico 10.10, “Delimitar a medição ambiental”.
- [`diagrams/topico-10-11.svg`](diagrams/topico-10-11.svg): tópico 10.11, “Decidir com intensidade e volume total”.
- [`diagrams/topico-10-12.svg`](diagrams/topico-10-12.svg): tópico 10.12, “Levar a evidência da mudança para a operação”.
- [`diagrams/topico-11-1.svg`](diagrams/topico-11-1.svg): tópico 11.1, “Aceitar um serviço com responsabilidades e meios de agir”.
- [`diagrams/topico-11-2.svg`](diagrams/topico-11-2.svg): tópico 11.2, “Medir a função entregue, não apenas o canal disponível”.
- [`diagrams/topico-11-3.svg`](diagrams/topico-11-3.svg): tópico 11.3, “Preparar recuperação compatível com permissões atuais”.
- [`diagrams/topico-11-4.svg`](diagrams/topico-11-4.svg): tópico 11.4, “Verificar a adoção dos mecanismos em cada aplicação”.
- [`diagrams/topico-11-5.svg`](diagrams/topico-11-5.svg): tópico 11.5, “Preparar, detectar e classificar incidentes”.
- [`diagrams/topico-11-6.svg`](diagrams/topico-11-6.svg): tópico 11.6, “Conter os efeitos e investigar a causa”.
- [`diagrams/topico-11-7.svg`](diagrams/topico-11-7.svg): tópico 11.7, “Comunicar fatos conhecidos e avaliar obrigações desde o início”.
- [`diagrams/topico-11-8.svg`](diagrams/topico-11-8.svg): tópico 11.8, “Autorizar a retomada da combinação verificada”.
- [`diagrams/topico-11-9.svg`](diagrams/topico-11-9.svg): tópico 11.9, “Encerrar o incidente e acompanhar as ações corretivas”.
- [`diagrams/topico-11-10.svg`](diagrams/topico-11-10.svg): tópico 11.10, “Usar a operação como evidência para o assessment”.
- [`diagrams/topico-12-1.svg`](diagrams/topico-12-1.svg): tópico 12.1, “Escolher o modo pela decisão que será tomada”.
- [`diagrams/topico-12-2.svg`](diagrams/topico-12-2.svg): tópico 12.2, “Classificar o uso real antes de pedir evidências”.
- [`diagrams/topico-12-3.svg`](diagrams/topico-12-3.svg): tópico 12.3, “Selecionar a amostra sem escolher apenas os melhores exemplos”.
- [`diagrams/topico-12-4.svg`](diagrams/topico-12-4.svg): tópico 12.4, “Distribuir papéis e preservar a independência”.
- [`diagrams/topico-12-5.svg`](diagrams/topico-12-5.svg): tópico 12.5, “Coletar evidência que outra pessoa consiga conferir”.
- [`diagrams/topico-12-6.svg`](diagrams/topico-12-6.svg): tópico 12.6, “Separar nota, confiança e inconclusão”.
- [`diagrams/topico-12-7.svg`](diagrams/topico-12-7.svg): tópico 12.7, “Conduzir a entrevista e reconciliar avaliações”.
- [`diagrams/topico-12-8.svg`](diagrams/topico-12-8.svg): tópico 12.8, “Comparar avaliações sem confundir mudança de método e melhoria”.
- [`diagrams/topico-12-9.svg`](diagrams/topico-12-9.svg): tópico 12.9, “Fechar a coleta com condições explícitas para o cálculo”.
- [`diagrams/topico-13-1.svg`](diagrams/topico-13-1.svg): tópico 13.1, “Ler o verbo, a abrangência e a evidência de uso”.
- [`diagrams/topico-13-2.svg`](diagrams/topico-13-2.svg): tópico 13.2, “Distinguir formalização, cobertura e melhoria”.
- [`diagrams/topico-13-3.svg`](diagrams/topico-13-3.svg): tópico 13.3, “Avaliar a ligação entre plataforma e produto”.
- [`diagrams/topico-13-4.svg`](diagrams/topico-13-4.svg): tópico 13.4, “Seguir os dados através dos controles e das versões”.
- [`diagrams/topico-13-5.svg`](diagrams/topico-13-5.svg): tópico 13.5, “Verificar o que torna uma avaliação confiável”.
- [`diagrams/topico-13-6.svg`](diagrams/topico-13-6.svg): tópico 13.6, “Conferir responsabilidade, recuperação e consumo”.
- [`diagrams/topico-13-7.svg`](diagrams/topico-13-7.svg): tópico 13.7, “Preparar um conjunto de respostas defensável”.
- [`diagrams/topico-14-1.svg`](diagrams/topico-14-1.svg): tópico 14.1, “Distinguir nota de pergunta e nível de maturidade”.
- [`diagrams/topico-14-2.svg`](diagrams/topico-14-2.svg): tópico 14.2, “Ponderar dimensões e preservar uma referência comum”.
- [`diagrams/topico-14-3.svg`](diagrams/topico-14-3.svg): tópico 14.3, “Aplicar os tetos ao nível, não à média”.
- [`diagrams/topico-14-4.svg`](diagrams/topico-14-4.svg): tópico 14.4, “Decidir por caso depois de reconhecer as regras”.
- [`diagrams/topico-14-5.svg`](diagrams/topico-14-5.svg): tópico 14.5, “Examinar sensibilidade sem alterar várias premissas ao mesmo tempo”.
- [`diagrams/topico-14-6.svg`](diagrams/topico-14-6.svg): tópico 14.6, “Propagar confiança antes de agregar”.
- [`diagrams/topico-14-7.svg`](diagrams/topico-14-7.svg): tópico 14.7, “Conferir a entrada e distinguir execução de validação”.
- [`diagrams/topico-14-8.svg`](diagrams/topico-14-8.svg): tópico 14.8, “Entregar a memória de cálculo com a decisão que ainda falta”.
- [`diagrams/topico-15-1.svg`](diagrams/topico-15-1.svg): tópico 15.1, “Organizar o relatório a partir da decisão pretendida”.
- [`diagrams/topico-15-2.svg`](diagrams/topico-15-2.svg): tópico 15.2, “Construir duas trilhas ligadas pelo identificador da pergunta”.
- [`diagrams/topico-15-3.svg`](diagrams/topico-15-3.svg): tópico 15.3, “Registrar exigências sem declarar conformidade por associação”.
- [`diagrams/topico-15-4.svg`](diagrams/topico-15-4.svg): tópico 15.4, “Escrever achados que conduzam a uma verificação”.
- [`diagrams/topico-15-5.svg`](diagrams/topico-15-5.svg): tópico 15.5, “Priorizar controles, dependências e continuidade”.
- [`diagrams/topico-15-6.svg`](diagrams/topico-15-6.svg): tópico 15.6, “Construir o argumento financeiro com unidade e período”.
- [`diagrams/topico-15-7.svg`](diagrams/topico-15-7.svg): tópico 15.7, “Preparar um pedido executivo com alternativas reais”.
- [`diagrams/topico-15-8.svg`](diagrams/topico-15-8.svg): tópico 15.8, “Preservar anexos e preparar a próxima intervenção”.
- [`diagrams/topico-16-1.svg`](diagrams/topico-16-1.svg): tópico 16.1, “Organizar o avanço por dependências verificáveis”.
- [`diagrams/topico-16-2.svg`](diagrams/topico-16-2.svg): tópico 16.2, “Confirmar autoridade e capacidade antes de distribuir entregas”.
- [`diagrams/topico-16-3.svg`](diagrams/topico-16-3.svg): tópico 16.3, “Usar o diagnóstico para ordenar o trabalho”.
- [`diagrams/topico-16-4.svg`](diagrams/topico-16-4.svg): tópico 16.4, “Incorporar os controles à entrega e à operação”.
- [`diagrams/topico-16-5.svg`](diagrams/topico-16-5.svg): tópico 16.5, “Planejar um piloto que permita decidir”.
- [`diagrams/topico-16-6.svg`](diagrams/topico-16-6.svg): tópico 16.6, “Aceitar a transferência mediante execução pela equipe receptora”.
- [`diagrams/topico-16-7.svg`](diagrams/topico-16-7.svg): tópico 16.7, “Ajustar o modelo à capacidade disponível”.
- [`diagrams/topico-16-8.svg`](diagrams/topico-16-8.svg): tópico 16.8, “Manter decisões e evidências na rotina”.

### Referências e bibliografia

- [`referencias/bibliografia.bib`](referencias/bibliografia.bib): 32 entradas em BibTeX (25 referências numeradas do artigo principal + 7 instrumentos normativos citados no crosswalk e diagramas: NIST SP 800-61 Rev. 3, GPAI Code of Practice, OWASP LLM Top 10 v2.0, LGPD, GDPR, ANPD Res. 15/2024, ANPD Res. 19/2024). Para LaTeX/Pandoc/Overleaf.
- [`referencias/bibliografia.json`](referencias/bibliografia.json): mesmas 32 entradas em CSL-JSON (Zotero/Mendeley).
- [`referencias/crosswalk-normativo.md`](referencias/crosswalk-normativo.md): crosswalk NIST × ISO × EU AI Act × LGPD/GDPR + GPAI + anexo setorial BR
- [`referencias/matriz-fonte-secao.md`](referencias/matriz-fonte-secao.md): fonte × seção × recomendação + risco editorial
- [`referencias/auditoria-referencias.md`](referencias/auditoria-referencias.md): memória operacional (removidas, correções, política de URLs)
- [`referencias/leituras-complementares.md`](referencias/leituras-complementares.md): fontes consultadas e não citadas

## Estrutura

```text
ai-coe-playbook/
  README.md
  LICENSE
  CITATION.cff
  CONTRIBUTORS.md
  artigos/
    coe-ia-playbook.md
    coe-ia-playbook.html
  artefatos/
    README.md
    charter-coe-ia.md
    raci-coe-ia.md
    template-avaliacao-risco-ia.md
  assessment/
    README.md
    modelo-maturidade-coe-ia.md
    questionario-assessment.md
    criterios-pontuacao.md
    relatorio-template.md
    board-pack-template.md
  diagramas/
    README.md
    01-hub-spoke-federado.md
    02-fluxo-intake-handoff.md
    03-modelo-maturidade.md
    04-arquitetura-plataforma.md
    05-pipeline-llmops.md
    06-regimes-dados.md
    07-fluxo-incidente.md
    08-matriz-risco-controles.md
  charges/
    capitulo-01-fusivel-do-sistema.jpg
    capitulo-01-fusivel-do-sistema.svg
    capitulo-01-fusivel-do-sistema.png
    capitulo-01-fusivel-do-sistema.pdf
    capitulo-02-seguranca-por-forca-de-vontade.jpg
    capitulo-02-seguranca-por-forca-de-vontade.svg
    capitulo-02-seguranca-por-forca-de-vontade.png
    capitulo-02-seguranca-por-forca-de-vontade.pdf
    capitulo-03-ouvidoria-sem-caneta.jpg
    capitulo-03-ouvidoria-sem-caneta.svg
    capitulo-03-ouvidoria-sem-caneta.png
    capitulo-03-ouvidoria-sem-caneta.pdf
    capitulo-04-bombeiro-com-acesso-de-visitante.jpg
    capitulo-04-bombeiro-com-acesso-de-visitante.svg
    capitulo-04-bombeiro-com-acesso-de-visitante.png
    capitulo-04-bombeiro-com-acesso-de-visitante.pdf
    capitulo-05-saiu-do-papel.svg
    capitulo-05-saiu-do-papel.png
    capitulo-05-saiu-do-papel.pdf
    capitulo-06-tempo-de-casa.svg
    capitulo-06-tempo-de-casa.png
    capitulo-06-tempo-de-casa.pdf
    capitulo-07-ferias-do-sistema.svg
    capitulo-07-ferias-do-sistema.png
    capitulo-07-ferias-do-sistema.pdf
    capitulo-08-tudo-verde.svg
    capitulo-08-tudo-verde.png
    capitulo-08-tudo-verde.pdf
    capitulo-09-aprovacao-retroativa.svg
    capitulo-09-aprovacao-retroativa.png
    capitulo-09-aprovacao-retroativa.pdf
    capitulo-10-economia-terceirizada.svg
    capitulo-10-economia-terceirizada.png
    capitulo-10-economia-terceirizada.pdf
    capitulo-11-reclamacao-recebida.svg
    capitulo-11-reclamacao-recebida.png
    capitulo-11-reclamacao-recebida.pdf
    capitulo-12-independencia-condicionada.svg
    capitulo-12-independencia-condicionada.png
    capitulo-12-independencia-condicionada.pdf
    capitulo-13-quem-tem-veto.svg
    capitulo-13-quem-tem-veto.png
    capitulo-13-quem-tem-veto.pdf
    capitulo-14-maturidade-ajustavel.svg
    capitulo-14-maturidade-ajustavel.png
    capitulo-14-maturidade-ajustavel.pdf
    capitulo-15-resumo-conveniente.svg
    capitulo-15-resumo-conveniente.png
    capitulo-15-resumo-conveniente.pdf
    capitulo-16-calendario-de-plantao.svg
    capitulo-16-calendario-de-plantao.png
    capitulo-16-calendario-de-plantao.pdf
    regeneracao-2026-10-18-v05/
      capitulo-01-fusivel-do-sistema.pdf
      capitulo-02-seguranca-por-forca-de-vontade.pdf
      capitulo-03-participacao-opcional.pdf
      capitulo-04-bombeiro-com-acesso-de-visitante.pdf
      capitulo-05-saiu-do-papel.pdf
      capitulo-06-tempo-de-casa.pdf
      capitulo-07-ferias-do-sistema.pdf
      capitulo-08-tudo-verde.pdf
      capitulo-09-aprovacao-retroativa.pdf
      capitulo-10-economia-terceirizada.pdf
      capitulo-11-reclamacao-recebida.pdf
      capitulo-12-independencia-condicionada.pdf
      capitulo-13-quem-tem-veto.pdf
      capitulo-14-maturidade-ajustavel.pdf
      capitulo-15-resumo-conveniente.pdf
      capitulo-16-calendario-de-plantao.pdf
  diagrams/
    topico-1-1.svg
    topico-1-2.svg
    topico-1-3.svg
    topico-1-4.svg
    topico-1-5.svg
    topico-2-1.svg
    topico-2-2.svg
    topico-2-3.svg
    topico-2-4.svg
    topico-2-5.svg
    topico-3-1.svg
    topico-3-2.svg
    topico-3-3.svg
    topico-3-4.svg
    topico-3-5.svg
    topico-3-6.svg
    topico-3-7.svg
    topico-4-1.svg
    topico-4-2.svg
    topico-4-3.svg
    topico-4-4.svg
    topico-4-5.svg
    topico-4-6.svg
    topico-4-7.svg
    topico-5-1.svg
    topico-5-2.svg
    topico-5-3.svg
    topico-5-4.svg
    topico-5-5.svg
    topico-5-6.svg
    topico-6-1.svg
    topico-6-2.svg
    topico-6-3.svg
    topico-6-4.svg
    topico-6-5.svg
    topico-6-6.svg
    topico-6-7.svg
    topico-7-1.svg
    topico-7-2.svg
    topico-7-3.svg
    topico-7-4.svg
    topico-7-5.svg
    topico-7-6.svg
    topico-7-7.svg
    topico-7-8.svg
    topico-8-1.svg
    topico-8-2.svg
    topico-8-3.svg
    topico-8-4.svg
    topico-8-5.svg
    topico-8-6.svg
    topico-8-7.svg
    topico-8-8.svg
    topico-8-9.svg
    topico-9-1.svg
    topico-9-2.svg
    topico-9-3.svg
    topico-9-4.svg
    topico-9-5.svg
    topico-9-6.svg
    topico-9-7.svg
    topico-9-8.svg
    topico-9-9.svg
    topico-9-10.svg
    topico-9-11.svg
    topico-10-1.svg
    topico-10-2.svg
    topico-10-3.svg
    topico-10-4.svg
    topico-10-5.svg
    topico-10-6.svg
    topico-10-7.svg
    topico-10-8.svg
    topico-10-9.svg
    topico-10-10.svg
    topico-10-11.svg
    topico-10-12.svg
    topico-11-1.svg
    topico-11-2.svg
    topico-11-3.svg
    topico-11-4.svg
    topico-11-5.svg
    topico-11-6.svg
    topico-11-7.svg
    topico-11-8.svg
    topico-11-9.svg
    topico-11-10.svg
    topico-12-1.svg
    topico-12-2.svg
    topico-12-3.svg
    topico-12-4.svg
    topico-12-5.svg
    topico-12-6.svg
    topico-12-7.svg
    topico-12-8.svg
    topico-12-9.svg
    topico-13-1.svg
    topico-13-2.svg
    topico-13-3.svg
    topico-13-4.svg
    topico-13-5.svg
    topico-13-6.svg
    topico-13-7.svg
    topico-14-1.svg
    topico-14-2.svg
    topico-14-3.svg
    topico-14-4.svg
    topico-14-5.svg
    topico-14-6.svg
    topico-14-7.svg
    topico-14-8.svg
    topico-15-1.svg
    topico-15-2.svg
    topico-15-3.svg
    topico-15-4.svg
    topico-15-5.svg
    topico-15-6.svg
    topico-15-7.svg
    topico-15-8.svg
    topico-16-1.svg
    topico-16-2.svg
    topico-16-3.svg
    topico-16-4.svg
    topico-16-5.svg
    topico-16-6.svg
    topico-16-7.svg
    topico-16-8.svg
  referencias/
    README.md
    bibliografia.bib
    bibliografia.json
    crosswalk-normativo.md
    matriz-fonte-secao.md
    leituras-complementares.md
    auditoria-referencias.md
```

## Escopo

O material é uma **revisão narrativa orientada à prática**, voltada a líderes de tecnologia, arquitetura, dados, segurança, risco, compliance e produto que precisam criar ou evoluir um CoE de IA corporativo.

O repositório não substitui avaliação jurídica, regulatória ou arquitetural específica. Templates e exemplos devem ser adaptados ao contexto da organização, setor, jurisdição, apetite de risco e maturidade operacional.

## Como navegar

| Quero… | Comece por |
|---|---|
| Um caminho rápido por perfil (15 min) | [`COMECE-AQUI.md`](COMECE-AQUI.md) |
| Entender o que é um CoE de IA e como estruturá-lo | [`artigos/coe-ia-playbook.md`](artigos/coe-ia-playbook.md) |
| Ver um assessment aplicado de ponta a ponta | [`assessment/exemplo-preenchido.md`](assessment/exemplo-preenchido.md) |
| Adaptar artefatos para minha organização | [`artefatos/`](artefatos/): charter, RACI, avaliação de risco |
| Avaliar a maturidade do meu CoE | [`assessment/README.md`](assessment/README.md) |
| Ver os fluxos e modelos em imagem | [`diagramas/`](diagramas/): 8 diagramas Mermaid |
| Citar o playbook em outro material | [`referencias/bibliografia.bib`](referencias/bibliografia.bib) ou [`CITATION.cff`](CITATION.cff) |
| Entender qual norma cobre qual controle | [`referencias/crosswalk-normativo.md`](referencias/crosswalk-normativo.md) |

## Contribuindo

Este projeto distingue **autoria** de **contribuição** e credita ambas formalmente (release notes, `CITATION.cff`, `CONTRIBUTORS.md` e DOI Zenodo próprio de cada versão).

O canal de entrada é [**Discussions**](https://github.com/EdneiMonteiro/ai-coe-playbook/discussions): correções de fato, sugestões editoriais, propostas de seção e revisões críticas. Issues e pull requests permanecem restritos a colaboradores; veja [`CONTRIBUTING.md`](CONTRIBUTING.md).

Política completa, critérios para coautoria substantiva e mecanismos de atribuição em [`CONTRIBUTORS.md`](CONTRIBUTORS.md).

A partir da **v1.1**, contribuições revisadas e incorporadas são creditadas nominalmente.

## Licença

Conteúdo textual, artigos, diagramas e templates estão licenciados sob **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Consulte [`LICENSE`](LICENSE).

## Como citar

Esta release está arquivada no **Zenodo** com DOI permanente:

- **Concept DOI (sempre aponta para a versão mais recente):** [10.5281/zenodo.20357199](https://doi.org/10.5281/zenodo.20357199)
- **Version DOI (v1.1.1, versão atual recomendada):** [10.5281/zenodo.23251173](https://doi.org/10.5281/zenodo.23251173)

Metadados de citação em [`CITATION.cff`](CITATION.cff) (use o botão **"Cite this repository"** no canto superior direito desta página). Exemplo de citação:

> Monteiro, E. (2026). *AI CoE Playbook: Guia Prático para Estruturar, Operar e Escalar um Centro de Excelência em IA* (v1.1.1). Zenodo. https://doi.org/10.5281/zenodo.23251173
