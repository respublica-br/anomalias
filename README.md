# anomalias

Frente separada de identificação de anomalias em compras públicas: motor de regras (R1–R14 e futuras), alertas com trilha de evidência, log de vereditos humanos e datasets rotulados.

## Estado atual

**Planejado — sem código ainda.** Este repositório contém apenas a estrutura inicial, licença e documentação de referência.

- **Fase prevista:** Quando houver acervo cruzado no Garimpo para rodar regras sobre dado real
- **Stack:** Go (`github.com/respublica-br/anomalias`)

Frente definida do desenho (ainda sem código). Decisão explícita de separação (2026-12-12): anomalia é **uso** sobre dados cruzados — não fica dentro do `garimpo-publico` nem presa dentro do `ker-ia`.

## O que vai fazer

- Implementar regras auditáveis e determinísticas primeiro (R1–R14 descritas em [docs/README.md](docs/README.md), mais futuras).
- Emitir alerta sempre com trilha que disparou, evidência, limitações e contexto (objeto + itens vizinhos + modalidade SRP vs. compra direta).
- Aplicar regra "2+ sinais" e veto de fonte primária sobre consenso de modelo.
- Registrar vereditos humanos (positivo confirmado / negativo legítimo parecido) para dataset de treino e calibração.

## O que explicitamente não faz

- Ingerir fontes oficiais ou guardar dado próprio de mineração (consome consulta/exportação do `garimpo-publico`).
- Acusar irregularidade — anomalia é **sinal para conferir**, nunca acusação.
- Gerar documentação de licitação (isso é do `ker-ia`).

## Relação com o Garimpo Público e o Ker.IA

Frente consumidora do `garimpo-publico`, independente do `ker-ia`. Inspirada no desenho operacional de Alice (CGU), Rosie (Serenata de Amor) e VigIA (TCE-SC).

## Documentação

- [docs/README.md](docs/README.md)

## Licença

Código sob licença **MIT** ([LICENSE](LICENSE)).
