# Fala — Luccas · Problema, escopo, requisitos e premissas (3 min)

> **Banca G03 · M4 — Bloco 1 de 4.**
> Tempo-alvo: **3 min** (0:00–3:00 do total de 15).
> Apoio: [`roteiro-banca.md`](roteiro-banca.md) · [`perguntas-respostas.md`](perguntas-respostas.md) · [`README`](../README.md).
> Ritmo de referência: 140–150 palavras/min. Texto falado em primeira pessoa; `[ ]` é marcação de cena, não se fala.

## Fala cronometrada

**[0:00–0:30] Abrir pela dor**

Boa noite. O G03 resolve um problema concreto: a informação clínica nasce na rua, mas chega ao hospital desorganizada. A recepção redigita tudo e o leito crítico demora a ser reservado. Nosso módulo registra o que o médico regulador orienta e o que a equipe mede e faz em campo, e transforma esse registro em um pedido de pré-admissão enviado **antes** de a ambulância chegar.

**[0:30–1:10] Fronteiras do módulo**

O módulo começa no contrato **C2 `despacho_ativo`**, do G2, que abre a ficha; a teleorientação sem viatura é a exceção tratada no ADR-G03-05. Termina em três saídas: **C3 `pedido_pre_admissao`** para o G4; **C4 `consumo_farmaco`** para o G5; e os eventos **C5** para o G6 — `TELEORIENTACAO_REGISTRADA`, `RECUSA_ASSINADA` e `PRONTUARIO_ACESSADO`. Fica fora do escopo: prioridade é G1, despacho é G2, reserva é G4, estoque é G5, auditoria e assinatura são G6. O G3 **herda, publica e referencia** — não recalcula nem duplica.

**[1:10–2:00] Os requisitos (15 RF em 5 blocos + 8 RNF)**

São **15 requisitos funcionais** em cinco blocos. Teleorientação: RF-01 registra autor, horário do fato, destinatário e conteúdo; RF-02 publica o evento. Ficha: RF-03 abre pelo C2; RF-04 sinais vitais versionados; RF-05 procedimentos; RF-06 fármaco com lote e C4; RF-07 uso offline; RF-08 sincronização sem duplicar. Pré-admissão: RF-09 emite o C3 com seis campos; RF-10 valida prioridade herdada e completude; RF-11 trata reservado ou negado. Recusa: RF-12 exige três evidências; RF-13 publica `RECUSA_ASSINADA`. Acesso: RF-14 restringe por perfil; RF-15 registra e publica cada acesso. Nos **8 não funcionais**: sincronização ≤ 5 s; zero perda de registro; 100% dos campos clínicos cifrados; alvo de toque ≥ 44 px e sinais vitais em ≤ 8 toques; identificação CFM em 100% das teleorientações; C3 em ≤ 3 s; contratos estáveis; e bloqueio por inatividade ≤ 2 min. Os números marcados como premissa são **alvos**, não medições.

**[2:00–2:40] Premissas e questões abertas**

Seis premissas sustentam o modelo. **P1**: a prioridade vem no C2 e é somente leitura — proposta no ADR-01. **P2**: o `eta_hospital` é informado pela equipe ou pelo regulador, porque nenhum contrato o traz. **P3**: recusa com três evidências. **P4**: G4 responde reservado ou negado. **P5**: consentimento dispensado em emergência, pela CFM 2.314, art. 15. **P6**: tratamos teleorientação como ato de telemedicina, com os campos do art. 13. As questões abertas são **Q1 a Q5**: prioridade no C2, origem do ETA, teleorientação sem viatura, autoria da recusa e evento da pré-admissão.

**[2:40–3:00] Gancho para o Tulio**

Em resumo: escopo claro, requisitos rastreados e cada contrato com seu dono. O Tulio mostra como isso virou modelo.

## Versão de 30 s (se atrasar)

> O G03 cobre teleorientação, ficha pré-hospitalar e pré-admissão. Começa no C2, termina no C3, C4 e nos eventos C5; não decide prioridade, despacho, leito, estoque nem auditoria. São 15 RF e 8 RNF, com 6 premissas e 5 questões abertas registradas no README.

## Perguntas prováveis

| Pergunta | Resposta curta | Evidência |
| --- | --- | --- |
| O grupo implementou o sistema? | Não. O produto é modelagem, especificação, testes e protótipo. | [`README`](../README.md), Relatório técnico (E7) |
| Por que começa no C2 e não no chamado? | Chamado e prioridade são G1; despacho é G2. O primeiro contrato que traz dados ao G3 é o C2. | [`requisitos.md`](../requisitos.md), [`adr-g03-05`](../adr/adr-g03-05-teleorientacao-vinculada-ao-chamado-com-despacho-opcional.md) |
| O C2 não traz prioridade; como o C3 exige prioridade herdada? | ADR-G03-01 propõe incluir o campo; se recusado, o plano B é consultar G1 por `chamado_id`. | [`adr-g03-01`](../adr/adr-g03-01-prioridade-herdada-no-c2.md) |
| Quem fornece o `eta_hospital`? | Premissa P2: equipe ou regulador. Nenhum contrato fornece; é a questão Q2, aberta. | [`README`](../README.md), P2 e Q2 |
| Por que 15 RF e não as 8 sementes? | Sementes compostas foram divididas (RF-05/06, 09/10, 12/13, 07/08, 14/15) e surgiram 3 requisitos novos: RF-03, RF-10 e RF-11. | [`requisitos.md`](../requisitos.md), “Rastro das sementes” |
| Qual o maior risco? | Os ADRs propostos: dependem de aceite de G1, G2 e G6. Cada um tem plano B. | [`matriz-rastreabilidade.md`](../matriz-rastreabilidade.md), “Riscos residuais” |

## Se a banca pedir para abrir a evidência

1. [`README.md`](../README.md) — escopo, premissas P1–P6 e questões Q1–Q5.
2. [`requisitos.md`](../requisitos.md) — 15 RF e 8 RNF, com critério de aceite e origem do alvo.
3. [`adr/adr-g03-01-prioridade-herdada-no-c2.md`](../adr/adr-g03-01-prioridade-herdada-no-c2.md) — proposta e plano B.
