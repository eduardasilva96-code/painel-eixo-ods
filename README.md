# Painel · Eixos Estratégicos e ODS

Painel interativo que relaciona os 6 eixos estratégicos aos Objetivos de Desenvolvimento Sustentável (ODS 1 a 18). Traz os 150 fatores do diagnóstico PICAPS, com definições e ícones, todas as metas dos ODS ligados a cada eixo (179) e os equipamentos públicos do território.

## Conteúdo

- `index.html`: o painel. É um arquivo único e não depende de servidor.
- `dados/base_powerbi_eixos_ods.xlsx`: a base estruturada para importar no Power BI. A aba Leia-me explica os relacionamentos e as medidas DAX.
- `icones/`: os ícones em PNG dos eixos, dos ODS e dos equipamentos.
- `logos/`: os logos do PICAPS e da roda dos ODS.

## Publicar no GitHub Pages

1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)`, e clique em **Save**.
4. Em um ou dois minutos, o painel fica disponível em `https://eduardasilva96-code.github.io/painel-eixo-ods/`.

## Créditos

- Fatores do diagnóstico, definições, foco de cada eixo, ícones dos fatores e imagens de fundo: PICAPS, conforme o guia “6 Eixos Estratégicos” (https://fernandamachiner.github.io/fatores/).

## Status do conteúdo

- Cada eixo reúne todas as metas dos ODS ligados a ele no diagrama dos 6 eixos: 179 metas no total, sendo 169 dos ODS 1 a 17 e 10 do ODS 18.
- As metas dos ODS 1 a 17 são resumos das metas da Agenda 2030 (ONU), conforme o IPEA. As do ODS 18 resumem a cartilha de metas e indicadores do ODS 18, Igualdade Étnico-Racial (CNODS).
- Ainda precisa ser validada pela equipe: a ligação entre equipamentos e eixos.
- Os ícones de equipamentos públicos são provisórios.
