# LP 5 — Soluções Completas · Smartx

Landing page da **solução RFID completa** da Smartx: tags, equipamentos e sistema de um só fornecedor.
Destino da **campanha única de Google Ads que reúne as soluções das LPs 1 a 4** (SP, MG, SC e PR; atendimento em todo o Brasil).
Palavra-chave principal: **sistema rfid** (está no H1 e no título da aba). Palavras-chave: a soma das 4 campanhas (101 termos), com as negativas da conta.

URL final proposta: `https://lp.smartx.com.br/solucoes-rfid` (**caminho a confirmar**). Canonical, sitemap e robots já apontam para ela; o `vercel.json` serve a página nesse caminho e na raiz.

## Estrutura

`index.html`: página única e autocontida (HTML, CSS e JS inline). Sem dependência externa: a fonte Plus Jakarta Sans vai em `assets/fonts/`. Sem menu de navegação, sem botão de WhatsApp e sem formulário próprio. Mesmo design system das LPs 2 e 4.

Seções: topo (H1 + 3 pilares + selos; ilustração do CD conectado) · números e logos de clientes (carrossel) · solução por pilar: Tags (4) · Equipamentos (6) · Sistema (3 camadas) · tabela "o que a solução usa em cada processo" (5) · frase de autoridade + caminho da leitura do chip ao ERP · aplicações (4, com foto) · etapas do atendimento (4) + dados que o cliente pode enviar (6) · segmentos (8) · diferenciais (5) · perguntas frequentes (7, centralizadas, com FAQPage no JSON-LD) · faixa de CTA · cotação.

Âncoras dos pilares: `#tags`, `#equipamentos`, `#sistema` (os 3 pontos do topo levam até elas).


## Desempenho (17/12/2026)

- Fonte **Plus Jakarta Sans** servida com a página (`assets/fonts/`, variável 400–800, latin e latin-ext; licença OFL), com `preload` e `@font-face` no início do `<style>`. Antes vinha do Google Fonts e bloqueava a renderização (~0,8 s).
- O topo não usa mais a animação de entrada: o H1 é o LCP e só aparecia depois do JavaScript. No Lighthouse mobile local (LP 3), FCP foi de 3,0 s para 1,3 s e LCP de 3,1 s para 2,0 s.
- Logo do header em `logo-smartx-preto-400.webp` (400×64); o original de 744px segue no JSON-LD.
- No WordPress (`lps.187-127-0-159.sslip.io`) o desempenho fica no vermelho por causa do servidor e dos plugins, não da página: Apache sem gzip/brotli e em HTTP/1.1, jQuery e `b2-suite/chat.js` no `<head>` sem `defer`, e GTM + 2 gtag + pixel da Meta carregados de imediato.

## Oferta (13 itens em 3 pilares)

| Pilar | Itens | Imagem |
|---|---|---|
| Tags | Etiquetas patrimoniais · Etiquetas têxteis e laváveis · Etiquetas de recebimento e expedição · Tags especiais sob medida | `assets/tags/*.webp` (800×600, fundo cinza de estúdio igual ao da LP 3) |
| Equipamentos | Portais RFID · Túneis, cabines e caixas de leitura · Mesas de conferência · X Pad · Leitores de mão e coletores · Read Car e Pallet Reader | `assets/equipamentos/*.webp` (800×800, fundo branco) |
| Sistema | X-Bridge · X-View · X-GRID | `assets/sistema/sistema-smartx-camadas.webp` (imagem "softwares-X" do site) + ícones |

O catálogo detalhado de cada família continua nas LPs específicas (LP 3 tags; LPs 2 e 4 equipamentos).


## Clientes em destaque e FAQ (revisão de 17/12/2026, LPs 2, 3, 4 e 5)

- **Riachuelo, Renner e Havan** ficam numa fileira fixa de 3 cartões maiores (`.logos-featured`), logo abaixo de "Empresas que confiam na Smartx" e no topo da coluna de logos, à direita dos números; as duas fileiras de carrossel seguem com os demais logos. A altura de cada logo é ajustada por `--h` no próprio `<img>` para os três terem o mesmo peso visual. No celular, os 3 cartões ficam um embaixo do outro. CSS no bloco "Clientes em destaque" no fim do `<style>`.
- **"O que é RFID?"** é a primeira pergunta do FAQ, também no FAQPage do JSON-LD.

## Padrão B2 (igual nas 5 LPs da Smartx)

- **Header** no modelo da Safemine: barra branca fixa, filete âmbar→grafite no topo, logo preto, frase central com selo (some abaixo de 1024px) e CTA retangular "Solicite sua cotação" ("Cotação" no celular). Sombra só depois de rolar. Sem menu.
- **Largura do conteúdo**: 1320px, com margens de 24px no celular e 40px no desktop (`--page` e `--gutter` no fim do CSS). Header, seções e rodapé usam a mesma largura.
- **CTAs** iguais nas 5: cantos de 12px, âmbar `#f5a40c` com texto grafite, ícone de 18px. Tamanhos: hero 56px (fonte 16px) · seções 52px (15px) · cards 44px (14px, branco com borda) · linha de tabela 36px (13px). Faixa âmbar usa o botão grafite. Bloco "CTAs" no fim do CSS (`--cta-*`).
- **Tipografia** igual nas 5: Plus Jakarta Sans; H1 56px · H2 44px · H3 de card 20px, de linha de produto 25px, de painel 32px · texto 16px · texto de apoio 17px · eyebrow 12px (15px no hero). Bloco "Tipografia" no fim do CSS.
- **Logo** do header leva a https://www.smartx.com.br/ (nova aba).
- **Rodapé** em uma linha a partir de 1300px (entre 1024 e 1299px quebra centralizado): © ano automático + link smartx.com.br · endereço · telefone (11) 5034-8111 e e-mail smartx@smartx.com.br (os do site, página Contato) · política de privacidade · "Desenvolvido por B2 Marketing Industrial".
- **CNPJ pendente**: não está no site da Smartx; entra no primeiro item do rodapé quando o cliente enviar.

## Direção visual (revisão de 30/11/2026, igual nas 5 LPs)

- **Hero** de ponta a ponta, colado no header, cantos arredondados só embaixo. Nesta LP a ilustração do CD (`hero-solucao-rfid.webp`) é o plano de fundo de toda a seção, com gradiente escuro à esquerda para o texto; 2 colunas (texto até 720px · chat de 300px alinhado embaixo), com os 2 cartões "Um só projeto"/"Leituras no seu ERP" em vidro fosco abaixo dos selos. Altura ~795px a 1440px (cabe na dobra de 900px).
- **Seções** em faixas retas (sem cartão), respiro de 96px (64px no celular), fundo alternado branco/cinza `#f5f5f3` entre as claras; cabeçalhos à esquerda.
- **Ordem** "produto primeiro": prova → linhas → tabela → dor → aplicações → como funciona → segmentos → diferenciais → faixa âmbar → FAQ → cotação.
- **Prova**: números soltos com divisórias + logos em cartões num carrossel. **Diferenciais**: título, texto e CTA à esquerda; cartão escuro "Fabricação própria" + 2×2.
- **Cotação** no padrão B2 4.1.4: fundo cinza, formulário à esquerda, texto + 3 selos à direita (no celular o texto vem antes).
- Ícones (44px, grafite com ícone âmbar), FAQ (860px, "+"/"−") e cartões claros (canto 16px) iguais nas 5.
- O bloco "DIREÇÃO VISUAL" fica no fim do CSS.

## Conversão (2 shortcodes + CTAs do plugin)

- **Chat**: coluna de 300px no hero, `<div id="shortcode-chat">[atendimento_chat id="default"]</div>`.
- **Formulário**: seção de cotação, `<div id="shortcode-cotacao">[atendimento_form id="default-form"]</div>`.
- Os dois espaços não têm caixa, título nem placeholder: só o shortcode, que o WordPress renderiza ao publicar.
- Todo CTA de conversão é `<button type="button" class="btn-slave-whats">`: o plugin de atendimento captura o clique.
- Sem WhatsApp (decisão do cliente) e sem barra fixa de CTA no celular.

## Rastreamento (`data-cta`, para configurar no GTM/GA4)

`header-cta` · `hero-primary` · `hero-secondary` · `hero-pilar-tags` · `hero-pilar-equipamentos` · `hero-pilar-sistema` (links para os pilares) · `linhas-tags` · `linhas-equipamentos` · `linhas-sistema` · `especificacoes-cta` · `processo-cta` · `faixa-cta` · `faq-cta` (botão "Falar com especialista" abaixo das perguntas) · `cotacao-cta` (botão "Falar com especialista" da cotação)

## Configuração (bloco `CONFIG` no `<script>` final)

- `gtmId`: ID do Google Tag Manager. Vazio = não carrega.
- `privacyUrl`: política de privacidade (já com a do site).
- Eventos no `dataLayer`: `cta_click` (com `cta_local` = `data-cta` e `produto`) e `faq_open`.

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
| `clientes/*.webp` | 3 em destaque + 2 fileiras de carrossel (17 logos) | LP 4 |
| `og-solucoes-rfid.jpg` (1200×630) | compartilhamento | recorte do topo + faixa âmbar |

## Pendências

- **Caminho da URL final** (`/solucoes-rfid` é sugestão) e domínio `lp.smartx.com.br` apontado para a Vercel.
- ID do GTM. Conferir no WordPress os shortcodes do chat e do formulário (hoje com os ids padrão `default` e `default-form`).
- Hex oficiais de cor.
- **Confirmar com a Smartx:** as combinações da tabela "o que a solução usa em cada processo" e a linha "Solução" dos cards de aplicação (montadas a partir das LPs 1 a 4).
- **Tags especiais sob medida:** sem foto própria — usa a tag SMTX3612 como ilustração. Trocar quando houver foto de uma tag especial.
- "Software Xtrack" (página patrimonial do site): confirmar se é outro sistema ou parte do X-View.
- Lacunas do briefing sem resposta na página: "leitor rfid longo alcance" (sem ficha técnica), prazo de entrega e suporte, velocidade de retorno (payback segue proibido).
- **Sobreposição de campanhas:** os 101 termos também estão nas Campanhas 01 a 04. Se rodarem ao mesmo tempo, disputam o mesmo leilão (decisão de mídia).

## Deploy

- **Vercel** (projeto `lp-5-solucoes-completas-smartx`), conectada a este repositório: todo push na `main` publica em produção.
- **WordPress (branch `wp-build`)**: todo push na `main` roda o workflow `.github/workflows/build-wp.yml`, que executa `scripts/build-wp.py` e publica a saída na branch órfã `wp-build`, lida pelo plugin B2 LP Publisher. A saída tem o `index.html` na raiz, só os arquivos de `assets/` que a página usa, com caminhos absolutos (`/assets/...`), e `robots.txt` e `sitemap.xml`. O script falha se faltar algum arquivo referenciado.
- Para conferir localmente: `python3 scripts/build-wp.py` gera `dist/` (fora do Git) e lista os arquivos de `assets/` sem uso na página.
