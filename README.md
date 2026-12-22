# Zumo Player

![Versão](https://img.shields.io/badge/vers%C3%A3o-3.3-blue)
![Plataforma](https://img.shields.io/badge/plataforma-Android%20%7C%20Android%20TV-green)
![Atualização](https://img.shields.io/badge/atualiza%C3%A7%C3%A3o-1%20bot%C3%A3o-orange)

Player de listas **M3U** e **Xtream Codes** para Android e Android TV, rápido,
leve e feito para funcionar bem até em aparelhos fracos. O Zumo Player **não
traz nenhum conteúdo embutido**: ele reproduz a lista que o próprio usuário
adiciona, com os dados guardados somente no aparelho dele.

Este repositório é o **canal oficial de atualizações** do aplicativo. É daqui
que o app, com um único botão, verifica, baixa e instala a versão nova.

## Destaques

- **TV ao vivo, Filmes e Séries** organizados em seções separadas, sem misturar
- **Guia de programação** por canal e horário, com lembrete e voltar na programação
- **Tela inicial** com Continuar assistindo, Favoritos, Recentes e destaques da sua lista
- **Lupa de pesquisa em cada seção**, isolada: em Filmes só aparecem filmes,
  na TV só canais, em Séries só séries
- **Busca simplificada**: ignora acento, hífen e pontuação — `homem aranha`
  encontra *Homem-Aranha*, `acao` encontra *Ação*
- **Atualização com um botão**, sem link para colar: o endereço oficial vem
  embutido no app e a verificação é automática
- **Favoritos, Recentes e Continuar assistindo**, com posição salva
- **Séries com temporadas e episódios**, guia de programação (EPG XMLTV)
- **Privacidade de verdade**: listas, senhas e endereços criptografados no
  aparelho, sem backup em nuvem, sem rastreadores e sem anúncios
- **Conexão robusta**: nova tentativa automática em modo compatível e DNS
  reserva quando o DNS do aparelho bloqueia o servidor da lista
- **Feito para TV e celular**: navegação por controle remoto e toque,
  Picture-in-Picture e menu sempre acessível, inclusive em telas baixas

## Como atualizar

1. Abra o Zumo Player e vá em **Configurações** (engrenagem no menu)
2. Se houver versão nova, o botão mostra **"Atualizar para vX"**
3. Toque no botão e confirme a instalação quando o Android pedir

Pronto. Suas listas, favoritos e posições são mantidos. Antes de instalar, o
app confere se o arquivo é do mesmo aplicativo, se a versão é mais nova e se a
assinatura é a mesma da versão instalada. Qualquer arquivo diferente é
recusado e apagado.

## Privacidade e segurança

- Tudo o que você adiciona fica **exclusivamente no seu aparelho e no seu
  perfil**. Compartilhar o APK manda o aplicativo limpo, sem nenhum dado seu
- URLs de listas e senhas são guardadas **criptografadas** (AES/GCM com chave
  no Android Keystore do aparelho)
- Backup automático e transferência para outro aparelho ficam **desligados**
- Bloqueio de captura de tela e da prévia nos recentes, ligado por padrão
- Botão para **apagar todos os dados** do aparelho, voltando ao estado inicial
- Nenhum SDK de anúncios ou rastreamento

## Sobre este repositório

| Arquivo | Para que serve |
| --- | --- |
| `version.json` | Versão publicada e notas da atualização, consultado pelo app |
| `zuxo-player.apk.b64` | APK da versão atual, publicado em base64 |
| `README.md` | Esta página |

O repositório é público porque o aplicativo baixa a atualização sem login.
Aqui dentro vai somente o arquivo de versão e o APK do próprio app — nenhum
dado de usuário, nenhuma lista e nenhuma senha.

## Histórico de versões

- **v3.29** — Barra de navegação e destaque formatados na vertical.

- **v3.28** — App funciona na horizontal e na vertical no celular.

- **v3.27** — Foco do player corrigido: seta mostra controles e foca no pausar.

- **v3.26** — Voltar leva para a barra de navegação, sair com Voltar duplo e próximo episódio no player de série.

- **v3.25** — Seção de séries carrega rápido, sem carregamento infinito.

- **v3.24** — Novo layout: barra inferior, banner girando e botões de plataformas.

- **v3.23** — Auditoria parte 2: player mais leve, DNS com cache e limpeza.

- **v3.22** — Auditoria completa: reprodução sem timeout, desempenho e limpeza de código.

- **v3.21** — Buffer do canal ao vivo corrigido na causa, sem ciclo de carregamento.

- **v3.20** — Canal ao vivo religa sozinho se congelar ou chegar ao fim do trecho.

- **v3.19** — Player limpo: título em cima, controles no centro, ícones transparentes e barra vermelha.

- **v3.18** — Correção: app não fecha navegando e série abre temporadas e episódios.

- **v3.17** — Correções: teclado só no clique, série abre temporadas, botão Netflix menor com imagem, casamento aproximado e navegação entre categorias.

- **v3.16** — Netflix com teto de 12.369 por categoria, calculado da maior categoria do catálogo mais 10 mil.

- **v3.15** — Netflix sem teto baixo por categoria: traz todos os títulos da lista que estão no catálogo.

- **v3.14** — Lupa no canto superior direito da página Netflix para buscar por nome.

- **v3.13** — Página Netflix com abas Filmes • Séries no topo central, cada uma com suas categorias.

- **v3.12** — Correção do catálogo Netflix: o arquivo agora carrega de verdade e o cruzamento encontra os títulos.

- **v3.11** — Netflix instantâneo: cruzamento só de filmes e séries, títulos aparecendo na página conforme são encontrados e resultado reutilizado por 24 horas.

- **v3.10** — Cruzamento Netflix muito mais rápido: títulos agrupados no banco, nome já normalizado e processamento em paralelo.

- **v3.9** — Botão Netflix fixo e instantâneo na tela inicial, com resultado do cruzamento guardado para abrir na hora.

- **v3.8** — Correção de travamento e do botão Netflix: cruzamento em segundo plano, busca em lote e casamento de nomes mais forte.

- **v3.7** — Botão Netflix na tela inicial e correção da busca de atualização, que agora fura o cache do canal.

- **v3.6** — Botão Netflix na tela inicial: catálogo Netflix Brasil embutido cruzado com a lista do usuário, página por categorias só com o que ele já tem.

- **v3.5** — Hero em Filmes e Séries acompanhando o item focado, pôsteres maiores nas grades e fileiras e transição suave entre seções.

- **v3.4** — Repaginada moderna com a skill de designer: hero de destaque na tela inicial, cartões que crescem no foco do controle, menu lateral em vidro fosco simulado sem blur, seleção em pílula e design system com tokens de espaçamento e raio.

- **v3.3** — Temas, bloqueio ao abrir e aviso de nova versão
- **v3.2** — Legenda ajustável, busca no guia, multitelas, desempenho e acessibilidade
- **v3.1** — Início inteligente, busca por voz e player com fonte reserva
- **v3.0** — Perfis separados e PIN parental
- **v2.9** — Organização: categorias, lista por arquivo e backup criptografado
- **v2.8** — Correção da atualização na Fire TV
- **v2.7** — Controles do player refeitos para o controle remoto
- **v2.6** — Novo nome: Zumo Player
- **v2.5** — Vídeo em tela cheia de ponta a ponta, sem faixa preta
- **v2.4** — Correção do toque nos controles e modo imersivo
- **v2.3** — Player nível pro: memória de faixas, velocidade, canal anterior e download offline
- **v2.2** — Guia automático e casamento por nome do canal
- **v2.1** — Guia de programação completo, com lembrete e voltar na programação
- **v2.0** — Tela inicial nova: Continuar assistindo, Favoritos, Recentes e destaques
- **v1.9** — Correção do carregamento infinito ao pesquisar
- **v1.8** — Busca simplificada em todas as seções, sem hífen nem acento
- **v1.7** — DNS reserva automático quando o DNS do aparelho bloqueia a lista
- **v1.6** — Atualização só com um botão, sem link para colar
- **v1.5** — Correção do erro de rede ao adicionar lista, com modo compatível
- **v1.4** — Lupa de pesquisa isolada em cada seção
- **v1.3** — Engrenagem de Configurações fixa e sempre visível no menu
- **v1.2** — Privacidade reforçada: dados só no aparelho e APK limpo
- **v1.1** — Seção de atualização do app nas Configurações
- **v1.0** — Primeira versão: M3U, Xtream Codes, EPG, favoritos e séries

## Tecnologia

Kotlin, Jetpack Compose, Media3/ExoPlayer, Room, OkHttp, Coil e WorkManager.
Android 5.0 ou superior (minSdk 21), celular e TV.

## Aviso

O Zumo Player é apenas um reprodutor. Ele não fornece, hospeda nem indica
nenhum conteúdo, lista ou servidor. O usuário é responsável pelas listas que
adiciona e pelo uso que faz delas.

## Licença

Projeto pessoal. Todos os direitos reservados.
