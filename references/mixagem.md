# Mixagem — ducking, EQ e compressor

Módulo 7 do curso (aulas 22–23). Mixar = ajustar a relação de volume
entre todos os sons, retirar excesso de ruído e sujeira, aprimorar
timbres e tornar o todo um único arquivo com qualidade profissional.
Só se mixa depois da edição de ritmo pronta.

## 1. Ducking — a música abaixo da voz

Volte a música (que estava em −24 dB no trabalho de edição) para
0 dB e faça ela obedecer à voz:

**No Audition (Essential Sound):**

1. Marque a track de música como **Música** e as tracks de voz como
   **Diálogo** (o ducking precisa saber em relação a quê ele abre e
   fecha).
2. Em Música → **Ducking**: ele lê a faixa inteira e cria a automação —
   quando há fala, a música abaixa; nos respiros, ela sobe.
3. Parâmetros (valores do curso):
   - **Sensibilidade:** ~**6** (padrão) funciona bem. Em low, ele não
     percebe os transientes e não automatiza; em high, fica sensível
     demais.
   - **Duck amount (redução):** quantos dB a música cai sob a fala
     (no exemplo da vinheta, de −18 dB para ~−4 dB; na mixagem,
     −24 dB ou −22 dB foram testados).
   - **Fades:** **800 ms** soou bem — a transição fica suave. Em fast,
     a modulação fica rápida demais; deixe mais para o lado do slow
     para a música só subir nos respiros.
4. Para ajustar à mão depois: ative "Generate Clip Changes" (via
   Monitor Clip Changes) e edite a automação ponto a ponto.

**Em outra DAW:** o mesmo princípio com um **gate** (portão que abre e
fecha conforme o som): teve diálogo, o portão fecha (a música cai);
silêncio, o portão abre (a música sobe). Diga ao gate que a música
diminui em relação ao diálogo — o procedimento é o mesmo.

## 2. EQ corretivo — voz por voz

Sole uma track de voz de cada vez (loop num trecho) e trabalhe no
mixer com o **equalizador paramétrico**:

1. **High-pass filter em ~100 Hz** — corta o grave que não é voz
   (caminhão, carro, ar-condicionado). Abaixo de 100 Hz não há
   presença de voz.
2. **Low-pass filter em ~12 kHz** (14 kHz na segunda voz) — corta o
   agudo que não é voz.
3. **Presença em 4 kHz** — puxe um pouco para dar presença/agudo à voz.
   Cuidado com sibilância em S: se ficar soprado, volte um pouco.
4. **Corte em ~500 Hz** — região anasalada, geralmente não serve para
   a voz.
5. **Grave em ~200 Hz** — só se quiser timbre de locução; com
   moderação (o curso testou e descartou por não soar legal naquela
   voz).

**Regras:**

- Ligue e desligue o plugin enquanto ouve: se a alteração prejudica
  a voz, desfaça.
- Copie o EQ de uma voz para a outra (Alt+arrastar) e **reajuste**:
  cada voz é diferente (ex.: uma tem mais grave que a outra — corte
  mais grave nela para aproximar os timbres). Aproveite ao menos os
  cortes de grave e agudo.
- O EQ corretivo tira o que atrapalha; o timbre se ajusta por voz.

## 3. Compressor / Dynamics — nivelar a dinâmica

No diálogo de podcast, os transientes podem ficar próximos em volume
— diferente da música, onde a dinâmica é expressão. Procedimento
(Dynamics Processing, só o compressor habilitado):

- **Threshold ~−12 dB** (no exemplo: picos em −9/−6 dB sem compressão;
  threshold em −12 dB segura os picos).
- **Ratio 2–3** (o curso testou 2, depois 3 com o makeup).
- **Makeup gain +2 a +3 dB** — eleva as partes baixas depois de
  segurar as altas. Cuidado: makeup alto demais eleva também o
  vazamento da outra voz.
- **Attack e release:** ataque rápido (1 ms) age logo que o som passa
  o threshold; ataque mais lento (7,5 ms) deixa passar o transiente.
  Release = quanto tempo o compressor continua atuando. Ajuste ao
  ouvido, trecho a trecho.
- **Multiband compressor:** quando só uma faixa de frequência sobra
  (ex.: muito grave que o EQ não controlou) — comprime só aquela
  banda. Há preset broadcast como ponto de partida, mas o curso
  prefere ajustar do zero.
- **Critério:** ouça trechos de dinâmica alta e baixa; os níveis
  (meter) devem ficar próximos. Se uma voz já tem dinâmica boa, o
  compressor quase não atua — deixe assim.

**Ajuste fino entre vozes:** depois do compressor, se uma voz ficou
mais alta que a outra, tire ~1,5 dB no fader dela. As vozes têm que
soar próximas.

## 4. SFX e música na mixagem

- **Sound Effects (vinheta, efeitos):** o template traz Dynamics
  Processing — ele segura os picos (no exemplo, ~3–5 dB de atenuação)
  sem makeup gain. Se o efeito já veio mixado/equalizado, o EQ do
  template (que ressalta agudos) pode ser removido — não faz sentido
  ressaltar o que já está pronto.
- **Música:** o template traz um limiter. Se ele não está atuando,
  remova para não sobrecarregar o software; se a música vier muito
  alta, deixe-o como teto.

**Fim da mixagem:** volumes e timbres em harmonia, todas as tracks
soando bem juntas — aí se parte para a masterização.
