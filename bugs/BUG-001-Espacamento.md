# BUG-001 - Espaçamento inadequado na seção Sobre

## Descrição

O texto da seção "Sobre Mim" apresentava espaçamento reduzido entre as linhas em desktops e dispositivos móveis, prejudicando a leitura e a experiência do usuário.

## Ambiente

- Navegador: Google Chrome
- Plataforma: Desktop e Mobile
- Projeto: Portfólio Pessoal

## Passos para reproduzir

1. Acessar o portfólio.
2. Navegar até a seção "Sobre Mim".
3. Observar o espaçamento entre as linhas do texto.

## Resultado esperado

O texto deve possuir espaçamento adequado para facilitar a leitura.

## Resultado obtido

As linhas estavam muito próximas umas das outras, dificultando a leitura.

## Evidências

### Antes da correção

[Visualizar evidência](../evidencias/bug-001-antes.png)

### Após a correção

[Visualizar evidência](../evidencias/bug-001-depois.png)

## Correção aplicada

Ajuste da propriedade `line-height` para melhorar a legibilidade do conteúdo.

## Data de identificação

31/05/2026

## Status

✅ Corrigido