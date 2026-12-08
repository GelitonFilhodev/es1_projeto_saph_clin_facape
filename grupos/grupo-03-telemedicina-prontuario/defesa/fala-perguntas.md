# Fala — Grupo · Perguntas da banca (4 min)

> **Banca G03 · M4 — Bloco 4 de 4.**
> Tempo-alvo: **4 min** (11:00–15:00 do total de 15). É parte da nota: não pode ser engolido pelo bloco anterior.
> Apoio: [`roteiro-banca.md`](roteiro-banca.md) · [`perguntas-respostas.md`](perguntas-respostas.md) · [`checklist-banca.md`](checklist-banca.md).

## Protocolo de resposta (combinar antes da banca)

1. **Quem perguntou responde primeiro.** Os outros complementam **com a evidência**, sem repetir a resposta.
2. Se a resposta não estiver fechada, dizer: **“é uma questão em aberto, registrada em Q2/Q5; o plano é…”**. Nunca inventar contrato.
3. Se a pergunta for de outro bloco, o dono assume em uma frase: “isso é do escopo; o Luccas complementa”.
4. **Cronômetro:** um integrante controla o tempo e avisa aos **13 min** para acelerar; aos **14 min**, fechar.
5. Resposta ideal: **1 frase de resposta + 1 frase de evidência**. Não abrir um novo bloco.

## Quem responde o quê

| Tema da pergunta | Dono | Complementa |
| --- | --- | --- |
| Produto, escopo, fora de escopo, premissas, questões abertas | **Luccas** | Geliton (limitações) |
| Contratos C2/C3, prioridade herdada, `eta_hospital` | **Luccas** | Tulio (sequência) |
| Casos de uso, classes, estados, sequências, ADRs | **Tulio** | Geliton (testes) |
| Matriz, testes, wireframes, usabilidade, limitações | **Geliton** | Tulio (modelo) |
| Relação com outros grupos e indicadores de G6 | **Geliton** | Luccas (contratos) |

## Perguntas de choque (respostas curtas)

| Pergunta | Resposta curta |
| --- | --- |
| “Isso é só UML?” | É UML com decisões de contrato, rastreabilidade e testes; cada artefato tem consequência declarada. |
| “Onde está o código?” | Não há: o produto do curso é modelagem, especificação, teste e protótipo. |
| “Vocês copiaram de outro grupo?” | Não; a matriz e os ADRs mostram a origem de cada entidade e contrato, e o histórico tem commits dos três. |
| “Esse diagrama é de outro grupo?” | Não; referências a G1/G2/G4/G5/G6 são só IDs, não redefinições. |
| “Por que não modelaram o prontuário hospitalar?” | Fora de escopo: o módulo termina na pré-admissão e na passagem de plantão. |
| “O sistema está pronto?” | Não se trata de implementação; a entrega é o modelo completo, rastreado e com limitações declaradas. |

## Perguntas difíceis (se a banca apertar)

| Tema | Resposta honesta |
| --- | --- |
| **C5: enum `tipo` divergente** | O contrato em `docs/arquitetura-modular.md` usa categorias (`REGULACAO`, `DESPACHO`…), enquanto o G3 usa nomes de evento. É um ponto de alinhamento com o dono do G6; o catálogo de eventos do próprio doc já lista os eventos do G3. |
| **Desvio sem viatura (ADR-05)** | O caminho já está modelado: DA-G03-03 (atividade), ramo FA-02 na DS-G03-01 e CT-G03-16. A pendência que resta é o aceite do contrato `sem_viatura_disponivel` pelo G2; sem ele, vale o plano B da fila de regulação. |
| **ME-01 e o encerramento da ficha** | Corrigida: a ficha encerra a partir de `ABERTO`, `EM_PREENCHIMENTO`, `AGUARDANDO_LEITO`, `LEITO_CONFIRMADO` ou `RECUSADO`, sempre com a guarda "nenhum registro `PENDENTE`". |
| **RNF-05 x `PreAdmissao`** | Delimitado: o RNF cobre teleorientações e documentos emitidos por telemedicina; o C3 é handoff e não carrega nome/CRM. O escopo está escrito no `requisitos.md` e na matriz. |
| **UC-06 resumido** | O UC-06 está no catálogo e no FA-02 do UC-02; os outros 7 têm especificação completa. É o elo mais enxuto da cobertura. |

> Declarar essas melhorias antes que a banca pergunte passa maturidade. As três primeiras já foram corrigidas nesta revisão; as demais seguem mapeadas, não escondidas.

## Frases de segurança (usar quando travar)

- **Sobre não ter código:** “O produto do curso é modelagem, especificação, casos de teste e protótipo. Por isso a execução dos testes é uma verificação sobre a modelagem, com evidência registrada.”
- **Sobre prioridade:** “A prioridade é do G1. O G3 recebe no C2 e usa somente leitura; a proposta de incluir o campo está no ADR-G03-01, com plano B de consulta a G1.”
- **Sobre contrato alterado:** “Mudança de contrato entra por ADR e é avisada ao grupo dono. Os três ADRs propostos estão nesse estado justamente porque dependem de aceite.”
- **Sobre indicador de G6:** “Quatro requisitos alimentam indicadores operacionais: tempo de resposta, tempo porta-leito, taxa de reserva negada e auditoria de acesso a prontuário.”
- **Se não souber:** “Não tenho esse número fechado; é uma questão em aberto registrada em Q2/Q5, e o plano é…”

## Encerramento (30 s, último integrante a falar)

> “Resumindo: o G03 modela o ciclo da informação pré-hospitalar do C2 ao C3, com registros versionados, ficha offline, recusa com três evidências e acesso auditado. Os 15 requisitos funcionais e os 8 não funcionais estão rastreados até casos de teste, os 4 wireframes fixam a estrutura das telas e as limitações estão declaradas. Obrigado.”

## Não fazer

- Não ler slide: o slide é apoio, a fala é a evidência.
- Não dizer que o sistema “está pronto” ou “foi implementado”.
- Não defender medição numérica que não foi feita; declarar como alvo de implementação.
- Não culpar outro grupo por lacuna de contrato; mostrar a proposta de ADR e o plano B.
- Não passar de 15 minutos; o bloco de perguntas é parte da nota.
