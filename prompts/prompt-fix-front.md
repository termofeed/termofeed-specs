Prompt de Correção: Sobreposição da Aba de Emojis sobre o Ranking (termofeed-front)

Contexto do Problema

Na tela da sala (src/routes/RoomPage.tsx), o componente de ranking de emojis mais usados (src/components/RankingList.tsx) está tendo os seus últimos itens escondidos/tampados pela barra/aba fixa de seleção de emojis (src/components/EmojiPalette.tsx) na parte inferior da tela. Quando o usuário rola a página até o final, a barra de emojis sobrepõe o conteúdo final do ranking, impedindo a visualização completa da lista.

Prompt para o Agente / Desenvolvedor

Objetivo: Corrigir o layout da página da sala (RoomPage.tsx) e dos componentes RankingList.tsx e EmojiPalette.tsx no repositório termofeed-front para garantir que a lista de ranking de emojis possa ser rolada até o último item com total visibilidade, sem jamais ser sobreposta ou tampada pela aba/paleta de emojis na base da tela.

Requisitos Técnicos e de Layout:

Diagnóstico dos Arquivos Envolvidos:

Analise src/routes/RoomPage.tsx, src/components/RankingList.tsx, src/components/EmojiPalette.tsx e src/styles/theme.css (além de tailwind.config.js).

Verifique como o EmojiPalette está posicionado (ex.: fixed bottom-0, sticky bottom-0, ou dentro de um container flex/grid) e qual é a altura dinâmica ou fixa ocupada por ele (incluindo áreas seguras de dispositivos móveis como env(safe-area-inset-bottom) e eventuais barras de cooldown/status).

Solução de Espaçamento / Estrutura de Scroll (Escolha a abordagem mais limpa e responsiva):

Abordagem A (Flexbox Full-Height - Recomendada): Estruture o container principal da RoomPage com h-dvh (ou min-h-dvh / h-screen flex flex-col overflow-hidden), mantendo o cabeçalho no topo, a área central (Termômetro + Seletor de Janela + RankingList) como uma região rolável independente (flex-1 overflow-y-auto), e a EmojiPalette ancorada naturalmente no rodapé do flex container (shrink-0) sem position: fixed cobrindo o conteúdo. Adicione um pb-4 ou pb-6 ao final da área rolável para respiro visual.

Abordagem B (Compensação Dinâmica de Padding caso fixed seja mantido): Caso EmojiPalette precise permanecer com position: fixed bottom-0, meça sua altura real via ResizeObserver (ou ref) e aplique dinamicamente padding-bottom equivalente + margem extra de segurança (ex.: + 24px) no container principal/lista do RankingList, garantindo que ao rolar até o fim da janela (window ou container de scroll), o último item do ranking fique totalmente acima da borda superior da EmojiPalette.

Comportamento Esperado (Critérios de Aceite):

Em telas desktop e mobile (incluindo viewports menores, como 360x640 e 375x812, e com todos os 12 emojis ativos no ranking), o usuário deve conseguir rolar até o final do RankingList e visualizar o último item por completo, com um espaçamento confortável acima da EmojiPalette.

Quando o usuário estiver na visão de host (onde a EmojiPalette pode estar oculta ou substituída pelos controles de host / HostControlsSheet), o layout não deve apresentar espaços em branco excessivos ou quebras de scroll.

Mantenha o visual, temas, animações (FloatingEmojis) e testes existentes (src/test/components/EmojiPalette.test.tsx, etc.) funcionando sem regressões.

Entregáveis:

Altere os arquivos necessários (RoomPage.tsx, EmojiPalette.tsx e/ou RankingList.tsx).

Adicione ou atualize testes unitários/de componente garantindo que a estrutura de layout/classes de espaçamento impeça a sobreposição.

-----------------------------------------------------

- Centralize o emoji no meio da bunda do termômetro
- Veja por que há tantos erros nos outros diretórios se o local está funcionando normalmente com as atualizações ao rodar make up

-----------------------------------------------------

Prompt de Correção: Ranking desatualizado quando um participante se conecta (termofeed-back)

Comportamento observado: quando alguém se conecta, o ranking parece ser zerado.

Comportamento esperado (RF-020):

- A conexão de um participante não apaga reações.
- O servidor envia `summary.updated` quando reações saem das janelas de 30 s, 1 min ou 5 min, mesmo sem reação nova.
- Quem já estava e quem chegou veem o mesmo ranking na mesma janela.
- O limite de 1 mensagem a cada 2 segundos continua válido.

Entregáveis: correção no servidor e teste automático com relógio falso.
