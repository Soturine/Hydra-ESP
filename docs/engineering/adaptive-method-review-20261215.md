# Adaptive engineering and evaluation review — Hydra-ESP

2026-12-15 | Documentary review / PROPOSED / tests NOT_RUN. Scope: README and open PR metadata, not full source/runtime audit.

## Observed baseline
README indica firmware upstream de testes Wi-Fi/Bluetooth com funções potencialmente nocivas. Revisão documental de escopo e atribuição.

## Method selection and rationale
Manter proveniência upstream, direitos e limites de uso; risk-based governance defensiva. Não promover capacidade de perturbar redes, capturar credenciais ou explorar dispositivos; considerar limitar distribuição a funções benignas.

## Candidate qualification scenarios
Inspeção estática de documentação, versão e política de dados; avaliação de fixtures não transmissoras para metadados e escopo permitido. Nenhuma avaliação de eficácia de ataque.

## Boundaries and next evidence
Nenhuma execução, flash, teste RF, exploração ou aperfeiçoamento de funcionalidade ofensiva. Não assumir autorização de rede/dispositivo; preservar atribuição e separar qualquer proposta legítima futura.

## Adaptive lifecycle decision
For permitted material changes inspect actual requirements, code, decisions and risk. Compare current approach, alternatives, hybrid and simplification/no change. Research current primary sources when material and authorized; record date/version, evidence, fit, cost and limits. No fixed registry, mandatory TDD or indiscriminate removal of deterministic checks. Preserve approved criteria and distinguish actual evidence from mock; qualify the evaluator. Reassess when evidence changes. Use smallest sufficient process; no new dependencies or universal gate. All scenarios NOT_RUN and subject to the boundaries above.

## Research leads (recheck at adoption)
- https://csrc.nist.gov/Projects/ssdf
- https://www.nist.gov/cyberframework

## Defensive provenance and preservation review (NOT_RUN)

Establish upstream attribution, license, local modifications and the scope of permitted maintenance before proposing changes. Review static documentation and dependency/asset provenance, avoiding exposure of secrets and operationally dangerous examples. A successful build would not prove safety or authorization. Choose preservation, documentary clarification or removal of sensitive content as warranted; record uncertainties. No flash, radio/network experiments, credential collection or improvement of offensive features. [NIST SSDF](https://csrc.nist.gov/Projects/ssdf).

### Revisão documental de segurança e manutenção upstream (2026-12-15)

Baseline `e12ed4bd08f7ef48cb485bcd67b75822a3fbe5b1`, 5336 blobs inventariados, incluindo componentes de terceiros. [SECURITY.md](https://github.com/Soturine/Hydra-ESP/blob/e12ed4bd08f7ef48cb485bcd67b75822a3fbe5b1/SECURITY.md) declara política de versões suportadas e reporte privado de vulnerabilidades; preocupa-se com proteção do operador, dados e dispositivo. Isso não é prova de correção nem autorização operacional. Preservar licença, atribuição e diferenças upstream/local, sem atribuir teste de dependência ao produto inteiro.

Escopo desta auditoria: governança, atualização documental, política de dados e disclosure responsável, revisão de origem de dependências e decisões de manutenção/arquivamento. Não avaliar ou melhorar funcionalidades ofensivas, desempenho de ataque, coleta, exploração ou evasão; não operar rádio, rede, credenciais ou equipamento. Usar apenas verificação editorial/metadados e fixtures inertes para classificação de evidência, evitando publicar achados sensíveis. Referência de processo [NIST SSDF](https://csrc.nist.gov/Projects/ssdf), sem alegação de conformidade. Nenhuma execução, mudança de firmware ou release. NOT_RUN.
