# Gravação — microfones, captação, acústica e remoto

Módulo 5 do curso (aulas 11–19). Tudo começa na captação: o que se
grava mal, se conserta pouco na pós.

## Microfones

### Condensador vs dinâmico

| | Condensador (ex.: Rode NT1-A) | Dinâmico (ex.: Shure SM57) |
|---|---|---|
| Sensibilidade | Alta — capta mais detalhes | Menor — capta menos o ambiente |
| Uso típico | Música (instrumentos, voz com detalhe) | Podcast, voz falada |
| Preço | Mais caro | Mais barato |
| Risco | Capta ruído ambiente (carros, vizinho, cachorro) | Rejeita o ambiente por estar perto da boca |

**Recomendação do curso:** dinâmico para podcast. A diferença de timbre
entre os dois, em voz falada, não justifica o custo extra do
condensador — e o dinâmico ajuda muito em ambiente com ruído. O
condensador vale quando o ambiente é controlado e o detalhe importa
(ex.: música).

### USB vs XLR

- **USB:** o microfone já é uma placa de som — pluga no computador e
  funciona. Não exige outro equipamento. Pode ser dinâmico ou
  condensador.
- **XLR:** exige placa de som (ou mesa, ou gravador). Use **cabo
  balanceado** (3 pinos) — qualidade muito superior ao P10 de
  guitarra/violão.
- **Custo total:** XLR = microfone + cabo + placa; USB = microfone +
  computador. Pese isso na decisão.

### Padrões polares (Blue Yeti como exemplo)

| Padrão | Captação | Para podcast? |
|---|---|---|
| **Cardioide** (coração) | Frente capta, traseira e laterais rejeitam | **Sim — o recomendado.** Tolera movimento do convidado e rejeita o ruído atrás do microfone. Aponte as costas do microfone para a fonte de ruído. |
| Estéreo | Centro + laterais (imagem estéreo) | Não — a voz passeia de um lado para o outro do fone; capta ruído dos lados. Bom p/ instrumentos (violão, piano, coral). |
| Omnidirecional | 360° — tudo | Só com muitos convidados ao redor de um microfone só. Em ambiente com ruído, é o pior. |
| Figura-8 / bidirecional | Frente + traseira, laterais rejeitam | Só se houver um convidado em frente e nenhum segundo microfone — e de preferência em ambiente controlado. Com 2 microfones, prefira 2 cardioides (ou revezar o microfone). |

Cardioide é o padrão da maioria dos microfones — inclusive do Rode
NT1-A e do SM57. Shotgun (direcional) tem eixo muito restrito: qualquer
movimento tira a voz do eixo — não recomendado para podcast.

## Acessórios

- **Cabo XLR:** balanceado e blindado, de boa qualidade — não economize
  aqui; é o melhor nível de sinal/ruído.
- **Pedestal:** reduz ruído de manuseio e dá conforto em gravações
  longas.
- **Pop filter:** contém plosivas (P, B) e sibilâncias que clipam e
  estragam a gravação. Obrigatório.
- **Fones:** para monitorar (geralmente conexão P2; há adaptadores).
- **Distribuidor de fones:** se há mais de um convidado e só uma saída
  de fone.

## Tratamento acústico

Quarto vazio (só parede e porta) = muita reflexão = reverberação/eco.
O som bate nas superfícies em tempos diferentes e chega atrasado.

- **Tratamento (projeto):** painéis nas posições certas — **bass traps**
  nos cantos (90°, seguram os graves) e painéis de reflexão primária
  nas laterais (método do espelho: uma pessoa com o espelho na parede,
  outra na posição de escuta; onde o espelho reflete a caixa, instala
  o painel). Tapete e sofá também quebram a reflexão. Placas podem ser
  feitas à mão ou compradas prontas (ex.: espuma Sonex).
- **Vocal Box:** espuma presa ao pedestal que contém o som antes de ele
  se propagar — solução barata e prática (há projetos no YouTube para
  fazer o seu).
- **Isolamento:** não basta tratar a reflexão — feche janelas e portas
  contra sons externos.
- **Alternativa:** alugar 1–2 horas de estúdio com técnico, gravar lá
  e editar em casa.
- **Atenuante:** microfone dinâmico perto da boca capta pouca reflexão
  — num ambiente com alguma reflexão, ele atrapalha menos que o
  condensador.

Três opções, do mais caro ao mais barato: tratar a sala → Vocal Box →
gravar em outro local apropriado. Não precisa de sala totalmente seca;
só não grave num salão de igreja.

## Captação — placas, mesas e gravadores

Critérios de comparação: **qualidade do pré-amplificador, quantidade de
canais, compatibilidade com computador/software e versatilidade**.
Preços da época do curso (~2019) — ordem de grandeza, não preço atual.

### Placas de som (USB/Thunderbolt/FireWire → computador)

Convertem analógico → digital. Mesmo número de canais, preços muito
diferentes = pré-amp e conversão diferentes.

| Placa | Canais | Preço da época | Nível |
|---|---|---|---|
| Behringer | 2 (1 XLR + 1 instrumento) | R$ 300–400 | Entrada — suficiente p/ podcast |
| M-Audio | 2 | ~R$ 1.000 | Intermediária |
| Focusrite | 2 | ~R$ 1.500–1.600 | Próxima da M-Audio |
| Apogee Duet | 2 | ~R$ 4.000 | Pré-amp e conversão bem superiores |
| iRig | — | — | Para dispositivos Apple/Android |

**Custo-benefício:** a Behringer (mais barata) já traz qualidade legal
e pode ser suficiente. Pague R$ 4.000 só se o benefício compensar — ou
guarde a diferença para microfone.

### Mesas de som

- **Analógica (ex.: Yamaha, ~R$ 1.800):** ganho e compressão nos
  botões. **Cuidado:** muitas mesas têm 6/8/12 canais de entrada mas
  gravam só em **estéreo** (L/R) via USB — todos os microfones num
  arquivo só, sem pistas separadas.
- **Digital (ex.: Behringer X18 18×18, ~R$ 3.500–4.000):** sem
  controles físicos — tudo via software (Android/iPad/computador).
  **Multicanal de verdade:** 6 microfones, cada um numa pista.
- **Rodecaster (~R$ 5.000–6.000):** feita para podcast, com pads
  coloridos para disparar vinheta/efeitos ao vivo. Cara; a X18 faz
  endereçamento, EQ e compressão por menos.
- **Quando vale a mesa:** quando precisa de **muitos canais** ou de
  **áudio já processado na hora** (ao vivo). Senão, placa ou gravador
  resolvem — o processamento fica para a pós-produção.
- **Antes de comprar qualquer mesa ou placa, leia o manual** e confirme
  se ela grava multicanal.

### Gravadores portáteis (recomendação do curso)

Funcionam como placa de som via USB **e** gravam sozinhos no cartão de
memória — versatilidade máxima.

| Gravador | Canais | Preço da época |
|---|---|---|
| Zoom H4n | 2 (combo XLR/P10) | ~R$ 1.200 |
| Zoom H6 | 6 (4 nativos + 2 com adaptador) | ~R$ 1.800–3.500 com acessórios |
| Tascam DR-60 | 2 (acopla em DSLR) | ~R$ 1.200 |

- **5–6 pessoas:** H6. **Host + 1 convidado:** H4n ou Tascam.
- **Combinação útil:** mesa analógica (estéreo) → Main Out L/R no
  gravador — grava o sinal já processado, mas em 2 canais (sem
  multicanal).
- **Vantagem sobre a placa:** não precisa levar o computador para
  gravar fora; desvantagem: limite de canais (e gravador de muitos
  canais custa mais que placa).

### Computador

Mínimo da época: **i3, 4 GB de RAM, 40 GB livres de HD**, Windows 7+
ou macOS 10. Se o computador não atende, confira os requisitos no site
do fabricante da DAW que você vai usar (Audition, Pro Tools, Reaper,
Audacity publicam os mínimos).

### DAW (Digital Audio Workstation)

Não existe software melhor ou pior — existe o que você domina. O curso
demonstra no **Adobe Audition CC 2018** (painel Essential Sound agiliza
o processo) e cita Pro Tools, GarageBand, Reaper e Audacity. Escolha
pelo domínio dos atalhos e pelos requisitos do seu computador.

## Técnicas de gravação

- **Posicionamento:** microfone apontado para você, na altura
  confortável, no eixo do padrão polar (cardioide tolera algum
  movimento para os lados). Frente a frente com o convidado: um
  microfone para cada um.
- **Efeito proximidade / distância:** condensador ~**1 palmo** de
  distância; dinâmico mais perto (pop filter a **3–4 dedos** da boca).
  Perto demais, a voz fica grave e embolada, sem definição de médio e
  agudo — e o som clipa quando a pessoa fala mais alto.
- **Headroom:** ajuste o ganho deixando um teto — se alguém falar mais
  alto ou rir, não pode clipar. Faça a passagem de som na distância
  real de gravação.
- **Não grave o grave:** mais fácil puxar 200 Hz no EQ depois do que
  desembraçar uma gravação grave demais.
- **Pop filter sempre:** sem ele, os P/B clipam e estragam a gravação.

## Gravação remota

Três métodos, do mais simples ao mais trabalhoso. **Em todos, peça
redundância:** o convidado grava a própria voz localmente (QuickTime
ou outro gravador simples) ao mesmo tempo — internet falha, picota o
áudio, e nem sempre dá para remarcar a entrevista.

1. **Skype (gravação nativa + importação)** — o mais prático: confira
   áudio/vídeo em Preferences → Audio and Video Settings, ligue, More
   Options → Start Recording; ao encerrar, o arquivo fica na conversa
   (download em MP4); importe para a DAW. Dá para gravar a sua voz
   direto na DAW enquanto o Skype grava — sua voz numa pista, a dele
   importada depois. *(Skype foi descontinuado em 2025 — use a
   ferramenta atual com o mesmo método.)*
2. **Roteamento multitrack na DAW** — grave as duas vozes ao mesmo
   tempo em pistas separadas: via mesa multicanal (endereçar a volta
   do Skype para um canal da DAW) ou via plugin de roteamento (no Mac,
   Soundflower cria entrada/saída virtual; no Windows, procure um
   equivalente). Mais complicado; só vale se o multitrack em tempo
   real for essencial.
3. **Discord + bot Craig (multitrack)** — o mais simples dos três na
   avaliação do curso: crie o servidor, convide o convidado pelo link,
   convide o bot Craig (greg.chat.com.br → Invite), use os comandos
   para ele entrar na sala e gravar; ao sair, ele manda um link de
   download **multitrack** (uma faixa por voz) ou consolidado. Baixe
   em multitrack e importe só a voz do convidado (a sua já está na
   DAW). *(O Craig e o Discord mudaram desde o curso — confira o
   serviço atual.)*
