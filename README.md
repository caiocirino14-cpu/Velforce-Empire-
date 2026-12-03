# Velforce Empire — Site Oficial

Loja de artigos esportivos com fotos autorais. Site estático (HTML, CSS e JS puros), sem servidor: carrinho, pedidos, rastreio e devoluções ficam salvos no navegador (localStorage).

## Como usar
1. Extraia o ZIP e abra `index.html` no navegador, **ou**
2. Suba a pasta inteira no Netlify, Vercel ou GitHub Pages.

Conta de teste: `arthur.dias@gmail.com` / senha `123456`

## O que mudou nesta versão

**Fotos**
- Todas as 103 fotos dos produtos foram refeitas a partir dos originais em alta (4000×6000), num formato único 2:3, inteiras, sem corte, com contraste e nitidez ajustados.
- Cada produto agora tem a galeria completa (2 a 6 fotos). Miniaturas em `img/produtos/thumb/`, fotos grandes em `img/produtos/`.

**Banners**
- As 3 artes (New Collection, Seu Jogo Continua, Eleve Cada Passo) aparecem inteiras em 16:9, em 1920×1080, sem corte e sem o botão sobreposto.
- Carrossel no topo com setas, pontos e deslizar no celular; as mesmas artes aparecem abaixo das categorias.
- Faixa única rotativa no topo com os avisos (frete grátis, cupons, troca, parcelamento, rastreio).

**Categorias e menu**
- Menu: Início · Tênis · Bolas · Acessórios · Camisas · Lançamentos · Favoritos.
- Home com categorias só com símbolos, em grade alinhada.
- "Camisas" reúne Times, Streetwear e Blusas, com filtros. Os links antigos (times, camisetas, blusas, calçados) redirecionam sozinhos.

**Produto**
- Galeria com miniaturas, lupa de zoom no desktop, tela cheia (setas, teclado, deslizar e clique para ampliar).
- Tamanho obrigatório, guia de tamanhos, cálculo de frete por CEP com Padrão e Expressa, abas de descrição, ficha técnica, entrega e avaliações.
- Visualização rápida com galeria em qualquer card.

**Entrega (padrão Shopee)**
- Checkout salva itens, endereço (preenchimento automático pelo CEP via ViaCEP) e frete escolhido.
- Página de rastreio: status, código BR…VF, previsão em dias úteis, mapa do Brasil com a rota e o pacote se movendo, etapas e histórico com data e hora.
- O rastreio avança sozinho com o tempo real. Para demonstrar: "Avançar etapa" e "Simular entrega ao vivo".
- Meus pedidos com abas: Todos, A pagar, Preparando, A caminho, Entregues, Devoluções. Confirmar recebimento, avaliar e comprar novamente.

**Devoluções**
- Nova página `pages/devolucoes.html`: política, solicitação em 5 passos (pedido, itens, motivo com fotos, troca de tamanho ou reembolso por Pix/cartão/vale +10%, postagem ou coleta), código de postagem e acompanhamento da devolução.
- Só libera pedidos entregues há até 30 dias.

**Outros**
- CSS reescrito do zero (antes havia várias camadas de regras conflitantes, origem dos cortes).
- Rodapé com ícones sociais corrigidos e bandeiras de pagamento; botões do WhatsApp e do assistente empilhados, sem sobreposição.
- Cupons realmente descontam no total; busca com sugestões ao digitar; proteção contra código malicioso em avaliações e no chat.

## Cupons de teste
VELFORCE10 (10%, mín. R$ 100) · EMPIRE20 (20%, mín. R$ 250) · PRIMEIRACOMPRA (R$ 30, mín. R$ 150) · FRETEGRATIS · BOLA15 (bolas e acessórios)

Cartão de teste recusado: `4000 0000 0000 0002`. Qualquer outro cartão válido é aprovado.

---
Velforce Empire © 2026
