# Assets reais — Harry Potter 1x02 (piloto v2)

Correção do Felipe ao piloto v1: "Ficou top, só faltou conteúdo do Harry Potter".
Este pacote traz CONTEÚDO REAL para o piloto v2: 12 clipes mudos de 5s (1280x720, H.264, sem áudio)
+ 8 frames reais. Total binário: 5332719 bytes.

## Como decodificar
Cada arquivo `.b64` é base64 do binário original (o conector do Muse só envia texto UTF-8).
Decodifique todos e confira o SHA256 de cada um contra a tabela:

```bash
for f in *.b64; do base64 -d "$f" > "${f%.b64}"; done
sha256sum *.mp4 *.jpg
```

## Arquivos
| Arquivo | Conteúdo | Duração | Origem | Bytes | SHA256 |
|---|---|---|---|---|---|
| `filme-barcos-hogwarts.mp4.b64` | Barcos chegando a Hogwarts à noite (filme 2001) | 5s | trailer filme 2001 0:24-0:29 | 469521 | `e64a2cb2cd5316b9557301e44c828d2626fc6e3f500a2811950feeed67c6e82b` |
| `filme-edwiges-salao.mp4.b64` | Edwiges voando no Salão / Harry e Rony (filme 2001) | 5s | trailer filme 2001 0:42-0:47 | 664613 | `82ddfafe89cd07f07d13bf3a6e08ed2e6ee01ae10a423f9645eee4f000c901b4` |
| `filme-olivaras-varinha.mp4.b64` | Loja Olivaras + Harry segurando varinha (filme 2001) | 5s | trailer filme 2001 0:07-0:12 | 420521 | `9b460c53b82e3c04b34fff4c8207c196a70210e778635f5eda4da38d7290c319` |
| `filme-snape-quirrell.mp4.b64` | Snape confrontando Quirrell (filme 2001) | 5s | trailer filme 2001 1:42-1:47 | 464755 | `579d2f046843fa0c13e8cf1caf26308abd818af4ca4f3b645ae756f2bb9214bc` |
| `filme-snape.mp4.b64` | Snape (Alan Rickman) entrando (filme 2001) | 5s | trailer filme 2001 1:06-1:11 | 259220 | `4fedbdcaf80a5a954f0b586f2d5180e80b79feb154dc2dcafa58775c77dd7f58` |
| `foto-filme-edwiges.jpg.b64` | Frame Edwiges no Salão (filme 2001) | — | trailer filme 2001 0:44 | 56983 | `2a33bb7f2f15493a8221e053832285ad61a5cf9c88fddd94ab71d483009d7fd6` |
| `foto-filme-olivaras-varinha.jpg.b64` | Frame Harry com varinha na Olivaras (filme 2001) | — | trailer filme 2001 0:12 | 39460 | `67ac086672c1c1f852720c1350ef07966ae16eb05d75eeb1e7248715c97eb398` |
| `foto-filme-snape-quirrell.jpg.b64` | Frame Snape x Quirrell (filme 2001) | — | trailer filme 2001 1:44 | 31812 | `928b480d0a07447100519f4c01a07bfdbfd41714e6f6ea5bf5406f890c538271` |
| `foto-serie-dumbledore.jpg.b64` | Frame Dumbledore (série HBO) | — | teaser série HBO 1:52 | 23026 | `8ca94f187ba29901da66a78ecf64fa9f234684a06efc3f66e2335827d748319a` |
| `foto-serie-hagrid.jpg.b64` | Frame Hagrid com Harry/Hermione (série HBO) | — | teaser série HBO 0:12 | 65200 | `1c4081a52cd60ffab7c9fc5428098187a74d66e18a5c16a86753ce8203b64a1d` |
| `foto-serie-harry-close.jpg.b64` | Frame close Harry novo/Dominic (série HBO) | — | teaser série HBO 2:24 | 31854 | `3c1c31433d4ec7cc3e330ab0fcd69311aa359514698a913d5f3232233e954e66` |
| `foto-serie-salao-principal.jpg.b64` | Frame Salão Principal (série HBO) | — | teaser série HBO 1:16 | 70152 | `13997cfc84b14a87578238ff1fa756e716244be558af98a68242b606549576d3` |
| `foto-serie-snape-harry.jpg.b64` | Frame Snape de frente p/ Harry (série HBO) | — | teaser série HBO 1:36 | 40335 | `bdb09b14e989df74f4e6f5ebc0fc2490e44545b84b1b2db68956603434fc8700` |
| `serie-close-harry-draco.mp4.b64` | Close Harry novo cortando p/ Draco (série HBO) | 5s | teaser série HBO 2:22-2:27 | 373697 | `3d39b0a6e8f3446df57ca9a524060a07e6f881262466d43643c90911fcc91342` |
| `serie-draco-malfoy.mp4.b64` | Draco Malfoy com lampião / montagem (série HBO) | 5s | teaser série HBO 0:50-0:55 | 297978 | `a48227280aa1f4f093818176efa8351ff003e526f96d0e84571c259a0d4b68ea` |
| `serie-dumbledore.mp4.b64` | Dumbledore close (série HBO) — ideal p/ bloco 1899 | 5s | teaser série HBO 1:50-1:55 | 382129 | `056408530c459aee7188c4e5f14fbbe2097769efa8d31e85b9e673fbff2bdb43` |
| `serie-hagrid-harry.mp4.b64` | Hagrid com Harry/Hermione (montagem teaser série HBO, trecho escuro) | 5s | teaser série HBO 0:10-0:15 | 362766 | `3f137528db7d1b44d1f7c7ad34d49f7691d7b9da47630e7e890e70da93827fc4` |
| `serie-harry-ron.mp4.b64` | Harry e Rony entre alunos de Hogwarts (série HBO) | 5s | teaser série HBO 0:22-0:27 | 607385 | `ad434afbd73535b60a5025e3962521107f09160721aec5104e5dd92b0497c281` |
| `serie-salao-principal.mp4.b64` | Salão Principal de Hogwarts, plano aberto (série HBO) | 5s | teaser série HBO 1:14-1:19 | 331794 | `68d7b5171bee98200ff7e1566acfd29b6b99e01ffcb641aeb1e4a91aeadb6fcd` |
| `serie-snape-harry.mp4.b64` | Snape de frente para Harry (série HBO) — ideal p/ teoria Legilimência | 5s | teaser série HBO 1:34-1:39 | 339518 | `3b16b17cd43c9ab15bb14e45b22e40100d125884e61eddb03f96a62ae611c653` |

Origens: teaser oficial da série HBO (arquivo local teaser.mp4 do VD; extra-DgVW9W2AfUk.mp4 é cópia idêntica)
e trailer do filme de 2001 (filme2001-trailer.mp4). Não há cena de Beco Diagonal/Gringotes/cofre
nesses materiais — para esses blocos use motion/ilustração de apoio ou peça asset específico.

## Instrução de uso (piloto v2)
- Conteúdo real DOMINANTE: 70-80% do piloto com esses clipes/frames em fullscreen 1920x1080
  (upscale limpo dos 720p, sem esticar; pode usar zoom digital lento nos frames).
- Motion/ilustração só como APOIO (20-30%): árvore genealógica dos Potter, timeline 1899 do
  Dumbledore, mapa/cofres de Gringotes, contadores. Nada de piloto todo ilustrado como a v1.
- Sugestão de encaixe: abertura com serie-close-harry-draco + serie-snape-harry; fortuna/Olivaras
  com filme-olivaras-varinha; Edwiges com filme-edwiges-salao; Dumbledore/1899 com serie-dumbledore;
  Snape/Legilimência com serie-snape-harry e filme-snape-quirrell; Hogwarts/casas com
  serie-salao-principal e filme-barcos-hogwarts; Hagrid com serie-hagrid-harry.
- Trechos curtos (máx. 5s cada), MUDOS, sempre com narração original por cima e crédito da fonte
  (HBO/Warner) na descrição. Não usar áudio original.
- RISCO CONTENT ID DECLARADO: cenas HBO/Warner podem gerar claim, bloqueio territorial ou
  desmonetização. Não prometer vídeo livre de reivindicação; registrar cada trecho usado
  (arquivo, duração, finalidade) no relatório de entrega.
- Manter padrões VD: legenda sincronizada, watermark @verdadedocumentada topo centro, sem tags
  de capítulo, sem CTA de inscrição nos primeiros 2 min, nada publicado sem aprovação do Felipe.
