# Estudos no formato FADE-UFPE

Site de estudo para concursos, no formato das questões da banca FADE-UFPE. Funciona no celular e no computador e tem três matérias, cada uma em sua própria página e com progresso separado:

- **Conectivos** (`conectivos.html`): 14 tópicos e 70 questões
- **Teorias da motivação** (`motivacao.html`): 10 tópicos e 50 questões
- **Teorias da liderança** (`lideranca.html`): 10 tópicos e 50 questões

A página inicial (`index.html`) mostra as três matérias em cartões, com o progresso de cada uma e um atalho para continuar de onde parou. Dentro de cada matéria, um seletor no topo (no celular) ou na lateral (no computador) leva de uma matéria a outra e de volta à página inicial.

## Gamificação

O XP, o nível, a sequência de dias e as conquistas valem para as três matérias juntas:

- Acerto: +10 XP. Tentativa errada: +2 XP. Acertar ao refazer uma que errou: +5 XP. Cada questão vale XP uma vez; depois disso, refazer conta como treino.
- A cada 3 acertos seguidos: +5 XP. Meta do dia (10 questões): +20 XP. Modo prova: +15 XP e +3 por acerto.
- 12 níveis, de "Primeiros passos" a "Mestre FADE", e 14 conquistas, que aparecem na página inicial.
- As alternativas aparecem em ordem sorteada e mudam de ordem quando a questão é refeita, para o gabarito não ficar sempre na mesma letra. Há botões para refazer uma questão, um tópico inteiro ou só as que você errou.

## Em cada matéria

- Vídeo narrado de introdução na abertura da matéria
- Feed de questões inéditas (cinco por tópico), com as alternativas em ordem sorteada, cada uma com etiqueta de tipo (situação, conceito, afirmativas, exceção, lacuna, reescrita e outros)
- Busca por palavra, autor ou tópico, e filtros por tópico e por situação (sem resposta, acertei, errei)
- Questões respondidas no próprio feed, com gabarito e comentário de cada alternativa
- Tópicos com explicação curta, palavras-chave, exemplos e dicas de prova
- Pontos por acerto, painel de progresso e missões
- Modo prova com 10, 20 ou todas as questões sorteadas e nota no fim

As respostas ficam salvas apenas no navegador de quem usa o site.

## Como publicar no GitHub Pages

1. No repositório, abra **Settings → Pages**.
2. Em **Build and deployment**, escolha **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)` e clique em **Save**.

Depois de um ou dois minutos, o site fica disponível em `https://<seu-usuario>.github.io/conectivos-fade/`.

## Arquivos

- `index.html`: a página inicial, para escolher a matéria
- `conectivos.html`, `motivacao.html` e `lideranca.html`: uma página por matéria, cada uma com HTML, CSS e JavaScript no próprio arquivo
- `conectivos-intro.mp4`, `motivacao-intro.mp4` e `lideranca-intro.mp4`: os vídeos de introdução, com as imagens de capa `.jpg` de mesmo nome
