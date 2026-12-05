# Contexto do projeto — Foco Total

Estado atual: **v1.1.2** (2026-12-05). Extensão MV3 local para Chrome e Brave
que oculta seletivamente elementos de distração em **X, Instagram, TikTok,
YouTube e Facebook** — 148 controles independentes, sem conta, backend,
telemetria ou chamadas de rede.

## Arquitetura

| Arquivo | Papel |
|---|---|
| `manifest.json` | MV3. Permissão única `storage`; `host_permissions` só dos 5 sites (`x.com`, `twitter.com`, `www.instagram.com`, `www.tiktok.com`, `www.youtube.com`, `facebook.com`, `www.facebook.com`). Content scripts em `document_start`. |
| `content/engine.js` | Motor compartilhado (`FocoTotal.init(plataforma, regras)`). |
| `content/x.js` · `instagram.js` · `tiktok.js` · `youtube.js` · `facebook.js` | Regras por plataforma. |
| `popup/` | Painel HTML/CSS/JS puro, sem framework nem build; renderização lazy por aba e gravação parcial no storage. |
| `icons/` | PNGs 16/32/48/128 — quadrado obsidiana com anel de foco violeta neon. |
| `docs/` | Mapeamento de seletores, checklist, limitações, permissões, instalação. |

Não há service worker, backend, conta, sincronização ou reinjeção automática.

### Formato das regras

Cada chave de regra aceita qualquer combinação de:

- `css`: lista de seletores (ou função `({platform, pathname, href}) => [...]`
  para regras escopadas por rota) → viram `display: none !important` numa
  única `<style id="foco-total-style">`.
- `extraCss`: CSS de layout além de ocultar (string ou função por rota), ex.:
  travar a rolagem da home do Facebook ou centralizar o feed do X.
- `dynamic(root, hide, ctx)`: lógica condicional; marca elementos com
  `data-foco-total-hide`. `ctx` traz `one/all` com cache, `reason`
  (`init|state|route|mutation`) e `full`.
- `observe: false`: a regra dinâmica roda só em init/estado/rota, sem manter
  `MutationObserver` ativo.

### Ciclo de vida do motor

- Lê `enabled`, `siteEnabled` e as preferências da plataforma em
  `chrome.storage.local`; ignora mudanças de storage de outras plataformas.
- Mudança de estado reconstrói o CSS e faz varredura completa; desligar a
  extensão ou o site limpa estilo, marcas e observer.
- Mudança de rota SPA (`pushState`/`replaceState`/`popstate`) limpa as marcas
  dinâmicas e reavalia tudo no mesmo task (sites como YouTube reaproveitam o
  mesmo elemento entre páginas).
- Mutações são processadas por raízes adicionadas, compactando raízes
  aninhadas, via `requestAnimationFrame`.
- Contexto invalidado (extensão recarregada) desativa tudo sem lançar erro.
- Abas abertas antes de atualizar a extensão precisam de reload manual.

## Controles por plataforma

### X — 10 controles

- **Feed:** "Para você"; aba "Seguindo".
- **Menu lateral esquerdo:** menu esquerdo inteiro.
- **Ações flutuantes:** botões flutuantes (Grok/Chat).
- **Barra lateral direita:** barra lateral inteira; busca; notícias; tendências; sugestões de perfis; convite Premium.

### Instagram — 17 controles

- **Feed e recomendações:** feed inteiro (posts e anúncios); recomendações "Para você"; sugestões de perfis; stories.
- **Perfil, marca e rodapé:** balão de mensagens; perfil / trocar conta; links institucionais; logotipo.
- **Menu lateral:** Página inicial; Reels; Mensagens; Pesquisa; Notificações; Criar; Perfil; Mais; "Também da Meta".

### YouTube — 45 controles

- **Cabeçalho (topo da página):** cabeçalho inteiro; botão de menu (☰); barra de pesquisa; pesquisa por voz (microfone); botão Criar; sino de notificações; foto de perfil da conta.
- **Página inicial:** feed inicial; Redirecionar Início para "Inscrições".
- **Menu lateral (funciona nas duas versões: com nomes ou só ícones):** menu lateral inteiro; Início; link Inscrições; lista de canais inscritos (só no menu com nomes).
- **Menu lateral — Sua conta:** seção "Você" inteira; Seu canal; Histórico; Playlists; Assistir mais tarde; Vídeos curtidos; Seus vídeos; Downloads.
- **Explorar e descoberta:** Explorar / Em alta; mais do YouTube; histórico de denúncias; links institucionais (Sobre, Termos...).
- **Shorts:** Shorts (em qualquer lugar); prateleiras de Shorts na pesquisa; aba Shorts dos canais.
- **Pesquisa e recomendações:** mixes (playlists automáticas); produtos, ingressos e ofertas; sugestões extras na busca.
- **Página do vídeo — informações:** tudo abaixo do vídeo; botões (curtir, compartilhar, salvar); nome e foto do canal; descrição do vídeo.
- **Página do vídeo — barra lateral:** barra lateral inteira; recomendados; chat ao vivo; playlist; arrecadação (fundraiser).
- **Comentários:** comentários; fotos de perfil nos comentários.
- **Durante o vídeo:** cards clicáveis durante o vídeo.
- **Quando o vídeo termina:** cards de recomendação no fim do vídeo.
- **Comportamento do player:** Desligar reprodução automática do próximo vídeo.

### TikTok — 23 controles

- **Feed principal:** "Para você"; sugestões de contas.
- **Barra lateral:** barra lateral inteira; busca; Explorar; Seguindo; Amigos; LIVE; Mensagens; Atividade; Carregar; Perfil; Mais; links institucionais.
- **Cabeçalho:** cabeçalho.
- **Interações:** botões de interação; curtidas; comentários; salvos; compartilhamento.
- **Conteúdo do vídeo:** informações do criador; descrição do vídeo; música do vídeo.

### Facebook — 53 controles

- **Página inicial — Feed e publicação:** barra de postagem; feed Para você / Foryou e travar rolagem; stories; sugestões de grupos; elementos de carregamento.
- **Página inicial — Publicidade:** patrocinados (lateral e feed).
- **Cabeçalho e navegação:** ícone Página inicial; ícone Reels; ícone Amigos; ícone Grupos; ícone Marketplace; ícone Jogos; ícone Páginas; ícone de menu/aplicativos; ícone do Messenger; ícone de notificações; ícone do perfil/conta.
- **Página inicial — Menu lateral esquerdo:** todos os itens do menu lateral; Perfil; Meta AI; Amigos; Lembranças; Salvos; Grupos; Reels; Marketplace; Feeds; Eventos; Gerenciador de Anúncios; Aniversários; Jogar; Messenger; Messenger Kids; Converse com IAs; Páginas; Pedidos e pagamentos; Sua atividade de anúncios; Vídeo de jogos; botão Ver mais; botão Ver menos.
- **Página inicial — Controles adicionais:** busca do Facebook; botão flutuante do canto inferior direito.
- **Página inicial — Rodapé:** texto e links do rodapé.
- **Perfil do Facebook:** Pessoas que talvez você conheça; dados pessoais; Amigos do perfil; Fotos do perfil.
- **Abas do perfil:** aba Tudo; aba Sobre; aba Amigos; aba Fotos; aba Reels; aba Mais.


## Estratégias e pontos sensíveis por plataforma

- **X:** `data-testid` estáveis. Notícias: wrapper pai de `news_sidebar`
  (que virou rastreador de 1px em dez/2026).
- **Instagram:** classes ofuscadas; regras por href de rota, ARIA e
  heurísticas geométricas com guardas. `feedInteiro` oculta o **contêiner**
  do feed (lista + spinner/sentinela) só na rota `/`, para o indicador de
  carregamento sumir e o scroll infinito parar.
- **TikTok:** `data-e2e` + sufixo de componente em classe. Dois layouts
  convivem (home "anchoring/cinema" e o clássico em /following); interações
  usam `[class*="SectionActionBarContainer"] > :is(...-icon, :has(...-icon))`.
- **YouTube:** tags customizadas `ytd-*`, guia identificado por `href` (as
  seções "Explorar" e "Mais do YouTube" trocam de posição), autoplay lido em
  `.ytp-autonav-toggle-button[aria-checked]`.
- **Facebook:** classes ofuscadas; roles/landmarks (`navigation`, `main`,
  `complementary`, `tablist`), href e textos pt-BR/en com guardas
  dimensionais. `feedInteiro` oculta o contêiner "Posts do Feed" (inclui
  placeholders `[role=status]`, Reels e posts especiais) e trava a rolagem
  só na home. Itens do menu lateral só casam no menu principal, nunca em
  "Seus atalhos". Perfil: blocos (Pessoas que talvez você conheça, Dados
  pessoais, Amigos, Fotos) e abas (`[role=tablist]`) só em rotas de perfil;
  rotas globais (`/friends/`, `/groups/`, `/reels/`, `/marketplace/`,
  `/watch/`) são rejeitadas.

Detalhes, seletores e fragilidade de cada regra:
[docs/MAPEAMENTO_ELEMENTOS.md](docs/MAPEAMENTO_ELEMENTOS.md).

## Popup

- Tema obsidian neon: fundo `#08080b`, cartões `#111116`, acento violeta
  `#a970ff` (variáveis em `popup/popup.css`).
- Interruptor global, interruptor por site, abas por plataforma com grupos
  de controles e contador de regras ativas.
- Restauração por plataforma (no painel) e global (botão ao lado da
  engrenagem), com confirmação.
- Configurações: exportar/importar backup JSON (`BACKUP_VERSION = 1`, formato
  do arquivo, não versão da extensão).
- Detecta a aba ativa e abre o painel da plataforma correspondente.

## Armazenamento e migrações

- Tudo em `chrome.storage.local`, separado por plataforma (nunca `sync`).
- A chave antiga do Facebook `perfilSugestoesAmigosFotos` é migrada para os
  quatro controles de perfil; a agregada `acoesConta` é descartada.
- `navAmigos`/`navGrupos` do Facebook continuam no catálogo por
  compatibilidade, embora essas abas não existam mais na barra superior.

## Limitações conhecidas

- Sites mudam DOM e rótulos; regras falham de forma conservadora (não
  ocultam) quando o marcador some.
- Controles baseados em texto funcionam só em pt-BR/en (ver mapeamento).
- Posts patrocinados dentro do feed do Facebook: o rótulo é ofuscado; a regra
  é best-effort.
- Conteúdo pode piscar antes de existir no DOM.

Mais em [docs/LIMITACOES.md](docs/LIMITACOES.md).

## Histórico resumido

- `v1.0.0`: arquitetura MV3, motor compartilhado, X/Instagram/TikTok.
- `v1.0.1–v1.0.4`: YouTube e Facebook, controles de perfil, migrações,
  restauração por rede.
- `v1.0.5`: auditoria do motor, CSS por rota, contexto invalidado.
- `v1.0.6`: controles de conta do Facebook independentes.
- `v1.0.7`: reorganização da aba do YouTube.
- `v1.1.0` (descartada): Facebook remapeado do zero sem acesso à v1.0.7.
- `v1.1.1`: base v1.0.7 + reinspeção ao vivo das 5 redes — Instagram (spinner
  do feed), X (notícias), TikTok (interações, busca, cabeçalho, layout novo),
  YouTube (seções do guia trocadas, autoplay, Shorts/mixes), Facebook (abas e
  blocos do perfil, menu lateral vs. atalhos, aba Páginas); tema obsidian
  neon e ícone novo.
- `v1.1.2`: `feedInteiro` do Facebook oculta o contêiner inteiro do feed
  (sobravam posts especiais e placeholders de carregamento).

## QA e publicação

- Toda regra nova é validada ao vivo em sessão autenticada (contagem de
  matches + efeito visual). Rodadas em
  [docs/CHECKLIST_TESTES.md](docs/CHECKLIST_TESTES.md).
- O repositório guarda só código-fonte e documentação. O ZIP distribuível
  (`manifest.json`, `popup/`, `content/`, `icons/`) é gerado localmente em
  `dist/` (ignorado pelo Git) ou anexado às releases do GitHub.
