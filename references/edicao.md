# Edição — limpar, isolar vozes e dar ritmo

Módulo 6 do curso (aulas 20–21). Demonstrado no Adobe Audition CC 2018,
no podcast real da Filmicom (episódio 11). Tudo adaptável a outra DAW.

## Por que editar

1. Ajustar a gravação ao formato (escaleta: duração, quadros, vinhetas).
2. Cortar pausas longas que tornam a escuta cansativa.
3. Retirar excesso de ruído.
4. Eliminar erros de fala e conteúdos inapropriados (ex.: palavrão —
   corta o trecho ou cobre com um "pi").
5. Soar profissional, equiparado aos podcasts de destaque.

## Setup da sessão

- **Template de podcast** (File → New → Multitrack Session → Podcast):
  tracks **Host** (apresentador), **Entrevistado**, **Sound Effects**
  (efeitos, vinhetas, propagandas) e **Música** (background), todas
  encaminhadas para a **Master**. Sample rate e bit depth do template
  são suficientes para podcast (o arquivo final é MP3, leve).
- **Desabilite o speech volume** (nivelador) das tracks de voz: ele
  eleva respirações e ruídos baixos e engana o ouvido — você corta o
  que não precisava cortar. Deixe o compressor para a mixagem. Limiter
  e EQ nas tracks de SFX/música podem ficar (não atrapalham na edição).
- **Markers:** o template traz markers (ex.: introdução) — delete os
  que não servem (botão direito → Delete Marker) e crie os seus com M
  (ex.: "vinheta") para marcar onde entra cada elemento.
- **Importar:** File → Import → File (ou Cmd/Ctrl+I). No exemplo, os
  áudios vieram de um gravador portátil (cartão SD → logger no
  computador): o arquivo estéreo tem L = host e R = entrevistado —
  arraste cada lado para a sua track (dois cliques no arquivo para
  ouvir e identificar; aceite a conversão de sample rate).

## Limpeza — isolar as vozes

O problema: dois microfones no mesmo ambiente — a voz de um **vaza**
no microfone do outro, sujando a fonte principal. O procedimento:

1. **Ouça tudo** procurando erros de fala, palavras repetidas,
   respirações e sons de saliva muito evidentes.
2. **Apague o vazamento com Delete simples, sem mover regiões.**
   Selecione o trecho que é só vazamento na track de quem não está
   falando e delete. **Não mova nada** — as regiões têm que continuar
   na mesma posição, ou as vozes saem de sync.
3. **Fades:** depois de separar as regiões, faça fade in / fade out
   para suavizar as transições (modele a curva com o mouse — mais
   agressivo ou mais suave, caso a caso).
4. **Regra de ouro do sync:** nunca use funções que deslocam regiões
   de uma track só. O que move, move todas as tracks juntas.

## Ripple delete — quando usar e quando não usar

- **Só quando o erro é comum a todas as tracks:** selecione o trecho
  nas tracks, botão direito → Ripple Delete → Time Selection in All
  Tracks (ou Cmd/Ctrl+Shift+Delete). Ele apaga e aproxima o áudio da
  frente — e como todas as tracks movem juntas, o sync se mantém.
- **Nunca em track isolada:** ripple numa track só traz o áudio dela
  para perto e tira tudo de sync.
- **Atalhos úteis:** T = seleção de tempo; V = seleção/mover; Cmd/Ctrl+K
  = cortar no cursor; botão direito no Play → "Return Playhead to Start
  Position on Stop" para ouvir sempre do cursor.

## Cortar erros e ajustar o ritmo

- **Erro de fala:** volte um pouco antes do erro, corte a partir dali
  e emende — o ponto de corte certo se acha pelo desenho da onda e
  pelo ouvido. Se o crossfade automático não funcionar, faça fade in /
  fade out à mão.
- **Palavra repetida:** corte a repetição; se ficar colado demais,
  deixe um espacinho ou um crossfade.
- **Respiração/saliva forte:** selecione e delete, depois fade in/out
  entre as regiões.
- **Critério:** repetições que fazem parte do momento ("eu acho") podem
  ficar, para soar natural. Tire o que torna a escuta cansativa.

## Bounce e agrupamento

Depois da limpeza, as tracks ficam picotadas. Antes da edição de ritmo:

1. **Bounce por track** (Multitrack → Bounce to New Track → Selected
   Track): junta os pedacinhos num arquivo só por voz. Renomeie
   (Host_Ivo Duran, Interview_Ayrton Junior).
2. **Agrupar as vozes** (selecione as duas → Cmd/Ctrl+G): tudo que
   fizer numa acontece na outra — segurança contra tirar de sync.
3. Exclua as tracks originais picotadas.

## Edição de ritmo com a música

1. **Importe a música de background** para a track de Música (ex.:
   Artlist). Para esticá-la até a duração do episódio, use o
   **Remix do Essential Sound** (Properties ou Essential Sound →
   Música → Duração → Remix): ele analisa o áudio e recria a música
   na duração que você pedir (ex.: 90 min) — ou use Looping (botão
   direito → Looping) e estique o clip.
2. **Volume de trabalho da música: −24 dB** (mixer ou botão de volume
   da track) — baixa o suficiente para não atrapalhar a escuta das
   falas. O volume final se ajusta na mixagem.
3. **Fechar os espaços nas vozes sem cortar a música:** com as vozes
   agrupadas, selecione o espaço e use botão direito → Ripple Delete
   → **Time Selection in Selected Clips** — ele aproxima só os clips
   selecionados (as vozes), e a música continua inteira. Se usasse o
   ripple comum, cortaria a música também e criaria um salto.
4. **Vinhetas e SFX:** importe a vinheta pronta para a track Sound
   Effects e desloque as tracks de fala/música para frente, para a
   vinheta abrir o programa. Deixe respiros onde a música deve crescer
   (ex.: antes da entrevista começar) — o crescimento em si se faz na
   mixagem.
5. **Looping de trecho de música:** se quiser repetir só um trecho
   (ex.: na introdução), faça bounce só dele (botão direito → Bounce
   to New Track → Selected Clips Only — senão o bounce inclui o áudio
   da frente), ative Looping e estique até o ponto desejado, achando
   o ponto de corte pelo desenho da onda. Suba o trecho de volta para
   a track de Música com Shift (não tira do sync) e, se preciso, um
   crossfade mínimo na transição.
6. **Vinheta de encerramento:** a mesma da abertura, no fim da
   timeline; fade out na música de background para ela cair aos poucos.

**Ordem de montagem:** vinheta de abertura → apresentação (com a música
crescendo) → entrevista em blocos → propaganda → encerramento com
vinheta. Ao fim da edição de ritmo, faça um **novo bounce** das tracks
— a edição gerou novos pedaços — e vá para a mixagem.
