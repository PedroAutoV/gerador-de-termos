# Gerador de Termos — Auto Vale Prevenções

Gerador de termos em um único arquivo HTML. Funciona no navegador, sem instalação e sem servidor.

## Termos disponíveis

- **Termo de Entrega do Veículo** (terceiro)
- **Termo de Renúncia** (associado)
- **Termo de Responsabilidade**

## Regras de preenchimento

- **Endereço**: preenchido manualmente; o comprovante de residência não é importado.

## Como usar

1. Abra o link do GitHub Pages: **https://pedroautov.github.io/gerador-de-termos/**
2. Escolha a aba do termo desejado.
3. Preencha os dados.
4. Clique em **Gerar Termo (Imprimir/Salvar PDF)**.
5. Na janela de impressão, desmarque **Cabeçalhos e rodapés** e escolha **Salvar como PDF**.

## Recursos

- Dados do veículo compartilhados entre os termos (marca/modelo, ano, placa e cor).
- Preenchimento salvo automaticamente no navegador (`localStorage`).
- PDF gerado com o nome do termo e do cliente.
- Layout com a logo e o cabeçalho da Auto Vale.

## Privacidade

Os dados preenchidos nos formulários ficam apenas no navegador de quem usa o gerador (`localStorage`). Nada é enviado para servidores e nenhum dado de cliente fica salvo neste repositório.

## Rodar localmente

Baixe o `index.html` e abra no navegador.

