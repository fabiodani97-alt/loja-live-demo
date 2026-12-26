# Loja + Live — sistema de venda online (demo)

Sistema de venda online criado para lojistas que vendem pelas lives do Instagram.
A ideia: na live, a cliente vê a peça, reserva no comentário e muitas vezes some
sem pagar. Com este sistema, ela toca no link, cai direto na peça que está sendo
mostrada e paga na hora — e a loja continua aberta fora do horário da live.

> **Demonstração com loja fictícia.** A "Loja Exemplo" não existe: produtos,
> preços, fotos e contatos são de exemplo, e nenhuma cobrança é feita. Na versão
> real, o pagamento (Pix/cartão) passa pela empresa de pagamentos da própria
> loja, na conta e no CNPJ dela — o dinheiro nunca passa pelo desenvolvedor.

## O que o sistema faz

- **Loja aberta sempre** — catálogo com busca, categorias, tamanhos e estoque
- **Modo live** — a vendedora marca a peça que está mostrando; quem entra pelo
  link/QR Code cai direto nela, com destaque na tela
- **Pagamento na hora** — checkout com Pix ou cartão (demonstrativo), reserva
  temporária da peça enquanto a cliente paga
- **Sacola e entrega** — retirada na loja ou entrega com taxa configurável,
  cupom de desconto (ex.: cupom do story)
- **Painel da lojista** — pedidos com aviso de novo pedido, cadastro de
  produtos, configurações da loja e relatório do dia
- **Sem cadastro para comprar** — a cliente informa só nome e WhatsApp

## Tecnologias

- HTML, CSS e JavaScript puros (sem framework), responsivo para celular,
  tablet e computador
- Dados de demonstração no próprio arquivo; na versão real, o catálogo e os
  pedidos iriam para um banco de dados (ex.: Supabase)

## Como rodar

Abra o `index.html` no navegador (as fotos dos produtos de exemplo estão na
pasta `assets/`). Toque em "Entrar na loja", navegue pelos produtos, teste o
modo live e o painel da lojista.

## O que aprendi

Pensar primeiro no fluxo de quem vende: a peça precisa estar visível de cara
para vender, o pagamento tem que ser no nome da loja, e o painel da vendedora
precisa ser simples o bastante para usar durante a live, com o celular na mão.
