# Documentação — `anomalias`

Frente separada de identificação de anomalias em compras públicas. Consome consultas e exportações do `garimpo-publico` — não ingere fontes oficiais e não guarda dado próprio de mineração.

## Princípios

- **Sinal, nunca acusação:** o robô Alice (CGU) teve 76,4% de falso positivo numa amostra de 2021. Todo alerta carrega trilha, evidência, limitações e contexto (objeto, itens vizinhos e modalidade SRP vs. compra direta).
- **Match por palavra inteira, sempre:** substring gerou 96 falsos positivos em 98 hits na validação inicial (ex.: "rum" em "rumo", "gin" em "ginástica").
- **Dedup antes de contar:** publicações duplicadas do mesmo processo inflam contagens sem deduplicação por `(órgão, objeto, valor, data)`.
- **Regra primeiro, modelo local só na exceção:** cascata regra determinística → modelo pequeno local (Ollama) nos casos ambíguos → revisão humana.
- **Veto de fonte primária:** se fonte oficial contradiz o alerta, a confiança é capada e o caso vai para revisão.
- **2+ sinais:** priorizar para revisão humana ocorrências que disparam em mais de um sinal.

## Regras iniciais (R1–R14)

| # | Regra | Por quê | Fonte |
|---|---|---|---|
| R1 | Palavra fora do lugar no item (bebida, luxo) + unidade de saúde/educação | Desvio aparente entre item e finalidade da unidade | `pncp_item` + unidade |
| R2 | Preço unitário fora da faixa (estimado vs. mediana de referência para o mesmo CATMAT) | Outlier de preço é um dos sinais mais fortes | Pesquisa de Preços + `pncp_item` |
| R3 | Mesmo item com preços unitários muito diferentes entre órgãos no mesmo mês | Sobrepreço ou erro de unidade de medida | `pncp_item` por CATMAT |
| R4 | CATMAT incompatível com a descrição | Erro de classificação ou disfarce | CATMAT/CATSER + descrição |
| R5 | Fornecedor com sanção (CEIS/CNEP) ou inidôneo (TCU) vencendo | Cruzamento direto | CGU + TCU + resultados |
| R6 | Mesmo fornecedor vencendo sempre no mesmo órgão | Concentração para conferir | Resultados por CNPJ |
| R7 | Homologado > estimado no item (não na contratação) | Na contratação há ruído de SRP/parcial | `pncp_item` resultado |
| R8 | Valor estimado redondo demais | Estimativa sem pesquisa de preço | `valorTotalEstimado` |
| R9 | Preço homologado acima do PMVG (teto CMED) | Teto legal tabelado para medicamentos | CMED (PMVG) + itens homologados |
| R10 | Fracionamento: soma anual por unidade gestora e mesma natureza acima do teto de dispensa | Critério objetivo (Lei 14.133, art. 75, §1º; IN 67/2021, art. 4º) | Contratações por unidade gestora + classe/PDM |
| R11 | Homologado acima do preço registrado em ata SRP vigente (ou ata vencida como referência) | Vigência da ata (Lei 14.133, art. 84) | PNCP atas + itens homologados |
| R12 | Aditivo sem preservar o desconto da licitação original | Lei 14.133, arts. 127–128 | Contratos/aditivos |
| R13 | Homologado de combustível/GLP acima da mediana ANP da mesma semana/UF | Referência comparativa (fallback município → UF → região registrado) | ANP Série Histórica (CSV) + itens homologados |
| R14 | Benefício ME/EPP com soma de contratos públicos do CNPJ no ano acima do teto de EPP | Limiar legal (Lei 14.133, art. 4º, §2º; LC 123, art. 3º, II); soma no PNCP é piso | Contratos por CNPJ + teto EPP versionado |

## Job diário (desenho)

```text
diariamente
  ler novas publicações coletadas pelo garimpo-publico (watermark por numeroControlePNCP + hash)
  deduplicar publicações repetidas
  executar regras R1–R14 com contexto (objeto + itens irmãos + modalidade)
  emitir apenas achados novos com trilha, evidência e limitações
```

## Datasets e vereditos

Cada veredito humano (positivo confirmado ou negativo "legítimo parecido") vira registro versionado para calibrar limiares e reduzir falsos positivos: `(registro, regra, veredito humano, motivo)`.
