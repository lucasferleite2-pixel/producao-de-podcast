# Masterização e exportação — padrão de volume e MP3

Módulo 8 do curso (aulas 24–26).

## Por que masterizar

1. **Um padrão de volume para todos os episódios.** Episódio 1 alto
   e episódio 2 baixo é inaceitável.
2. **Adequar o volume às plataformas.** O padrão é o **LUFS**
   (Loudness Units Relative to Full Scale) — unidade que mede a
   intensidade como ouvimos (diferente do RMS, medido pelos
   equipamentos). A escala existe para acabar com a "guerra de
   volumes".

**Valores do curso:** Spotify **−14 LUFS**, Apple (iTunes) **−16 LUFS**,
YouTube mais alto que os dois. **Para podcast, uma média de −16 a
−14 LUFS já é suficiente** — um padrão só, para todos os episódios
(não é preciso uma master por plataforma).

**Atenção:** não adianta esmagar a dinâmica para "ser mais alto" —
as plataformas normalizam e comprimem por cima, e o resultado fica
pior que o de um áudio com dinâmica preservada. E os padrões LUFS
mudam com o tempo: confira os manuais atuais das plataformas.

## Procedimento (Audition)

1. **Mixdown da sessão:** Multitrack → Mixdown Session to New File →
   Entire Session. O arquivo abre em waveform; volte ao Multitrack e
   importe-o para uma nova track (ex.: "Podcast 11"). Mute ou esconda
   as tracks originais (Multitrack → Track Visibility → Hide Selected
   Tracks, ou Alt+H).
2. **Opção A — Match Loudness (automático):** Effects → Match Loudness
   (ou Clip → Match Clip Loudness), valor **−16** (ou −14). Ele lê os
   picos e ajusta. No exemplo, acrescentou +4,4 dB — o que também eleva
   os picos, com risco de clipar e distorcer.
3. **Opção B — manual (a do curso):** no Mixer, na Master Track, use
   o **Hard Limiter** (Amplitude and Compression → Hard Limiter):
   Boost ~**+3,5 dB** e amplitude máxima para segurar os picos.
   O limiter é uma compressão agressiva: eleva o volume e segura o
   pico. (A Master já traz um multiband compressor e um EQ
   paramétrico — desabilite-os para avaliar o som puro; se quiser um
   pouco mais de agudo, mantenha o EQ.)
4. **Medir:** Effects → Special → **Loudness Radar Meter**, alvo
   **−16**, EBU +18. Dê play e espere a leitura (não é instantânea).
   A média deve ficar em ~−16 (variações como −16,4/−16,6 são
   aceitáveis; trechos com música podem voltar para perto de −16).
   Se picos acenderem o aviso, baixe a amplitude máxima do limiter
   (no exemplo: de 6 dB para ~4 dB, depois teto em −0,3 dB e boost
   4,5 dB) e meça de novo.
5. Feito em todos os episódios com a mesma média, todos ficam no mesmo
   volume — e num volume adequado para as plataformas.

## Exportar em MP3

File → Export → Multitrack Mixdown → Entire Session:

- **Formato:** MP3.
- **Sample rate:** 44,1 kHz (o da sessão) e **bit depth 16 bits**.
  44,1 kHz é o padrão do áudio digital (o dobro dos 20 kHz que
  ouvimos); abaixo disso, perde qualidade.
- **Bitrate (Format Settings):** de 96 a 320 kbps — o curso recomenda
  **128 ou 192 kbps**. Na demonstração, 96, 128 e 192 soaram
  praticamente iguais (e com tamanho de arquivo parecido).

**Se a sua DAW não exporta MP3:**

- **LAME:** codificador MP3 que se associa ao software.
- **iTunes:** importe o WAV, vá em Preferências → Import Settings →
  MP3 Encoder, selecione o arquivo → File → Convert → Create MP3
  Version. *(O iTunes foi descontinuado; o procedimento hoje seria no
  app Música/Apple Music, com o mesmo princípio.)*
