# Cenários sonoros — trilhas, vinheta e efeitos

Módulo 3 do curso (aula 9). Podcast não tem imagem: o som ambienta o
programa. Identidade sonora = vinheta + background + efeitos.

## Bibliotecas de música e efeitos

### Gratuitas (Creative Commons / direito livre)

| Fonte | O que tem | Uso no curso |
|---|---|---|
| YouTube Audio Library | Músicas por gênero | Background e vinheta |
| Audio Library (YouTube) | Músicas e playlists | Background e vinheta |
| NCS / No Copyright Sounds (YouTube) | Lançamentos por popularidade | Background e vinheta |
| Free Music Archive (freemusicarchive.org) | Músicas por gênero/playlist | Background e vinheta |
| incompetech (incompetech.com) | Músicas por categoria/humor, com ISRC | Background e vinheta |
| Freesound (freesound.org) | Efeitos, foley, transições (e alguma música) | Transições e sound effects |

### Pagas

| Fonte | Característica |
|---|---|
| Artlist | Assinatura mensal; qualidade de construção superior às gratuitas |
| Epidemic Sound | Assinatura; usado por empresas grandes (ex.: Netflix) |
| Audio Network | Assinatura; relativamente caro |
| PremiumBeat | Por faixa (ex.: US$ 59 por música); quanto mais caro, mais exclusivo |

**Regras:**

- **Sempre leia a descrição/termos da faixa antes de usar.** "Gratuito"
  e "Creative Commons" não dispensam a checagem — e a licença pode ter
  mudado.
- **Popularidade é um problema:** a música mais popular da biblioteca
  gratuita provavelmente já está no podcast de outra pessoa. Nas pagas,
  menos gente tem acesso — mais exclusividade.
- **Vinheta pede exclusividade; background, nem tanto.** A vinheta é a
  identidade do programa (abertura e encerramento). O background pode
  ser uma música pronta — se coincidir com outro podcast, não é grave.
  Mas se quiser exclusividade no background também, lembre: cada
  episódio pede um background novo (um por semana = 4 por mês), ou seja,
  muita produção.

## Criar a vinheta por recorte (método do curso)

A vinheta da Filmicom foi feita assim:

1. **Escolher a música** que combina com tema, público e formato
   (no exemplo, baixada do Artlist).
2. **Recortar um trecho** curto — vinheta é rápida e transitória, não
   a música inteira.
3. **Gravar a locução** falando o nome do podcast ("Podcast Filmicom"),
   em takes com variações de afinação e intensidade — as variações
   viram brincadeira na montagem.
4. **Tratar a locução:** no Audition, Essential Sound → tipo Diálogo →
   preset de EQ "On the Telephone" (efeito de rádio) + reverb
   (preset de auditório, quantidade ajustada) + equalizador paramétrico
   na track (corte de graves em ~355 Hz, para ficar só médio/agudo).
   Isolar a locução tratada numa track própria — se o EQ estivesse na
   track da locução 1, afetaria as outras locuções.
5. **Ducking na música:** Essential Sound → tipo Música → Ducking
   ativado, para a música baixar automaticamente quando entra a
   locução. Ajustar a quantidade de redução (no exemplo, de −18 dB
   para ~−4 dB) e a velocidade da transição até soar natural.
   Em outro software, o mesmo se faz à mão com um gate.
6. **A propaganda segue o mesmo procedimento:** música recortada +
   locução com EQ + ducking.

**Resumo do método:** recorta a música, grava a locução, trata, e faz
os dois conversarem (ducking). Experimente — a graça é fuçar e chegar
no resultado.

## Compor do zero com loops (LoopCloud)

Para criar a trilha do zero em vez de recortar:

1. **LoopCloud** (aplicativo gratuito, sons na nuvem, com pontos — começa
   com uma pontuação e pode comprar mais; pacotes ou arquivos avulsos).
   Alternativa no ecossistema Apple: GarageBand.
2. **Sessão no Audition:** File → New → Multitrack Session (do zero),
   Time Display em Bars and Beats (compassos), Edit Tempo com o BPM
   (ex.: 120) e metrônomo habilitado.
3. **Escolher os loops** por instrumento/gênero (ex.: bateria funk,
   teclado/Rhodes), ajustar **BPM** (ex.: de 72 para 120) e
   **tonalidade/pitch** (ex.: −1 semitom para Ré, +1 para Mi) **antes**
   de baixar.
4. **Regra de ouro: mesmo andamento e mesma tonalidade.** Um piano em
   Mi com uma guitarra em Sol bemol não combina. Ajuste tudo no
   LoopCloud, baixe o arquivo **processado** e arraste para o Audition
   (aceite a conversão de sample rate).
5. **Montar na timeline:** nomear as tracks (Bateria, Keyboard...),
   usar **Looping** (botão direito → Looping) e esticar o clip até o
   compasso desejado — o Audition repete o trecho no mesmo andamento.

**Dica:** favorite os sons no LoopCloud (coraçãozinho) para achar
depois; dá para pesquisar por instrumento, gênero, e baixar só um
arquivo de um pack quando a biblioteca permite.
