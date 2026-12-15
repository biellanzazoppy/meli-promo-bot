# Meli Promo Bot

Ferramenta de uso interno de uma loja no Mercado Livre para avaliar os convites de promoção que o marketplace envia ao vendedor (campanhas co-participadas `SMART` / `PRICE_MATCHING`) e decidir, pelo WhatsApp, se aceita ou recusa cada oferta.

## Como funciona

1. O Mercado Livre notifica o bot (tópico `public_candidates`) quando um anúncio da loja é convidado para uma promoção.
2. O bot consulta os detalhes do convite: preço atual, preço promocional e quanto do desconto é bancado pelo Mercado Livre (`meli_percentage`) e pelo vendedor (`seller_percentage`).
3. Calcula a margem antes e depois da promoção, considerando tarifa de venda, custo de frete e custo do produto.
4. Envia um resumo para o WhatsApp do responsável pela loja com os botões **Aceitar** / **Recusar**.
5. Ao receber a resposta, aceita ou ignora a oferta via API de promoções do Mercado Livre.

## Exemplo de mensagem

```
MLB123456789 – Produto X
Preço: R$ 129,00 → R$ 109,00 (Meli banca 8%)
Margem: R$ 18,00 → R$ 22,40 ✅
[Aceitar]  [Recusar]
```

## Escopo

- Uso exclusivo da própria loja (1 vendedor).
- Nenhuma ação é tomada sem confirmação manual do responsável.
- APIs utilizadas: Mercado Livre (`/seller-promotions`, `/sites/MLB/listing_prices`) e WhatsApp Cloud API.

## Status

Em desenvolvimento.
