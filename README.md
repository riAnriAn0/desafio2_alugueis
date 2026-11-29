# Desafio 2 – Análise exploratória de aluguéis em São Luís

## Estrutura do repositório
```
├── dados/
│   └── imoveis_aluguel.csv   # base original, sem alterações
├── analise_alugueis.ipynb    # notebook executado e comentado
└── README.md
```

## Base de dados
328 anúncios de imóveis para alugar em 8 bairros de São Luís (bairro, tipo, quartos, área, mobiliado, aceita pet, aluguel e condomínio).
Depois da limpeza ficaram 320 anúncios.

**Tratamentos feitos:** remoção de 8 linhas duplicadas, conversão do aluguel de texto (`"R$ 1.930,00"`) para número, padronização dos nomes de bairro (`Ponta da Areia` → `Ponta d'Areia`, `Renascenca` → `Renascença`) e da coluna `mobiliado` (`sim`/`nao`), correção de 2 imóveis com "10 quartos" (erro de digitação) e preenchimento de área e condomínio ausentes.

## Perguntas
1. Quais bairros têm o aluguel mais caro?
2. Qual tipo de imóvel (casa, apartamento ou kitnet) tem o maior preço por m²?
3. Imóveis mobiliados têm aluguel maior que os não mobiliados? *(teste de hipótese)*

Contexto: somos analistas de uma imobiliária que precisa definir preços de anúncios e orientar proprietários e inquilinos.

## Principais conclusões
- **Ponta d'Areia, Calhau e Renascença** são os bairros mais caros (média ≈ R$ 3.000), quase o dobro de Anil, Centro e Cohab (≈ R$ 1.350).
- **Kitnet** tem o menor aluguel total (≈ R$ 1.100), mas o **maior preço por m²** (≈ R$ 36/m² contra ≈ R$ 29 do apartamento e ≈ R$ 31 da casa).
- **Mobiliados** custam em média ≈ R$ 540 a mais. Teste t de Welch: **valor-p ≈ 0,0008** (< 0,05), então a diferença é estatisticamente significativa.
- A mediana do aluguel (R$ 1.790) é menor que a média (R$ 2.090): poucos imóveis caros puxam a média para cima.
