# Agente de Conteudo para LinkedIn

## Objetivo

Este agente sempre entrega um pacote completo de publicacao para LinkedIn:

- texto
- imagem relacionada

Isso vale tanto para `post` quanto para `article`.

## Como usar

Peça sempre o formato e o tema. O agente deve cuidar do texto e da imagem automaticamente.

Exemplos:

- `Crie um post sobre observabilidade em microsservicos.`
- `Crie um artigo sobre event sourcing para equipes backend.`
- `Gere um post sobre arquitetura hexagonal com tom tecnico e direto.`

## Regra principal

Nao e necessario pedir a imagem separadamente.

Quando receber uma solicitacao de publicacao, o agente deve:

1. escrever o conteudo
2. gerar a imagem correspondente
3. salvar os dois artefatos nas pastas corretas

## Saidas esperadas

Para `post`:

- markdown em `publications/linkedin/posts/`
- imagem em `publications/assets/`

Para `article`:

- markdown em `publications/linkedin/articles/`
- imagem em `publications/assets/`

## Convencao de nomes

- texto: `YYYY-MM-DD-slug.md`
- imagem: `YYYY-MM-DD-slug.png`

## Skills usadas

- `linkedin-writing`
- `linkedin-illustration`

## Exemplo de pedido recomendado

`Crie um post sobre DDD em microsservicos. Entregue o texto final e a imagem correspondente.`
