# Fala — Geliton · Rastreabilidade, testes, wireframes e limitações (4 min)

> **Banca G03 · M4 — Bloco 3 de 4.**
> Tempo-alvo: **4 min** (7:00–11:00 do total de 15).
> Apoio: [`roteiro-banca.md`](roteiro-banca.md) · [`perguntas-respostas.md`](perguntas-respostas.md) · [`matriz-rastreabilidade.md`](../matriz-rastreabilidade.md).
> Ritmo de referência: 140–150 palavras/min. Texto falado em primeira pessoa; `[ ]` é marcação de cena, não se fala.

## Fala cronometrada

**[7:00–8:00] A matriz, com uma linha completa**

Obrigado, Tulio. A prova de que o modelo não é ilha é a **matriz de rastreabilidade**. Sigo uma linha completa: **RF-G03-10**, validar prioridade herdada, aponta para **UC-G03-05**, que é `include` de UC-G03-03; as classes são `PreAdmissao` e `Prontuario`; os diagramas são **DS-G03-02** e **DA-G03-01**; a decisão é o **ADR-G03-01**; e os testes são **CT-G03-01** e **CT-G03-02**. Os **15 RF** e os **8 RNF** têm linha; os **8 UCs** aparecem; e cada RNF tem um CT associado. A matriz também lista contratos consumidos e publicados e os riscos com plano B.

**[8:00–9:00] Como os 16 testes foram executados**

Como não há código, “executar” foi **verificação sobre a modelagem**: cada CT confronta o requisito com o diagrama, a máquina de estados, o dicionário, o wireframe ou a matriz, e registra a evidência no próprio arquivo. São **16 CTs**: CT-01 pré-admissão com prioridade herdada; CT-02 bloqueio por dado faltante; CT-03 leito negado preserva motivo e ficha; CT-04 reenvio de lote não duplica; CT-05 recusa sem evidência não publica evento; CT-06 acesso negado gera evento e não exibe dado; CT-07 sincronização no tamanho máximo; CT-08 teleorientação com identificação e evento único; CT-09 C2 duplicado não abre outra ficha; CT-10 correção de sinal vital preserva versão; CT-11 procedimento sem horário não é gravado; CT-12 fármaco sem lote bloqueia e C4 completo; CT-13 cifra e bloqueio por inatividade; CT-14 wireframe com alvo de toque e fluxo; CT-15 C3 sem chamada síncrona no caminho crítico; CT-16 teleorientação sem viatura sem criar chamado. Onde o alvo é numérico — 5 s, 3 s, 45 s — a medição é **alvo de implementação**, e o CT diz isso.

**[9:00–10:00] Wireframes**

No E7 temos **4 wireframes**, cada um com fonte `.drawio`, vetor `.svg` e imagem `.png`. WF-01, ficha em campo: registrar sinais vitais offline com fila local visível. WF-02, solicitar pré-admissão: conferir os seis campos do C3, com prioridade somente leitura. WF-03, registrar recusa: três evidências e os estados. WF-04, bloqueio por inatividade: tela sem dado clínico, com reautenticação. O CT-14 mede alvo de toque ≥ 44 px e conta até 8 toques no fluxo de sinais vitais; o CT-13 confere que a tela bloqueada não mostra conteúdo clínico.

**[10:00–10:40] Limitações, sem rodeio**

Declaro as limitações sem rodeio. Não há implementação: desempenho e teste com 3 pessoas são **alvos**, não medições. ADR-01, 04 e 05 estão **propostos** e dependem de G1, G2 e G6 — o desvio sem viatura já tem atividade e teste, mas o contrato `sem_viatura_disponivel` ainda precisa de aceite. **Q2**, origem do `eta_hospital`, e **Q5**, evento da pré-admissão, seguem abertas. Os números marcados como premissa — 45 s, 8 toques, 2 min, 20 pedidos/min — precisam de validação real. E a releitura humana dos artigos da CFM 2.314 é pendência declarada.

**[10:40–11:00] Encerramento**

Resumindo: do C2 ao C3, com registros versionados, ficha offline, recusa com três evidências e acesso auditado. 15 RF e 8 RNF rastreados até testes, 4 wireframes e limitações declaradas. Obrigado.

## Versão de 30 s (se atrasar)

> A matriz fecha RF → UC → classe → diagrama → ADR → CT; mostro RF-10 completo. Os 16 testes foram verificação sobre a modelagem, com evidência em cada CT. Quatro wireframes fixam as telas; 44 px e 8 toques foram medidos no modelo. As limitações são desempenho, teste com pessoas, ADRs propostos e Q2/Q5.

## Perguntas prováveis

| Pergunta | Resposta curta | Evidência |
| --- | --- | --- |
| Como um teste foi executado sem código? | Verificação sobre a modelagem: CT confrontado com diagrama, estado, dicionário, wireframe ou matriz, com evidência registrada. | [`matriz-rastreabilidade.md`](../matriz-rastreabilidade.md), “Como os testes foram executados” |
| Onde está o teste de fronteira? | CT-09 (C2 duplicado), CT-07 (tamanho máximo), CT-02 (dado faltante), CT-13 (inatividade) e CT-15 (caminho crítico). | [`testes/`](../testes/) |
| Vocês mediram p95 de 3 s ou 5 s? | Não. O modelo prova desenho e cobertura; a medição é alvo de implementação. | CT-07, CT-15, limitações do [`README`](../README.md) |
| Por que 16 testes e não um por requisito? | Cada RF tem ao menos um CT; alguns compartilham teste; os 8 RNF também têm CT. O CT-16 cobre o desvio sem viatura. | [`matriz-rastreabilidade.md`](../matriz-rastreabilidade.md) |
| De onde vem o alvo de 44 px? | Coincide com WCAG 2.5.5 e com a semente do professor; o CT-14 mede no wireframe. | CT-14, RNF-G03-04 |
| Por que bloquear em 2 min? | Premissa do grupo baseada na RN-11; a tela bloqueada não exibe dado clínico e exige reautenticação. | WF-04, CT-13, RNF-G03-08 |
| O que o grupo faria diferente? | Fecharia Q1/Q2/Q3/Q5 no M1, faria o teste de usabilidade assim que o WF-01 existisse e manteria glossário de IDs. | [`README`](../README.md), “O que faria diferente” |
| Como o módulo conversa com os outros grupos? | Consome C2 e prioridade; fornece C3 ao G4, C4 ao G5 e C5 ao G6; entidades compartilhadas são referências. | [`docs/arquitetura-modular.md`](../../../docs/arquitetura-modular.md), matriz |

## Se a banca pedir para abrir a evidência

1. [`matriz-rastreabilidade.md`](../matriz-rastreabilidade.md) — linha completa RF-G03-10.
2. [`testes/ct-g03-09-c2-duplicado-nao-abre-outra-ficha.md`](../testes/ct-g03-09-c2-duplicado-nao-abre-outra-ficha.md) — teste de fronteira.
3. [`prototipos/`](../prototipos/) — os quatro wireframes (`.drawio`, `.svg`, `.png`).
4. [`testes/ct-g03-14-wireframe-alvo-de-toque-e-fluxo.md`](../testes/ct-g03-14-wireframe-alvo-de-toque-e-fluxo.md) — 44 px e fluxo de sinais vitais.
