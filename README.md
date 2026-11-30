# LP 5 — Soluções Completas · Smartx

Landing page da **solução RFID completa** da Smartx: tags, equipamentos e sistema de um só fornecedor.
Destino da **campanha única de Google Ads que reúne as soluções das LPs 1 a 4** (SP, MG, SC e PR; atendimento em todo o Brasil).
Palavra-chave principal: **sistema rfid** (está no H1 e no título da aba). Palavras-chave: a soma das 4 campanhas (101 termos), com as negativas da conta.

URL final proposta: `https://lp.smartx.com.br/solucoes-rfid` (**caminho a confirmar**). Canonical, sitemap e robots já apontam para ela; o `vercel.json` serve a página nesse caminho e na raiz.

## Estrutura

`index.html`: página única e autocontida (HTML, CSS e JS inline). Única dependência externa: Google Fonts (Plus Jakarta Sans). Sem menu de navegação, sem botão de WhatsApp e sem formulário próprio. Mesmo design system das LPs 2 e 4.

Seções: topo (H1 + 3 pilares + selos; ilustração do CD conectado) · números e logos de clientes (carrossel) · solução por pilar: Tags (4) · Equipamentos (6) · Sistema (3 camadas) · tabela "o que a solução usa em cada processo" (5) · frase de autoridade + caminho da leitura do chip ao ERP · aplicações (4, com foto) · etapas do atendimento (4) + dados que o cliente pode enviar (6) · segmentos (8) · diferenciais (5) · perguntas frequentes (8, com FAQPage no JSON-LD) · faixa de CTA · cotação.

Âncoras dos pilares: `#tags`, `#equipamentos`, `#sistema` (os 3 pontos do topo levam até elas).

## Oferta (13 itens em 3 pilares)

| Pilar | Itens | Imagem |
|---|---|---|
| Tags | Etiquetas patrimoniais · Etiquetas têxteis e laváveis · Etiquetas de recebimento e expedição · Tags especiais sob medida | `assets/tags/*.webp` (800×600, fundo cinza de estúdio igual ao da LP 3) |
| Equipamentos | Portais RFID · Túneis, cabines e caixas de leitura · Mesas de conferência · X Pad · Leitores de mão e coletores · Read Car e Pallet Reader | `assets/equipamentos/*.webp` (800×800, fundo branco) |
| Sistema | X-Bridge · X-View · X-GRID | `assets/sistema/sistema-smartx-camadas.webp` (imagem "softwares-X" do site) + ícones |

O catálogo detalhado de cada família continua nas LPs específicas (LP 3 tags; LPs 2 e 4 equipamentos).

## Conversão (shortcode do plugin)

Na seção `#cotacao` há o `<div id="shortcode-cotacao">`. Cole ali o shortcode do plugin (ou o HTML que ele gera).
Enquanto o div estiver vazio, aparece um **bloco provisório** que abre um e-mail para `smartx@smartx.com.br` já com os 6 dados (processo, o que identificar, material, pontos de leitura, sistema, segmento), a solução clicada e as UTMs/gclid. Para trocar o e-mail, edite `CONFIG.fallbackEmail`.

## Configuração (bloco `CONFIG` no fim do `index.html`)

- `gtmId`: ID do Google Tag Manager. Vazio = não carrega.
- `privacyUrl`: política de privacidade (já com a do site).
- `campanha` / `grupo`: nomes **provisórios** da campanha única (vão no e-mail provisório). Ajuste quando a campanha for criada.
- Eventos no `dataLayer`: `cta_click` (com `cta_local` e `produto`) e `faq_open`. UTMs, `gclid` e `keyword` ficam guardados por 90 dias.

## Cores

Tokens **provisórios** (grafite + âmbar do "X" do logo) no `:root`, iguais aos das LPs 1 a 4. Quando a Smartx enviar os hex oficiais, troque só ali.

## Imagens (`assets/`)

| Arquivo | Onde | Origem |
|---|---|---|
| `hero-solucao-rfid.webp` (1376×768) | topo | `bg-hero-smartx.webp` do site (maior resolução disponível) |
| `tags/*.webp` | pilar Tags | LP 3 (`smtx5515`, `smtx3612`) e site (`SMTX7015LAV`, `SMTX10050D`) |
| `equipamentos/*.webp` | pilar Equipamentos | site (V Portal, Túnel, Mesa Selfpicking) e LP 4 (X Pad, coletor, Read Car, Pallet Reader) |
| `sistema/sistema-smartx-camadas.webp` | pilar Sistema | site (`softwares-X.png`) |
| `aplicacoes/*.webp` (800×600) | cards de aplicação | site (páginas de solução e segmento) |
| `clientes/*.webp` | carrossel (20 logos) | LP 4 |
| `og-solucoes-rfid.jpg` (1200×630) | compartilhamento | recorte do topo + faixa âmbar |

## Pendências

- **Caminho da URL final** (`/solucoes-rfid` é sugestão) e domínio `lp.smartx.com.br` apontado para a Vercel.
- Shortcode do plugin e GTM.
- Hex oficiais de cor.
- **Confirmar com a Smartx:** as combinações da tabela "o que a solução usa em cada processo" e a linha "Solução" dos cards de aplicação (montadas a partir das LPs 1 a 4).
- **Tags especiais sob medida:** sem foto própria — usa a tag SMTX3612 como ilustração. Trocar quando houver foto de uma tag especial.
- "Software Xtrack" (página patrimonial do site): confirmar se é outro sistema ou parte do X-View.
- Lacunas do briefing sem resposta na página: "leitor rfid longo alcance" (sem ficha técnica), prazo de entrega e suporte, velocidade de retorno (payback segue proibido).
- **Sobreposição de campanhas:** os 101 termos também estão nas Campanhas 01 a 04. Se rodarem ao mesmo tempo, disputam o mesmo leilão (decisão de mídia).

## Deploy

Vercel (projeto `lp-5-solucoes-completas-smartx`), conectada a este repositório: todo push na `main` publica em produção.
