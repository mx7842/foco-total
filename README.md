# Foco Total

Extensão para Chrome e Brave (Manifest V3) que remove distrações das redes
sociais de forma seletiva. Cada item pode ser ligado ou desligado no painel,
sem conta, sem backend, sem telemetria e sem chamadas de rede.

**Versão atual: 1.1.2** · 148 controles em 5 redes

## Veja a extensão

As imagens abaixo são prévias públicas da interface, sem dados de uma conta
real:

![Painel do Foco Total para Facebook](docs/images/popup-facebook.svg)

![Facebook com o feed limpo pelo Foco Total](docs/images/facebook-clean-feed.svg)

## O que ela controla

- **Facebook:** barra de postagem, feed Para você/Foryou, rolagem do feed,
  stories, sugestões de grupos, placeholders de carregamento, patrocinados,
  ações da conta, ícones da navegação superior, menu lateral individual ou
  inteiro, busca, rodapé, botão flutuante e controles adicionais dentro dos
  perfis (sugestões, Amigos, Fotos, abas e controles individuais do cabeçalho).
- **X, Instagram, TikTok e YouTube:** controles específicos de feed,
  navegação, recomendações, vídeos, anúncios e elementos de interface.
- **Privacidade:** todas as configurações ficam em `chrome.storage.local`.

O popup oferece restauração por rede social no painel selecionado e restauração
global ao lado da engrenagem. O reset individual preserva as demais redes.

## Instalação

1. Baixe o código (**Code → Download ZIP** ou `git clone`) e extraia a pasta.
2. Abra `chrome://extensions` (ou `brave://extensions`).
3. Ative o **Modo do desenvolvedor**.
4. Clique em **Carregar sem compactação** e selecione a pasta extraída.
5. Abra o popup da extensão e escolha a plataforma e os controles.

Após atualizar os arquivos de uma instalação local, clique em **Recarregar**
na página de extensões e atualize a aba da rede social.

## Documentação

- [Instalação](docs/INSTALACAO.md)
- [Permissões](docs/PERMISSOES.md)
- [Mapeamento técnico dos seletores](docs/MAPEAMENTO_ELEMENTOS.md)
- [Limitações conhecidas](docs/LIMITACOES.md)
- [Checklist de testes](docs/CHECKLIST_TESTES.md)
- [Contexto e histórico de decisões](CONTEXTO.md)

## Estrutura

```
manifest.json      MV3, permissao storage
popup/             painel (HTML/CSS/JS puros, tema obsidian neon)
content/engine.js  motor: CSS injetado reversível + MutationObserver único
content/x.js       regras do X
content/instagram.js  regras do Instagram
content/tiktok.js  regras do TikTok (inventário via inspeção ao vivo)
content/youtube.js regras do YouTube (organização inspirada na Unhook)
content/facebook.js regras do Facebook (roles/aria e rotas confirmados ao vivo)
icons/             ícones originais
docs/              documentação técnica
```

## Novidades da versão 1.1.x

- Reinspeção ao vivo das 5 redes e correção de regras que os sites quebraram:
  Instagram (indicador de carregamento do feed), X (notícias), TikTok
  (interações e busca no layout novo), YouTube (seções do menu trocadas,
  autoplay, Shorts) e Facebook (feed inteiro, perfil, menu lateral).
- Facebook: "feed Para você" oculta o feed inteiro, incluindo posts especiais
  e indicadores de carregamento, e para o scroll infinito.
- Tema obsidian neon e ícone novo.

Inventário completo, arquitetura e histórico: [CONTEXTO.md](CONTEXTO.md).
