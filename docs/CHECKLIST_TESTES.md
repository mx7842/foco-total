# Checklist de testes — Foco Total v1.0.7

Status: ✅ passou · ⚠️ limitação/validação manual · ❌ falhou

## Verificações automatizadas

- ✅ `node --check` em todos os scripts de `content/` e `popup/`.
- ✅ `git diff --check` sem erros de whitespace.
- ✅ Manifesto válido; versão `1.0.7`; todos os arquivos de content scripts,
  ícones e páginas referenciados existem.
- ✅ IDs do popup são únicos e todas as chaves catalogadas possuem regra.
- ✅ O catálogo não expõe a chave legada
  `perfilSugestoesAmigosFotos`.
- ✅ O ZIP contém `manifest.json`, `popup/`, `content/` e `icons/`, e o
  manifesto interno também informa `1.0.7`.
- ✅ O branch mantém somente `foco-total-v1.0.7.zip`; pacotes anteriores ficam
  no histórico/release.

## Popup, armazenamento e restauração

- ✅ O reset da rede selecionada limpa somente suas regras e preserva as outras
  redes e o estado global.
- ✅ O reset global, ao lado da engrenagem, limpa todas as redes e o estado
  global.
- ✅ A migração da chave `perfilSugestoesAmigosFotos` inicializa os quatro
  controles de perfil sem sobrescrever valores novos já existentes.
- ✅ Novos backups não exportam a chave legada; backups antigos podem ser
  importados e convertidos.
- ✅ A chave antiga `acoesConta` é removida ao carregar configurações e não é
  convertida para os quatro controles individuais.
- ⚠️ A confirmação visual final do popup depende de abrir a interface da
  extensão no Chrome; páginas `chrome://` não são controláveis pelo debugger.

## Motor compartilhado

- ✅ Alternar extensão ou site remove imediatamente estilo, atributos,
  observer e tarefas pendentes.
- ✅ Reativar faz varredura completa e reconecta somente o observer necessário.
- ✅ Contexto invalidado após reload é tratado sem erro e sem marcas órfãs.
- ✅ Mudanças em `chrome.storage.onChanged` aplicam toggles sem reload da aba.
- ✅ Existe um único observer; mutações incrementais processam raízes
  compactadas em vez de varrer a página inteira.
- ✅ Regras e CSS dependentes de rota são reconstruídos em navegação SPA.

## Facebook — matriz de rotas

- ✅ Perfil principal e subrotas reconhecidas: raiz do usuário, `reels`,
  `photos`, `friends`, `about` e `posts`.
- ✅ Rotas globais rejeitadas: `/friends/`, `/groups/`, `/reels/`,
  `/marketplace/` e `/watch/`.
- ✅ Os quatro blocos do perfil usam controles independentes: sugestões, dados
  pessoais, Amigos e Fotos.
- ✅ `perfilAbaAmigos` permanece separado do card Amigos.
- ✅ `feedInteiro` só aplica bloqueio de rolagem na home.
- ✅ `patrocinados` só oculta a lateral na home; o detector de patrocinados do
  feed continua dinâmico.
- ✅ Menu, Messenger, notificações e perfil/conta do cabeçalho são ocultados
  individualmente; com todos desligados, nenhum deles desaparece.
- ✅ Guardas semânticas e dimensionais impedem capturar `main`, `[role="main"]`
  ou o contêiner geral do perfil.
- ⚠️ A estrutura do Facebook é dinâmica; o smoke visual deve ser repetido em
  uma sessão autenticada após recarregar a extensão e a aba.

## Outras plataformas

- ✅ X, Instagram, TikTok e YouTube continuam declarados no manifesto e no
  catálogo, sem alteração de chaves ou permissões.
- ✅ Não foram encontrados arquivos de código/documentação mortos; os únicos
  artefatos removidos foram ZIPs históricos substituídos pelo pacote atual.
- ⚠️ Controles best-effort do YouTube para arrecadação e comentários de fotos
  continuam dependentes de conteúdo que nem sempre está disponível para teste.

## Organização do YouTube — v1.0.7

- ✅ O catálogo segue a jornada: cabeçalho, página inicial, menus, exploração,
  Shorts, pesquisa, informações do vídeo, barra lateral, comentários, cards
  durante o vídeo, cards finais e comportamento do player.
- ✅ Todas as chaves do YouTube foram preservadas exatamente uma vez.
- ✅ As regras em `content/youtube.js`, o motor, o armazenamento e as outras
  plataformas não foram alterados.
- ⚠️ A confirmação visual final da rolagem e dos toggles depende de abrir o
  popup no Chrome; a página `chrome://extensions` não é controlável pelo
  debugger.

## Release

- ✅ Versão `1.0.7` alinhada em manifesto, popup, motor, README e docs.
- ✅ Commit, tag `v1.0.7`, release e ZIP publicados no GitHub.
- ✅ Notas da release descrevem plataformas, resets, correções, privacidade,
  permissões, limitações, instalação e validações.

## Rodada 17 — reinspeção completa + correções (2026-12-05)

Feedback do usuário: spinner do Instagram visível com feed oculto; pedido de
reinspeção das 4 redes, paleta obsidian neon e ícone novo.

- 🐛✅ **Instagram `feedInteiro`**: causa confirmada ao vivo (spinner em
  irmão da lista). Contêiner do feed oculto: spinner sumiu e 0 requisições
  de feed em 5s.
- ✅ Instagram: rail (10 links), `sugestoes`, `painelPerfil`, `rodape`,
  `stories`, `balaoMensagens`, `paraVoce` revalidados (UI em inglês).
- 🐛✅ **X `noticias`**: seletor antigo casava só div de 1px; novo cobre o
  bloco (364px). Demais regras do X com 1 match cada.
- 🐛✅ **TikTok**: 4 botões de interação e `busca` estavam sem efeito;
  novos seletores com 1 match (home) e 2 (/following).
- 🐛✅ **YouTube**: Explorar/Mais do YouTube trocados → corrigido por href;
  autoplay desligou ao vivo (true → false em 100ms; estado restaurado).
- ✅ Motor: limpeza de marcas por rota; storage ignora mudanças de outras
  plataformas.
- ⏳ Smoke manual com a extensão instalada (seletores validados direto no DOM da sessão autenticada).

## Rodada 18 — Facebook da v1.0.7 (2026-12-05)

Usuário enviou a v1.0.7 (versão com Facebook). Base do build passou a ser
ela; correções de IG/X/TikTok/YouTube/visual da rodada 17 reaplicadas.

- ✅ Home: barraPostagem, feedInteiro (+ trava de rolagem), stories,
  carregamentoFeed, patrocinados (lateral), busca, botão flutuante,
  rodapé, conta (4), navHome/Reels/Marketplace/Jogos — 1 match cada.
- ✅ Menu lateral com "Ver mais" expandido: 21 itens com 1 match cada.
- 🐛✅ `menuJogar` casava 3 itens (Jogar, Vídeo de jogos, atalho pessoal).
- 🐛✅ Perfil: 6 abas e blocos Dados pessoais/Amigos/Fotos não eram
  encontrados; corrigidos e revalidados ao vivo.
- ⏳ Não visíveis na sessão: sugestões de grupos, posts patrocinados no
  feed, "Pessoas que talvez você conheça" — regras mantidas sem alteração.

## Rodada 19 — feed do Facebook incompleto (2026-12-05)

Feedback do usuário: com "feed Para você" ativo, ainda sobravam posts e
indicadores de carregamento.

- 🐛 Causa (ao vivo): `feedInteiro` ocultava post a post só quem tinha o
  menu "Ações para este post"; placeholders `[role=status]`, carrossel de
  Reels e posts especiais (aniversário) escapavam.
- ✅ Correção: CSS no contêiner "Posts do Feed" (só na rota `/`). Ao vivo:
  19/19 posts e todos os placeholders dentro dele; com ele oculto, 0
  requisições de feed em 5s. Seletor exclui stories e composer.
- ✅ `carregamentoFeed` agora também cobre `[role=status]`.
