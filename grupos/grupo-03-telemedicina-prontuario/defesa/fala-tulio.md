# Fala — Tulio · Casos de uso, classes e comportamento (4 min)

> **Banca G03 · M4 — Bloco 2 de 4.**
> Tempo-alvo: **4 min** (3:00–7:00 do total de 15).
> Apoio: [`roteiro-banca.md`](roteiro-banca.md) · [`perguntas-respostas.md`](perguntas-respostas.md) · [`dicionario-de-dados.md`](../dicionario-de-dados.md).
> Ritmo de referência: 140–150 palavras/min. Texto falado em primeira pessoa; `[ ]` é marcação de cena, não se fala.

## Fala cronometrada

**[3:00–3:50] 8 casos de uso e relacionamentos**

Obrigado, Luccas. No E3 temos **8 casos de uso**. UC-01 registrar teleorientação. UC-02 registrar ficha é a base de **três `<<extend>>`**: UC-04 recusa, UC-06 consumo de fármaco e UC-08 sincronização após reconexão. UC-03 solicitar pré-admissão é o **fluxo crítico** e **inclui obrigatoriamente** UC-05 validar prioridade, porque a prioridade é herdada, não recalculada. UC-07 consulta a ficha. A justificativa é simples: `extend` é opcional — a maioria dos atendimentos não tem recusa, fármaco ou período offline; `include` é obrigatório — qualquer C3 passa pela validação.

**[3:50–4:50] 9 classes e o dicionário**

No E4 são **9 classes**. `RegistroClinico` é abstrata e concentra autoria, `ocorrido_em`, `registrado_em`, versão, `substitui_id`, motivo de correção e estado de sincronização. As três subclasses são `RegistroSinaisVitais`, `Procedimento` e `ConsumoFarmaco` — assim o versionamento vale para os três. As demais: `Teleorientacao`, `Prontuario`, `PreAdmissao`, `RecusaAtendimento` e `PublicacaoEvento`. `PublicacaoEvento` é **fila de entrega** para o G6, não trilha de auditoria: guarda o `evento_id` e reentrega sem duplicar, sem conteúdo clínico. Referências a G1, G2, G4, G5 e G6 são só IDs — não modelamos entidades de outros grupos. E o dicionário, seção 6, classifica cada campo como clínico, pessoal, metadado ou identificador; clínicos e pessoais são cifrados em repouso e em trânsito.

**[4:50–6:00] Sequências e estados**

No E5 temos **6 sequências, 3 máquinas de estado e 3 atividades**. Abro DS-04, ficha offline: o registro é gravado local com `registro_id`, que é a **chave de idempotência**; na reconexão ele sobe, a central reconhece o mesmo ID e não duplica; se a conexão cair no meio, reenvia só o não reconhecido. DS-02 é a pré-admissão no caminho feliz: valida prioridade e completude localmente e publica o C3 **uma única vez**. DS-03 cobre indisponibilidade: sem conexão fica `PENDENTE_DE_ENVIO`; leito negado vira `NEGADA` com motivo e a ficha volta a `EM_PREENCHIMENTO`; sem resposta vira `SEM_RESPOSTA` e permite reenvio manual. Nas máquinas: o `Prontuario` só encerra quando **não há registro pendente**, inclusive a partir de `ABERTO` e de `AGUARDANDO_LEITO`; a `RecusaAtendimento` só fica `ASSINADA` com as **três evidências**. E há DA-01 para as decisões da pré-admissão, DA-02 para a recusa e DA-03 para o desvio sem viatura do ADR-05.

**[6:00–6:40] ADRs**

Fechamos com **5 ADRs: 2 aceitos e 3 propostos**. Aceitos: registros imutáveis e versionados — corrigir cria nova versão, não sobrescreve; e offline-first com sincronização idempotente. Propostos, cada um com plano B: prioridade no C2; recusa como entidade de três evidências; teleorientação vinculada ao chamado com despacho opcional. Nenhum proposto é tratado como aceito: depende de G1, G2 e G6.

**[6:40–7:00] Gancho para o Geliton**

Modelo e decisões estão coerentes com os contratos. O Geliton mostra a prova: rastreabilidade, testes e protótipos.

## Versão de 30 s (se atrasar)

> Oito UCs: UC-02 é base de três extends (recusa, fármaco, sync) e UC-03 inclui UC-05. Nove classes, com `RegistroClinico` abstrata e três subclasses. Seis sequências, três máquinas de estado e três diagramas de atividade. Cinco ADRs, dois aceitos e três propostos com plano B.

## Perguntas prováveis

| Pergunta | Resposta curta | Evidência |
| --- | --- | --- |
| Por que `RegistroClinico` é abstrata? | As três subclasses compartilham autoria, horário, versão, motivo de correção e sincronização; evita repetir regra e garante versionamento nos três. | [`dicionario-de-dados.md`](../dicionario-de-dados.md), §1 e §2.2 |
| Por que a recusa é entidade e não campo? | Tem ciclo de vida próprio e três evidências com donos diferentes; sem as três não publica evento. | [`adr-g03-04`](../adr/adr-g03-04-recusa-de-atendimento-como-entidade-com-tres-evidencias.md), ME-G03-03 |
| E se o paciente não assinar? | Fica `NAO_ASSINADA`, com testemunha e ciência, mas **sem** `RECUSA_ASSINADA`. | [`ct-g03-05`](../testes/ct-g03-05-recusa-sem-evidencia-completa-nao-publica-evento.md) |
| Por que offline-first? | A rede em campo é instável; cada registro é local e o `registro_id` impede duplicidade no reenvio. | [`adr-g03-03`](../adr/adr-g03-03-ficha-offline-first-com-sincronizacao-idempotente.md), DS-G03-04 |
| Como tratam dois registros do mesmo fato? | Não sobrescreve: correção gera versão com `substitui_id`; o envio ordena por `ocorrido_em`. | [`modelagem-comportamental.md`](../modelagem-comportamental.md), DS-G03-04 |
| `PublicacaoEvento` é auditoria? | Não; a trilha é do G6. É só a fila de entrega, com `evento_id` e sem conteúdo clínico. | [`dicionario-de-dados.md`](../dicionario-de-dados.md), §2.9 |
| Por que `include` em UC-05 e `extend` nos outros? | `include` é obrigatório em qualquer C3; `extend` é opcional e só ocorre em recusa, fármaco ou offline. | [`uc-g03-00`](../casos-de-uso/uc-g03-00-catalogo-e-relacionamentos.md) |

## Se a banca pedir para abrir a evidência

1. [`diagramas/ds-g03-04-ficha-offline-sincronizacao.svg`](../diagramas/ds-g03-04-ficha-offline-sincronizacao.svg) — offline, idempotência e reenvio.
2. [`diagramas/ds-g03-02-solicitar-pre-admissao.svg`](../diagramas/ds-g03-02-solicitar-pre-admissao.svg) — caminho crítico da pré-admissão.
3. [`diagramas/me-g03-01-estados-prontuario.svg`](../diagramas/me-g03-01-estados-prontuario.svg) — guardas do estado da ficha.
4. [`adr/`](../adr/) — os cinco ADRs.
