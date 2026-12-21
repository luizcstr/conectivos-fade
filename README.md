# Estudos no formato FADE-UFPE

Site de estudo para concursos, no formato das questões da banca FADE-UFPE. Funciona no celular e no computador e tem quatro matérias, cada uma em sua própria página e com progresso separado:

- **Conectivos** (`conectivos.html`): 14 tópicos e 70 questões
- **Teorias da motivação** (`motivacao.html`): 10 tópicos e 50 questões
- **Teorias da liderança** (`lideranca.html`): 10 tópicos e 50 questões
- **Discursiva de redação oficial** (`discursiva.html`): 11 tópicos, 55 questões e um treino de redação com 6 propostas

A página inicial (`index.html`) mostra as três matérias em cartões, com o progresso de cada uma e um atalho para continuar de onde parou. Dentro de cada matéria, um seletor no topo (no celular) ou na lateral (no computador) leva de uma matéria a outra e de volta à página inicial.

## Treino da discursiva

A página da discursiva tem um treino de redação no formato da prova discursiva de Assistente em Administração do edital da UFPE de 2026 (texto da esfera administrativa, de 15 a 20 linhas, a partir de textos de referência):

- Seis propostas com situação, textos de referência fictícios e instruções.
- Folha com contador de linhas e cronômetro; o rascunho fica salvo no navegador.
- Verificação automática do que dá para conferir: tamanho, cópia dos textos de referência, identificação do signatário, partes do padrão ofício, local e data, endereçamento, vocativo, fecho e expressões fora do Manual de Redação da Presidência da República.
- Autoavaliação pelos cinco critérios do edital (AT, GT, LA, CL, AL), com nota estimada, e modelo de resposta comentado.

## Gamificação

O XP, o nível, a sequência de dias e as conquistas valem para as três matérias juntas:

- Acerto: +10 XP. Tentativa errada: +2 XP. Acertar ao refazer uma que errou: +5 XP. Cada questão vale XP uma vez; depois disso, refazer conta como treino.
- A cada 3 acertos seguidos: +5 XP. Meta do dia (10 questões): +20 XP. Modo prova: +15 XP e +3 por acerto.
- 12 níveis, de "Primeiros passos" a "Mestre FADE", e 16 conquistas, que aparecem na página inicial.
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
- `conectivos.html`, `motivacao.html`, `lideranca.html` e `discursiva.html`: uma página por matéria, cada uma com HTML, CSS e JavaScript no próprio arquivo
- `conectivos-intro.mp4`, `motivacao-intro.mp4`, `lideranca-intro.mp4` e `discursiva-intro.mp4`: os vídeos de introdução, com as imagens de capa `.jpg` de mesmo nome
