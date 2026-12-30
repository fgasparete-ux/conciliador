# Conciliador Inteligente

**O extrato mostra uma linha. O financeiro precisa saber quais boletos estão dentro dela.** O site concilia banco, maquininha, cartão corporativo e notas fiscais a partir de arquivos exportados, sem API bancária.

### [Abrir o site](https://conciliador-fernanda.vercel.app)

[![Apresentação do Conciliador Inteligente](imagens/apresentacao.png)](https://conciliador-fernanda.vercel.app)

> Empresas, bancos e dados são fictícios.

## O que o site faz

- Abre cada lote de boletos nos títulos que o formam, com a soma fechando no centavo.
- Compara PDV, adquirente e depósito, e aponta taxa cobrada acima do contrato.
- Compara a fatura do cartão corporativo com os comprovantes, inclusive compras parceladas.
- Lê notas em XML e PDF, liga ao pagamento e monta o pacote para a contabilidade.
- Leva cada valor ao centro de custo e ao DRE gerencial, por competência e por caixa.
- **Na dúvida, não decide:** o que foi achado por cálculo vira sugestão, e uma pessoa aprova.

![Painel do Conciliador Inteligente](imagens/painel.png)

## Resultado na base fictícia (novembro/2026)

| Conferência | Resultado |
|---|---|
| Linhas do extrato com o status certo | 157 de 157 |
| Exceções encontradas, sem alarme falso | 71 de 71 |
| Vendas casadas sozinhas | 854 de 857 |
| Linhas da fatura casadas sozinhas | 56 de 63 |

Vale para esta base, criada para testar as regras. Não é promessa para qualquer empresa.

## Privacidade

O processamento acontece no navegador. Nenhum arquivo sai do computador de quem usa.

## Tecnologia

React, TypeScript e Vite. O código não está publicado neste repositório.

## Autoria

Projeto de portfólio de Fernanda Gasparete, idealizado por ela e construído com IA.

© 2026 Fernanda Gasparete. Todos os direitos reservados. Proibida a cópia ou o uso deste projeto, no todo ou em parte, sem autorização da autora.
