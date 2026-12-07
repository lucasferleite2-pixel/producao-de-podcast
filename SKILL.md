---
name: producao-de-podcast
description: Use when creating a podcast from scratch or improving one: define theme and target audience, set format and duration with a rundown (escaleta), build sound identity (jingles, background music, sound effects), choose microphone, interface or portable recorder, acoustic treatment and DAW, record in person or remotely (multitrack), edit, mix (ducking, EQ, compressor), master to LUFS loudness, tag ID3 metadata, and publish via RSS feed to Spotify and Apple Podcasts.
---

# Produção de Podcast — gravação, edição e publicação

Método completo para tirar um podcast do zero e colocá-lo no ar: concepção,
formato, identidade sonora, equipamentos, gravação, edição, mixagem,
masterização e distribuição. Demonstrado no podcast real da Filmicom, com
procedimentos passo a passo no Adobe Audition CC 2018 — tudo adaptável a
qualquer DAW (Pro Tools, GarageBand, Reaper, Audacity).

## Overview

**Um podcast é só áudio — a qualidade do som é o produto.**

Não há vídeo para compensar um áudio ruim. Por isso o método é uma cadeia:
**planejar antes de gravar** (tema, público, formato, escaleta),
**gravar multicanal** (uma voz por pista, com headroom),
**editar para o formato** (limpar erros e vazamentos sem tirar nada de sync),
**mixar para a harmonia** (vozes, música e efeitos em equilíbrio),
**masterizar para o padrão** (um volume por episódio, em LUFS) e
**distribuir via RSS** (o feed é o que as plataformas leem — nunca se
escreve descrição dentro do Spotify ou da Apple).

**Fonte:** curso "Podcast — Gravação, Edição e Publicação" (Ayrton Júnior,
produtor musical e sound designer), a partir das transcrições das 33 aulas
(53.507 palavras, lidas integralmente). Procedimentos detalhados estão em
`references/`.

**Princípio central: o formato manda, o som obedece.** Duração, frequência
de publicação e quadros são decididos antes de qualquer gravação, na
escaleta. A entrevista passa do tempo previsto de propósito — na edição
corta-se o excesso, e é mais fácil cortar do que inventar tempo que não
existe. E nada de gravar tudo numa pista só: sem multicanal não há edição.

## Fluxo

1. **Conceber** — tema que você domina + público-alvo específico (ajusta
   linguagem, convidados e formato). Sem tema e público, não há audiência.
   Ver `references/concepcao-e-formato.md`.
2. **Formatar** — duração e frequência adequadas ao tema e ao público, dia
   e hora fixos, escaleta com vinheta, apresentação, entrevista em blocos,
   BG, mídias sociais, propaganda, avisos e encerramento. Ver
   `references/concepcao-e-formato.md`.
3. **Criar a identidade sonora** — vinheta (recorte de música + locução),
   background e efeitos. Bibliotecas gratuitas ou pagas, sempre conferindo
   a licença; vinheta pede exclusividade. Ver
   `references/cenarios-sonoros.md`.
4. **Preparar a entrevista** — pesquisa (Google, redes sociais, release),
   roteiro (release + pauta ordenada + links) e pré-entrevista (conversar
   antes, deixar o convidado à vontade, ajustar a pauta, testar o áudio).
   Ver `references/entrevista.md`.
5. **Montar o setup e gravar** — microfone (dinâmico recomendado p/ podcast,
   cardioide), placa/gravador multicanal, tratamento acústico mínimo,
   DAW, posicionamento (~1 palmo, pop filter, headroom). Remoto: Skype,
   Discord + bot, sempre com redundância local. Ver
   `references/gravacao-equipamentos.md`.
6. **Editar** — template de podcast, isolar as vozes apagando o vazamento
   sem mover regiões (manter sync), ripple delete só no erro comum a
   todas as tracks, edição de ritmo com a música de fundo, vinheta de
   abertura e encerramento. Ver `references/edicao.md`.
7. **Mixar** — ducking automático (ou gate), EQ corretivo por voz
   (high-pass ~100 Hz, low-pass 12 kHz, presença em 4 kHz) e compressor
   (threshold ~−12 dB, ratio 2–3, makeup gain). Ver
   `references/mixagem.md`.
8. **Masterizar e exportar** — mixdown da sessão, Match Loudness ou
   Hard Limiter até a média de −16 LUFS (−14 a −16), exportar MP3
   44,1 kHz / 16 bits / 128–192 kbps. Ver
   `references/masterizacao-e-exportacao.md`.
9. **Distribuir** — ID3 tagging (título, artista, álbum, data, capa),
   media hosting (SoundCloud, Libsyn, Blubrry), RSS feed, validar no
   Podbase, submeter ao Spotify for Podcasters e ao Apple Podcasts
   (capa 2000×2000). Ver `references/distribuicao.md`.

## Tabela rápida de decisão

| Situação | O que fazer | Referência |
|---|---|---|
| Começar um podcast do zero | 5 passos: tema/público → formato → logomarca → equipamentos → hospedagem | `concepcao-e-formato.md` |
| Definir duração e frequência | Pelo tema e pelo público; dia e hora fixos; escaleta com tempos | `concepcao-e-formato.md` |
| Escolher trilha e efeitos | Gratuitas (YouTube Audio Library, Freesound) ou pagas (Artlist, Epidemic); conferir a licença | `cenarios-sonoros.md` |
| Criar a vinheta | Recorte de música + locução com EQ e ducking; ou loops no LoopCloud (mesmo BPM e tonalidade) | `cenarios-sonoros.md` |
| Preparar uma entrevista | Pesquisa → roteiro (release + pauta + links) → pré-entrevista | `entrevista.md` |
| Escolher microfone | Dinâmico (Shure SM57) p/ podcast; condensador (Rode NT1-A) só em ambiente controlado; cardioide | `gravacao-equipamentos.md` |
| Escolher captação | Gravador portátil (Zoom H4n/H6, Tascam) pela versatilidade; placa p/ muitos canais; mesa só se gravar multicanal de verdade | `gravacao-equipamentos.md` |
| Gravar à distância | Skype (gravação + importação) ou Discord + bot (multitrack); pedir redundância local ao convidado | `gravacao-equipamentos.md` |
| Editar o material | Template de podcast; apagar vazamento sem mover regiões; ripple delete só no erro comum | `edicao.md` |
| Dar ritmo à edição | Bounce das vozes limpas, agrupar, música de fundo em −24 dB, Time Selection in Selected Clips | `edicao.md` |
| Música competindo com a voz | Ducking automático (sensibilidade ~6, fades 800 ms) ou gate | `mixagem.md` |
| Voz com ruído grave/agudo | EQ corretivo: high-pass ~100 Hz, low-pass 12 kHz, presença em 4 kHz | `mixagem.md` |
| Volumes desiguais entre falas | Compressor (threshold ~−12 dB, ratio 2–3, makeup gain); fader ±1,5 dB | `mixagem.md` |
| Padronizar o volume | Match Loudness ou Hard Limiter até média de −16 LUFS (−14 a −16) | `masterizacao-e-exportacao.md` |
| Exportar o episódio | MP3, 44,1 kHz, 16 bits, 128–192 kbps (ou LAME / iTunes) | `masterizacao-e-exportacao.md` |
| Publicar | ID3 → hosting (SoundCloud/Libsyn/Blubrry) → RSS → validar no Podbase → Spotify e Apple | `distribuicao.md` |

## Regras duras

1. **Nunca gravar sem tema e público-alvo definidos.** Sem isso o podcast
   não tem direcionamento nem audiência.
2. **Nunca gravar todas as vozes numa pista só.** Sem multicanal não há
   como isolar vozes, corrigir volume por pessoa ou tirar vazamento.
   Antes de comprar mesa ou placa, confirme no manual se ela grava
   multicanal — muitas mesas gravam só em estéreo.
3. **Nunca usar ripple delete numa track só.** Tirar região de uma pista
   e não das outras quebra o sync. Ripple delete só quando o erro é comum
   a todas as tracks; vazamento se apaga com Delete simples, sem mover
   regiões.
4. **Nunca deixar o speech volume (nivelador) ativo na edição.** Ele
   eleva respirações e ruídos baixos e engana o ouvido — você corta o
   que não precisava cortar. Use compressor só na mixagem.
5. **Nunca esmagar a dinâmica para "ser mais alto".** As plataformas
   normalizam o volume (Spotify −14 LUFS, Apple −16 LUFS) e comprimem
   de novo por cima: o resultado fica pior. Média de −16 a −14 LUFS,
   com dinâmica preservada.
6. **Nunca publicar sem ID3 tagging e sem RSS validado.** Sem metadados
   o episódio chega sem título, artista e capa; sem validar o feed no
   Podbase, um erro de XML ou de capa trava a submissão.
7. **Nunca apresentar preço de equipamento como preço atual.** Os valores
   são da época do curso (~2019). O durável é o método: comparar
   pré-amplificador, canais e custo-benefício. Ver
   `gravacao-equipamentos.md`.
8. **Nunca usar música sem conferir a licença.** "Gratuito" e "Creative
   Commons" não dispensam ler os termos — e o que era gratuito pode ter
   mudado. Ver `cenarios-sonoros.md`.
9. **Nunca depender só da gravação remota.** Internet falha e picota o
   áudio. Peça ao convidado para gravar localmente ao mesmo tempo.
10. **Nunca tratar número de plataforma como promessa.** "No ar em
    poucas horas" é o que aconteceu na demonstração; aprovação e prazo
    variam.

## Erros comuns

| Erro | O que fazer em vez disso |
|---|---|
| Começar a gravar sem escaleta | Montar o formato antes: duração, frequência, quadros e tempos |
| Entrevista cronometrada no limite | Deixar a entrevista passar do tempo — na edição corta-se o excesso |
| Microfone condensador em lugar barulhento | Dinâmico + cardioide; condensador só em ambiente controlado |
| Mesa de muitos canais que só grava em estéreo | Ler o manual: confirmar gravação multicanal antes de comprar |
| Apagar vazamento movendo regiões | Delete simples, sem mover nada — manter o sync |
| Ripple delete em track isolada | Só ripple quando o erro é comum a todas as tracks |
| Speech volume ligado na edição | Desabilitar; compressor só na mixagem |
| Música alta competindo com a voz | Ducking (ou gate) + música de trabalho em −24 dB |
| Gravar colado no microfone p/ "mais grave" | ~1 palmo de distância; grave se puxa no EQ depois (200 Hz) |
| Gravar sem headroom (clipando nas risadas) | Ganho com teto: voz alta não pode clipar |
| Masterizar cada episódio num volume | Um padrão (−16 LUFS) para todos os episódios |
| Capa 1400×1400 na Apple | Capa 2000×2000 JPEG |
| Submeter RSS sem validar | Validar no Podbase antes de Spotify e Apple |

## O que esta skill NÃO cobre

- Produção musical além da vinheta e do background (compor trilhas é
  outro trabalho; o curso indica o curso de trilha sonora).
- Videocast / vídeo (o método aqui é só áudio; vídeo muda captação,
  edição e distribuição).
- Monetização e patrocínio (só aparece como slot de propaganda na
  escaleta; não há método de precificação de mídia).
- Estúdio profissional (o curso cobre o home setup e o aluguel de
  estúdio como alternativa, não projeto acústico de estúdio).
- Direito autoral além da checagem de licença das bibliotecas.

## Fontes

Curso "Podcast — Gravação, Edição e Publicação" (Ayrton Júnior, produtor
musical e sound designer), 33 aulas, 9 módulos, transcrições lidas
integralmente (53.507 palavras). Demonstração feita no podcast real da
Filmicom (episódio 11), no Adobe Audition CC 2018, com procedimentos
adaptáveis a qualquer DAW.

## Avisos de datação

- **Preços de equipamentos são de ~2019** (Behringer R$ 300–400,
  M-Audio ~R$ 1.000, Focusrite ~R$ 1.500–1.600, Apogee ~R$ 4.000,
  Zoom H4n ~R$ 1.200, Rodecaster R$ 5.000–6.000). Use como ordem de
  grandeza da época, nunca como preço atual.
- **"iTunes" é Apple Podcasts desde 2019.** O curso chama o diretório
  de iTunes; o procedimento (iTunes Connect) hoje é o Apple Podcasts
  Connect. O RSS continua sendo a base.
- **Skype foi descontinuado (2025).** O método de gravação remota
  continua válido — gravação nativa + importação, roteamento multitrack,
  bot de gravação + redundância local — mas a ferramenta é outra.
- **Bot Craig / SoundCloud grátis 3h / podcasters.spotify.com:** serviços
  mudaram desde a gravação do curso; confirme o estado atual antes de
  indicar.
- **Audition CC 2018** é a versão demonstrada; os procedimentos
  (Essential Sound, ducking, Remix, Match Loudness) existem nas versões
  atuais, com nomes e telas possivelmente diferentes.
- **Padrões LUFS mudam.** Spotify −14 e Apple −16 são os valores do
  curso; confira os manuais atuais das plataformas.
- **Ruído de transcrição:** loops do Whisper em trechos de demonstração
  ("Música" repetido na aula 9, "Submit" na aula 32, "..." na aula 21,
  trecho garbled no fim da aula 17). A substância instrucional está
  íntegra — os loops não alteram nenhum procedimento.
