# Assets completo — Harry Potter 1x02 (documentário 12:39)

Decisão do Felipe (2026-12-28): aceito ~40% de cena real + fotos oficiais + motion de apoio, duração 12:39. Este pacote traz 60 clipes NOVOS mudos de 4,5s (1280x720, H.264, sem áudio), diferentes dos 12 de assets-reais/ (que continuam valendo e podem ser reusados). Somados: ~270s novos + 60s de assets-reais = material real suficiente para ~40% de 12:39 (~304s) sem repetir trecho.

## Como decodificar
Cada `.b64` é base64 do MP4 (conector do Muse só envia texto). Decodifique e confira o SHA256:
```bash
for f in *.b64; do base64 -d "$f" > "${f%.b64}"; done
sha256sum *.mp4
```

## O que NÃO existe nas fontes locais (não inventar cena)
- Gringotes / cofre 713 / cofre dos Potter: NÃO há. Usar motion de apoio (mapa/cofres) + serie-pagina-pedra-filosofal.
- Dumbledore no banco: NÃO há. Há Dumbledore no Salão (serie-dumbledore-salao e assets-reais/serie-dumbledore).
- Beco Diagonal: NÃO há cena do Beco. serie-harry-hermione-rua é rua movimentada da série, só clima — não rotular como Beco.
- Quirrell da série sem turbante: NÃO há. Há Quirrell de turbante do filme 2001 (filme-quirrell-turbante-salao).
- Olivaras da série: NÃO há. Há Olivaras do filme 2001. Plataforma 9 3/4: HÁ (serie-plataforma-9-3-4).
- Snape no Salão: há Snape em sala de Poções e de frente pro Harry (série). Edwiges: gaiola/menina e filme.

## Instrução de uso
- Meta: ~40% cena real fullscreen (1920x1080, upscale limpo do 720p, sem esticar), fotos oficiais e motion só como apoio.
- Trechos curtos (máx. 4,5s cada), MUDOS, narração original por cima, crédito HBO/Warner na descrição. Não usar áudio original.
- Selo 'HBO max' visível no canto superior direito dos cortes da série — manter inteiro, não recortar (como no piloto v2 aprovado).
- RISCO CONTENT ID ALTO: claim, bloqueio territorial ou desmonetização possíveis mesmo mudos/creditados. Registrar cada trecho usado (arquivo, duração, bloco) no relatório.
- Padrão piloto v2 aprovado: legenda sincronizada curta, watermark @verdadedocumentada topo centro, sem tags de capítulo, sem CTA de inscrição nos primeiros 2 min, CTA final VD, nada publicado sem aprovação final do Felipe.
- Blocos do roteiro: 1 ouro/arrombamento, 2 fortuna, 3 Beco Diagonal, 4 Gringotes, 5 conta 92 anos, 6 varinha, 7 plataforma, 8 castelo, 9 Snape, 10 fecho. Clipes sem bloco marcado são apoio geral (Hogwarts, alunos, trio, closes do Harry).

## Arquivos
| Arquivo | Conteúdo (frame do meio conferido) | Origem | Bytes | SHA256 |
|---|---|---|---|---|
| `filme-aula-vassoura.mp4.b64` | filme aula vassoura (filme 2001) | trailer filme 2001 (filme2001-trailer.mp4) 53s–57.5s | 415297 | `c00cd3b79fc8d86961558a812f1f0b3b1ce3f8526135106a0042a5109dd1c7c3` |
| `filme-dumbledore-mesa-professores.mp4.b64` | filme dumbledore mesa professores (filme 2001) | trailer filme 2001 (filme2001-trailer.mp4) 71s–75.5s | 201322 | `2411406b9b691bd819f3ae2613941f517eb9463a300054b955a2f8a66216dfc9` |
| `filme-edwiges-vassoura-salao.mp4.b64` | filme edwiges vassoura salao (filme 2001) | trailer filme 2001 (filme2001-trailer.mp4) 41s–45.5s | 422214 | `ebb45152183c3d9d26ee1d0731212a3dd4417c4e5f37858e78ef5e84fdc31238` |
| `filme-harry-pomo.mp4.b64` | filme harry pomo (filme 2001) | trailer filme 2001 (filme2001-trailer.mp4) 77s–81.5s | 244240 | `51ef58bf9a08cb5a053c6eb42a28af1b33aed9fb640ff6c5b95076d054d7add6` |
| `filme-harry-rony-assustados.mp4.b64` | filme harry rony assustados (filme 2001) | trailer filme 2001 (filme2001-trailer.mp4) 113s–117.5s | 311911 | `bf55335b875e6e29c6885f74f45f560221f1c8165b484fbcf304b920e220dd22` |
| `filme-harry-varinha-olivaras.mp4.b64` | Harry segurando a varinha na Olivaras (filme 2001) — bloco 6 | trailer filme 2001 (filme2001-trailer.mp4) 11s–15.5s | 214350 | `1156e8994c39fc82e6b233b2e1fcb7ab4425d29501fa37ebd6125d16ffe6ff38` |
| `filme-hooch-campo.mp4.b64` | filme hooch campo (filme 2001) | trailer filme 2001 (filme2001-trailer.mp4) 47s–51.5s | 242739 | `e8ed9e11761cbe03076875ad79bec2321cf36c3bd1220cef08b03935f5231d96` |
| `filme-menino-pijama-azul.mp4.b64` | filme menino pijama azul (filme 2001) | trailer filme 2001 (filme2001-trailer.mp4) 83s–87.5s | 289543 | `41e5f5566a7b1940953c0dddf253da37bdeb084ec46ca67fdb20155495a5af84` |
| `filme-olivaras-close.mp4.b64` | Olivaras em close (filme 2001) — bloco 6 | trailer filme 2001 (filme2001-trailer.mp4) 119s–123.5s | 301604 | `d2752367f6450395012ca6388d3fe1e384444fe168530b627b0bfc53f8a9b0e2` |
| `filme-quirrell-turbante-salao.mp4.b64` | Quirrell de turbante no Salão (filme 2001) — bloco 3 comparação | trailer filme 2001 (filme2001-trailer.mp4) 95s–99.5s | 395156 | `500a4673e844683c15f0a89214722a6f53c2f71a40b48f4fb23e0857b949e87e` |
| `filme-salao-principal.mp4.b64` | filme salao principal (filme 2001) | trailer filme 2001 (filme2001-trailer.mp4) 29s–33.5s | 367379 | `52b4ce8220565662bc2e90f2138b2fb804b730771d03cc75578c5f2cf545e01c` |
| `filme-trio-escadaria.mp4.b64` | filme trio escadaria (filme 2001) | trailer filme 2001 (filme2001-trailer.mp4) 35s–39.5s | 299417 | `ab832fb343d525e62be473bad41bb946aaec685f2ec6e07af025392653e2c0f5` |
| `serie-abraco-mae-filho.mp4.b64` | serie abraco mae filho (série HBO) | promo série HBO (extra-5wUzpKCAD6k.mp4) 119s–123.5s | 228736 | `e0ddd91b09c0d080d11b49ff9500d87016e24233906e7f1625fd88d86bbeaea5` |
| `serie-alunos-estufa.mp4.b64` | serie alunos estufa (série HBO) | promo série HBO (extra-SJVmeJaS44s.mp4) 65s–69.5s | 439757 | `aaa6f16f7569fbb32a58af2c076790ca8ab7b6f987d52bcbc9afffa3b325d154` |
| `serie-alunos-fila-close.mp4.b64` | serie alunos fila close (série HBO) | teaser série HBO (teaser.mp4) 23s–27.5s | 402781 | `2a88c19646cd12a5f8558f62d99422819a9d0c2456a131c6047d525aff2b35df` |
| `serie-alunos-mesa-jantar.mp4.b64` | serie alunos mesa jantar (série HBO) | teaser série HBO (teaser.mp4) 35s–39.5s | 198298 | `f739846a83695731434682b438872781c07618144e3d77b0fd02512b879c2440` |
| `serie-corredor-lampiao.mp4.b64` | serie corredor lampiao (série HBO) | promo série HBO (extra-SJVmeJaS44s.mp4) 107s–111.5s | 218636 | `c2ba78ce80f928bab0d065096ba9da2798d514323491de9e8c5b6b33ae5c925c` |
| `serie-criancas-trem.mp4.b64` | Crianças no trem (série HBO) — bloco 7 | promo série HBO (extra-SJVmeJaS44s.mp4) 17s–21.5s | 202819 | `912f3b71a929d118ac87d2ae36872ec7d14c2b149b92a88d19c5db0caac91f49` |
| `serie-draco-noite.mp4.b64` | serie draco noite (série HBO) | promo série HBO (extra-5wUzpKCAD6k.mp4) 77s–81.5s | 257537 | `514bf86337f4fd6982d03059927f0a3faeaab9789e1602ea0a370048a511c2a2` |
| `serie-draco-sala-pocoes.mp4.b64` | serie draco sala pocoes (série HBO) | promo série HBO (extra-5wUzpKCAD6k.mp4) 35s–39.5s | 149184 | `22c4faa8bd54bbc4df0b5ad61bcf6022302e68c5ec4b663f30a887d889625dba` |
| `serie-dumbledore-salao.mp4.b64` | Dumbledore gesticulando no Salão (série HBO) — bloco 5 (não é o banco) | promo série HBO (extra-SJVmeJaS44s.mp4) 47s–51.5s | 157857 | `79a4d4933057dde4968dce36eb08a0da7b6789e53ce95f6681bf91812fd04877` |
| `serie-fogos-magicos-noite.mp4.b64` | serie fogos magicos noite (série HBO) | teaser série HBO (teaser.mp4) 161s–165.5s | 413401 | `eb193193e3782b90499e96fc536a8c5d49ee2719c4eede975bd8e9f5758f3983` |
| `serie-gemeos-mesa.mp4.b64` | serie gemeos mesa (série HBO) | promo série HBO (extra-SJVmeJaS44s.mp4) 23s–27.5s | 323133 | `279391f28687203fd61df3d68d2ae742fffcd59e3390234890f2836b12f76b5a` |
| `serie-harry-close-uniforme.mp4.b64` | serie harry close uniforme (série HBO) | teaser série HBO (teaser.mp4) 41s–45.5s | 121680 | `b85b0ef616910b919f8b28adb919a8451a756f51b9af23339a3a583fb30c77e5` |
| `serie-harry-hermione-rua.mp4.b64` | Harry e Hermione em rua movimentada (série HBO) — bloco 3, clima Beco Diagonal (não é o Beco) | promo série HBO (extra-5wUzpKCAD6k.mp4) 131s–135.5s | 372406 | `89d51338f0b9835726dbb9b6ff5d1feef81a64d26876ca7768df2fc9fc3ed128` |
| `serie-harry-janela.mp4.b64` | serie harry janela (série HBO) | teaser série HBO (teaser.mp4) 101s–105.5s | 326662 | `707fe5151370ed1588b03afabde38dcead71c86c54c3c1f71732ab8e1085f2a2` |
| `serie-harry-janela-trem.mp4.b64` | Harry na janela do trem (série HBO) — bloco 7 | promo série HBO (extra-5wUzpKCAD6k.mp4) 5s–9.5s | 359841 | `3db6dce9eaf2015849e44892dcc0273091a484f35deabf16b5638fcabbea6948` |
| `serie-harry-oculos-sorrindo.mp4.b64` | serie harry oculos sorrindo (série HBO) | promo série HBO (extra-SJVmeJaS44s.mp4) 59s–63.5s | 126496 | `774f94b722673dd8f0fcbb259e27f585666ef9ff752b0f9cae1a2983bfed6a35` |
| `serie-harry-olhando-baixo.mp4.b64` | serie harry olhando baixo (série HBO) | teaser série HBO (teaser.mp4) 131s–135.5s | 134793 | `be53cf1a8b402a071af04ff5c7f2916802e6ccd9450fb5ac20d220c94a4b7e05` |
| `serie-harry-rony-doces.mp4.b64` | serie harry rony doces (série HBO) | promo série HBO (extra-5wUzpKCAD6k.mp4) 155s–159.5s | 319100 | `905c0fca1754dab7d7ea984412df5e29ad8ce22c7969424d8ca80331dbb476c2` |
| `serie-harry-rony-mesa.mp4.b64` | serie harry rony mesa (série HBO) | promo série HBO (extra-5wUzpKCAD6k.mp4) 65s–69.5s | 212673 | `6e2170abff4906319d06638503f5c7d9d62e5a83934a3490c79b472247d0fe74` |
| `serie-harry-rony-sala-aula.mp4.b64` | serie harry rony sala aula (série HBO) | promo série HBO (extra-SJVmeJaS44s.mp4) 77s–81.5s | 258919 | `24ae13b57de7fd173d156bcc84bb64d8a55546019538925d801f7f0e3022531f` |
| `serie-hermione-corredor.mp4.b64` | serie hermione corredor (série HBO) | teaser série HBO (teaser.mp4) 11s–15.5s | 205620 | `0e0f64c00bfdafdf99bdb1256b2fe7ffb1651d1cd68bf507c19ff71ba6f5793d` |
| `serie-hermione-escrevendo.mp4.b64` | serie hermione escrevendo (série HBO) | teaser série HBO (teaser.mp4) 149s–153.5s | 88966 | `60eb4a5b10a78fecf29ec158bee86eed39cda11a97c506079b5ad2202927d2ad` |
| `serie-hermione-lareira.mp4.b64` | serie hermione lareira (série HBO) | promo série HBO (extra-SJVmeJaS44s.mp4) 101s–105.5s | 392123 | `9dab119d5a897fa0b15fb09b456dcbd0814235a9c7762f67087f57dc51f57a37` |
| `serie-hogwarts-aereo-dia.mp4.b64` | serie hogwarts aereo dia (série HBO) | teaser série HBO (teaser.mp4) 137s–141.5s | 319613 | `f7ed20ea7c8ed65f2e3019a7fba8b91667dcbde6a7a80ed800acb6dcc36e4b3a` |
| `serie-hogwarts-neve-aereo.mp4.b64` | serie hogwarts neve aereo (série HBO) | promo série HBO (extra-5wUzpKCAD6k.mp4) 71s–75.5s | 255689 | `82251c75e9ae00deb2186c2f3fb060f3ef259940e9e81c267406d492378e8d3d` |
| `serie-jovem-oculos-surpreso.mp4.b64` | serie jovem oculos surpreso (série HBO) | teaser série HBO (teaser.mp4) 17s–21.5s | 375862 | `a294c73b69fe49254bf8dde9d3f388790dcc2314cff8d9ab7c8cc262d68b27e3` |
| `serie-lago-hogwarts.mp4.b64` | serie lago hogwarts (série HBO) | teaser série HBO (teaser.mp4) 83s–87.5s | 361739 | `e8dd13f41d6b12edd6c6ab75bc08f199a1306b4c975c4da1c3adfaeb30396db6` |
| `serie-mcgonagall-chapeu-seletor.mp4.b64` | serie mcgonagall chapeu seletor (série HBO) | promo série HBO (extra-SJVmeJaS44s.mp4) 41s–45.5s | 305324 | `4eccb0f9a9cb96e9a535807b19942138e3db77eee95845a4cd852744daef1996` |
| `serie-mcgonagall-pergaminho.mp4.b64` | serie mcgonagall pergaminho (série HBO) | promo série HBO (extra-SJVmeJaS44s.mp4) 29s–33.5s | 127049 | `9ce26319dad753745c920effca6dbd2d6a69486e2953095644a5494008f997bf` |
| `serie-menina-com-gaiola.mp4.b64` | Menina ao lado de gaiola de coruja (série HBO) — bloco 3 Edwiges | promo série HBO (extra-5wUzpKCAD6k.mp4) 11s–15.5s | 321167 | `0b07f2c24699001f5238e1c82945f2129db710d149ef65fda7280b42f96bcd60` |
| `serie-pagina-pedra-filosofal.mp4.b64` | Página 'The Philosopher's Stone' em livro (série HBO) — blocos 4/6 | promo série HBO (extra-SJVmeJaS44s.mp4) 131s–135.5s | 151156 | `89ca8ae9a4d9878f0710c85e5fe6aec009130871031ab70b82eb90a010014526` |
| `serie-patio-arco-alunos.mp4.b64` | serie patio arco alunos (série HBO) | promo série HBO (extra-5wUzpKCAD6k.mp4) 23s–27.5s | 274611 | `0cf8203c21be7122a4e4b444386b54cc82a426fbc236d317d8593e120bd67a04` |
| `serie-patio-neve-alunos.mp4.b64` | serie patio neve alunos (série HBO) | promo série HBO (extra-SJVmeJaS44s.mp4) 95s–99.5s | 394564 | `3d069359fbe8b1f5c654b383070eac77cacf055e6283cdad92be452ff10009aa` |
| `serie-plataforma-9-3-4.mp4.b64` | Plataforma 9 3/4 com trem e alunos (série HBO) — bloco 7 | promo série HBO (extra-5wUzpKCAD6k.mp4) 0s–4.5s | 424768 | `ddc6c562fdec29aa2f42663acf45f61a9021fce3db943facf7d752fc076a3528` |
| `serie-quadribol-neve.mp4.b64` | serie quadribol neve (série HBO) | promo série HBO (extra-5wUzpKCAD6k.mp4) 125s–129.5s | 455696 | `eeb2ff639aa0cf89f7c9cc19488e0a5022cb5eb437a31b0d4265c8a5be48fb72` |
| `serie-quarto-escuro.mp4.b64` | serie quarto escuro (série HBO) | teaser série HBO (teaser.mp4) 0s–4.5s | 239154 | `c162b01e2d3e3372d1203cc06db64c160dbe4407ca225590d36e4aed5ae170a7` |
| `serie-rony-biblioteca.mp4.b64` | serie rony biblioteca (série HBO) | promo série HBO (extra-5wUzpKCAD6k.mp4) 41s–45.5s | 232370 | `80027e2f4062df0433fab115fe6e30920b068ed3f57071a9818ed95713f8463f` |
| `serie-rony-camisa-close.mp4.b64` | serie rony camisa close (série HBO) | promo série HBO (extra-5wUzpKCAD6k.mp4) 107s–111.5s | 109740 | `d3ae84ed61c38b98bde2355dc69c54c09817ed2b8cf631fafac9ea4c06bb1595` |
| `serie-rony-quarto.mp4.b64` | serie rony quarto (série HBO) | promo série HBO (extra-5wUzpKCAD6k.mp4) 59s–63.5s | 276536 | `dc62300c418fcca620096d6e15e5c065a9d4bd5975410aba35b8b10a79c3051e` |
| `serie-salao-cheio.mp4.b64` | serie salao cheio (série HBO) | promo série HBO (extra-SJVmeJaS44s.mp4) 35s–39.5s | 175032 | `497a34f2ab572296f2bae180a6299a28eb92a1d014ffa2b517aebb2bbe466f61` |
| `serie-salao-coruja.mp4.b64` | serie salao coruja (série HBO) | teaser série HBO (teaser.mp4) 113s–117.5s | 225667 | `016019c9f016a983d0b69d517af373bc66af6135bdfaf1adb04686a002c1ea4f` |
| `serie-salao-vazio-velas.mp4.b64` | serie salao vazio velas (série HBO) | promo série HBO (extra-SJVmeJaS44s.mp4) 5s–9.5s | 305768 | `9e1ba5d06f744c0bff10e42bcefe658c4b73b51e17eef10f59f32abed4c58a67` |
| `serie-snape-frente-harry.mp4.b64` | Snape de frente para Harry (série HBO) — bloco 9 Legilimência | teaser série HBO (teaser.mp4) 95s–99.5s | 202297 | `4a01918f0c1978d7762a402ffcd0738d8b995492b8dbb56d74c53f34b2ed540c` |
| `serie-snape-sala-escura.mp4.b64` | Snape em sala escura (série HBO) — bloco 9 | teaser série HBO (teaser.mp4) 89s–93.5s | 192219 | `b7d4f78e3bd9100961da79110b472d45f5d7ccc612f636a98f6a03e708756797` |
| `serie-snape-sala-pocoes.mp4.b64` | Snape diante dos alunos na sala de Poções (série HBO) — bloco 9 | promo série HBO (extra-SJVmeJaS44s.mp4) 89s–93.5s | 129243 | `07c79643c8d70b3b414250f06ed6c933be2cd145cb9f9abf4c8cbc0d9fc4701b` |
| `serie-torcida-sonserina.mp4.b64` | serie torcida sonserina (série HBO) | teaser série HBO (teaser.mp4) 119s–123.5s | 458198 | `6a2b6c350ecfe2f0e3d04c045659c2a3ccfb48dc56057ba580ccae33424f6a9f` |
| `serie-trem-noite.mp4.b64` | Trem chegando à noite (série HBO) — bloco 7 | promo série HBO (extra-SJVmeJaS44s.mp4) 0s–4.5s | 88714 | `ae9c4bbe90c913b3d40156ea4270ca9f25dd2f8e3e9ead7a46573042bd8c5a27` |
| `serie-trem-viaduto.mp4.b64` | Trem sobre viaduto, aéreo (série HBO) — bloco 7 | promo série HBO (extra-5wUzpKCAD6k.mp4) 17s–21.5s | 268714 | `8f0dabfc89760b83534d9b4abb272a671923486a727c4113fda51ce373121364` |
