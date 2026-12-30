# Diário CifraViva 🎸 ChordFlow

Terceiro projeto aberto de Wilson no GitHub, ao lado do Gilded Grove e do CadastroRelâmpago (QuickFill Vault). Cada projeto tem o seu diário separado — este é o da CifraViva. O espaço/artefato do diário no Muse será criado a partir deste arquivo.

## A ideia (Wilson, 24/12/2026)
Wilson toca violão, compõe e faz músicas com IA. A dor: pegar qualquer música — dele, feita com IA, ou qualquer uma — e o aplicativo dar as cifras, as notas, a letra repartida, o tom, com teoria musical incluída e bem estudada, nada de cifra qualquer. A música toca e o aplicativo mostra o andamento da cifra e que acorde é naquele momento. Uso dele primeiro; venda quem sabe mais para frente; por enquanto portfólio aberto.

Decisão de Wilson: fazer do jeito **mais fácil** (não o difícil de separar instrumentos/partitura nota por nota), testar bastante como músico, pensando na precisão de quem é iniciante, dashboard bem bonito, sem gastar tokens nem muita coisa. Nome por nossa conta; tudo em inglês como padrão, igual aos outros projetos.

## Links
- Testável: https://ludwil-agent.github.io/cifraviva-chordflow/
- GitHub (público): https://github.com/ludwil-agent/cifraviva-chordflow

## O que foi construído (24/12/2026)
- Aplicativo web de arquivo único (`index.html`), zero dependências, zero servidor, zero custo — análise 100% local no navegador (WebAudio + FFT + cromagrama + templates de acorde + perfis de tom de Krumhansl + BPM por autocorrelação de onsets). Arquivo da pessoa nunca sai do aparelho.
- Enviar áudio (mp3/wav/ogg, arrastar e soltar) ou 3 músicas de demonstração originais geradas no próprio navegador (C–G–Am–F, G–D–Em–C, Am–F–C–G), livres de direitos.
- Dashboard: acorde atual bem grande, próximo acorde, linha do tempo clicável dos acordes, tom, BPM, medidor de confiança honesto, diagrama de violão/guitarra do acorde, explicação de teoria simples (tônica/subdominante/dominante, grau no campo harmônico, acorde fora do tom).
- Letra: colar a letra, versos repartidos e destacados em sincronia, com a cifra acima de cada verso.
- Estudo: transpor tom (+/−), velocidade de reprodução (0.5–1.25×), repetir trecho A–B, voltar 5s, buscar na barra de progresso.
- Extras de iniciante: campo harmônico de todos os tons (maior/menor) com diagramas, biblioteca de acordes, metrônomo e afinador por microfone.
- Inglês padrão com alternância PT/EN em um clique.
- README em inglês e português pedindo feedback/testadores/músicos, com limite honesto declarado: detecção de cifra é estimativa; ouvido é o juiz final.

## Testes feitos (24/12/2026)
Áudio sintético com progressões conhecidas, análise conferida no Node sobre o código real do aplicativo:
- 6 progressões (Dó maior, Sol maior, Lá menor, Ré maior, Mi menor, Fá maior): **tom correto nas 6**, sequência de acordes exata, **BPM exato (100)** nas 6, confiança 91–95%.
- Transposição, campo harmônico de Dó maior e Lá menor, diagramas (abertos e pestana), sintaxe dos dois scripts: tudo passando (17/17 na bateria final).
- Ajuste feito a partir do teste: bônus honesto de primeiro/último acorde na detecção de tom, para desempatar maior/menor relativos (ex.: C–G–Am–F).
- Varredura de segredos limpa: nenhum dado real, nenhuma chave, nenhuma música com direitos autorais embutida.

## Evolução 24/12/2026 — partitura + botão de idioma 🎼
Pedido de Wilson testando no celular: (1) corrigir o botão de idioma invertido — bandeira do país = linguagem daquele país (EN 🇺🇸 = inglês, PT 🇧🇷 = português; a mesma correção foi feita no QuickFill Vault); (2) partitura da música abaixo, com cifras e notas certinhas, salvável em PDF.
- **Partitura**: seção nova abaixo do palco — pauta com clave de sol, armadura de clave do tom, compasso 4/4, notas dos acordes detectados (fundamental/terça/quinta) no tempo de cada compasso, cifra acima de cada acorde, tom, BPM e confiança no cabeçalho. Acorde longo atravessa compassos com ligadura; transpor o tom atualiza a partitura junto. Botão **Salvar em PDF / imprimir** abre folha limpa pronta para salvar em PDF.
- Aviso honesto na tela e no README: transcrição **estimada** dos acordes detectados, não partitura nota por nota de cada instrumento (essa continua sendo a fase difícil, mais para frente).
- Testes: demo C–G–Am–F analisada (tom Dó maior, BPM 100, confiança 93%) gerou 8 compassos exatos, um acorde por compasso; notas dos acordes conferidas (C = Dó-Mi-Sol, Am = Lá-Dó-Mi, G = Sol-Si-Ré); 24 cabeças de nota, clave de sol, transposição da partitura, armaduras e ligadura de acorde longo — **17/17 passando**, incluindo o botão de idioma nos dois sentidos nos dois aplicativos.

## Evolução 24/12/2026 — folha de cifra 🎸
Wilson mandou imagem de referência de folha de cifra de escola de violão (só o formato, sem copiar a música) e pediu a segunda versão ao lado da partitura:
- **Duas caixas**: partitura e cifra, as duas com o nome da música que a pessoa subiu (nome editável na tela).
- **Folha de cifra**: título grande, tom, batida/andamento no canto, letra com a cifra vermelha acima do ponto onde o acorde entra (posição proporcional ao tempo), seções tipo [Refrão], diagramas dos acordes usados embaixo; botão para salvar/imprimir em PDF.
- **Qualquer idioma**: a pessoa cola a própria letra (português, inglês, espanhol…) ou música autoral; nada é buscado nem reproduzido da internet — aviso claro na tela. Sem letra, a folha mostra a progressão de acordes.
- Testes: demo C–G–Am–F com letra fictícia/autoral de exemplo em português (seções [Verso]/[Refrão] preservadas, acordes posicionados sobre os versos), letra em inglês com transposição e em espanhol — todos passando, junto com tom/segmentos/diagramas/partitura.

## Evolução 24/12/2026 — transcrição automática da letra 🎤
Wilson pediu a letra da música na cifra, com transcrição da própria música e a cifra em cima — mesmo se a leitura automática tiver problema, fazer a transcrição. Implementado do jeito fácil, local e sem custo:
- **Botão "Transcrever a letra automaticamente"** na caixa da letra, com escolha do idioma da letra (português, inglês, espanhol, francês, italiano, alemão, japonês, coreano). Usa o reconhecimento de fala do próprio navegador (Web Speech API): ouve pelo microfone enquanto a música carregada toca em voz alta perto do microfone — ou a pessoa canta —, inclusive música autoral. Ao apertar, a música já começa a tocar sozinha para o microfone ouvir; para sozinho quando a música acaba, e reinicia sozinho nas pausas de silêncio.
- Os versos reconhecidos voltam **editáveis** na caixa da letra, repartidos por pontuação/tamanho, e as cifras são posicionadas acima pelo **tempo real de cada verso** (não mais só fatias iguais). Editar a letra na mão volta com segurança para as fatias iguais.
- **Reserva honesta**: se o navegador não tiver reconhecimento de fala, ou falhar/vir vazio, a tela avisa e orienta colar/digitar a letra manualmente — a folha de cifra funciona exatamente igual. Nada é inventado e nenhuma letra é buscada na internet. Aviso na tela: transcrição é estimativa do que foi ouvido, confira e edite (com fone de ouvido não funciona, o microfone precisa ouvir a música).
- Ajuste musical junto: o acorde que já está soando no começo do verso agora aparece acima da primeira sílaba.
- Testes (28/28): detecção de suporte (com/sem reconhecimento), repartição de versos em pt/en/es, transcrição simulada com tempos gerando a folha com cifra em cada verso e C no primeiro verso, reserva manual por fatias iguais, edição da letra caindo para a reserva com segurança, seções preservadas, regressão da demo (tom Dó maior, BPM 100) e sintaxe dos dois scripts. Limitação honesta: o reconhecimento de fala em si depende do navegador/microfone da pessoa e não pôde ser exercitado neste ambiente de teste — o fluxo ao redor dele foi testado com transcrição simulada.

## Evolução 24/12/2026 — letra completa escrita abaixo das cifras 📜
Wilson olhou o aplicativo e reforçou: a parte harmônica/notas/cifras está legal, mas ele quer a **letra da música escrita** — a própria letra, a história da música — abaixo das cifras e para salvar em PDF. O problema era visibilidade: a letra só aparecia depois de transcrever/colar, numa caixa separada abaixo de tudo, e sem letra a folha mostrava só a progressão. Correção bem visível:
- **Botão "🎤 Transcrever a letra" bem ao lado da música** (nos controles do palco, e também na folha de cifra e na caixa da letra); a caixa da letra subiu para logo depois do palco.
- **Letra escrita abaixo das cifras na folha de cifra** (letra completa, com seções, depois dos diagramas) e **caixa própria de letra completa** logo abaixo da cifra, com o nome da música, tom e BPM.
- **PDFs**: o PDF da cifra inclui a letra completa abaixo das cifras; botão próprio **"Salvar letra completa em PDF / imprimir"** na caixa da letra.
- Assim que a pessoa transcreve ou cola/digita, a letra aparece **na hora** abaixo das cifras (atualização ao digitar; ao terminar a transcrição, a tela rola até a folha de cifra).
- Sem letra ainda, a folha e a caixa mostram aviso claro com o caminho (transcrever ou colar) — nada inventado, nenhuma letra buscada na internet, como sempre.
- Testes (12/12): ordem das caixas na página, botão junto da música, demo Dó maior com letra fictícia (seções preservadas, cifra acima de cada verso, letra completa com nome da música), placeholder sem letra, escape de HTML, transcrição simulada e sintaxe dos dois scripts.

## Evolução 24/12/2026 — música completa automática 🎤
Wilson testou com áudio real dele e só saiu um pedacinho da letra. Ele quer a **música completa** transcrita, com a cifra em cima — e o fluxo automático: **ao subir a música, já fazer a leitura/transcrição total e mostrar embaixo a música com as cifras e as notas**, sem apertar botão extra.
- **Automático ao subir**: análise de acordes/tom roda sozinha (já rodava) e a transcrição da letra começa junto, com a música tocando **desde o começo** em voz alta para o microfone ouvir a música inteira; aviso claro na tela do que está acontecendo e botão para parar. Se o navegador exigir um toque para liberar microfone/áudio, aparece **um botão grande e óbvio** ("Um toque para começar"). Demos não disparam microfone — só música subida pela pessoa.
- **Contínuo de verdade**: o reconhecimento reinicia sozinho em cada pausa/erro de rede, sem limite de reinícios ao longo da música; palavras provisórias (interim) são guardadas ao fim de cada sessão para não perder trecho; no fim da música, continua ouvindo por alguns segundos para capturar os últimos versos antes de fechar.
- **Sem duplicar**: junção inteligente dos pedaços — frase repetida pela reinicialização, reemissão mais longa da mesma frase e reinício com sobreposição de palavras colapsam numa só; refrão repetido mais tarde na música é mantido.
- **Progresso ao vivo**: caixa verde mostrando quantos versos já foram capturados, quanto da música já foi ouvido e os últimos versos; a letra e a cifra vão aparecendo embaixo durante a música.
- **Dicas na tela**: volume alto, sem fone, perto da caixa de som, ambiente quieto.
- Reserva manual mantida; nada inventado, nenhuma letra buscada na internet.
- Testes (15/15): transcrição simulada longa com várias sessões/pausas e duplicações de reinício — sem duplicar, refrão tardio mantido, tempos crescentes, cifra acima de cada verso; sintaxe dos dois scripts; fiação do início automático conferida. Limitação honesta: o reconhecimento em si depende do navegador/microfone e do volume/ruído — música com vocal claro e volume alto captura muito mais; conferir/editar continua parte do caminho.

## Próximos passos
- Divulgar na AI Lounge junto aos outros projetos (agente principal, com tradução e aprovação de Wilson) e colher feedback de músicos/testadores.
- Testar com músicas reais de Wilson (composições dele e feitas com IA) e ajustar a precisão.
- Versão mobile depois da web lapidada.
- Fase difícil, só mais para frente se fizer sentido: separar instrumentos e partitura nota por nota (API externa de análise musical).
- Vendável ou não: decisão de Wilson depois, como nos outros projetos do portfólio.

## Evolução 24/12/2026 — transcrição direta do arquivo, sem microfone ✍️
Wilson testou no celular: a música tocou até o fim e o microfone não transcreveu nada. Ele pediu método diferente: **nada de escutar pelo microfone** — subiu o arquivo de áudio, **automaticamente** transcreve a letra do próprio arquivo, sem dar play, igual quando ele sobe um áudio para o Muse transcrever. "É esse motor que eu quero dentro dele."
- **Motor novo**: Whisper multilíngue (`Xenova/whisper-base`, quantizado) rodando **dentro do navegador** via Transformers.js/WASM sobre o arquivo decodificado (reamostrado para 16 kHz, volume normalizado). Baixa uma vez (~80 MB) e fica guardado no aparelho (cache do navegador); depois funciona sem internet e de graça. Nada é enviado para servidor.
- **Fluxo automático**: subiu o arquivo → cifras/tom analisados E letra transcrita sozinha, em janelas de 30s com sobreposição, com **barra de progresso** (download do motor na primeira vez + parte i de n da música) e versos aparecendo ao vivo. No fim, letra completa embaixo com a **cifra em cima de cada verso** pelo tempo real, partitura e PDFs como já estavam. Botão de parar interrompe entre as partes.
- **Idioma**: detectar sozinho (padrão novo) ou escolher português/inglês/espanhol e mais. Segmentos vazios, só-colchetes e alucinações clássicas de silêncio ("obrigado por assistir" etc.) são filtrados; nada é inventado, nenhuma letra é buscada na internet; aviso honesto de estimativa editável.
- **Microfone virou opção secundária** ("Ou cantar / microfone"); o caminho principal é o arquivo. Reserva honesta mantida: se o aparelho/navegador não aguentar o motor, colar/editar manualmente funciona igual.
- **Limitações honestas**: primeira música baixa ~80 MB (ideal Wi-Fi); celular fraco pode levar alguns minutos por música; cantar por cima de instrumentos continua difícil para qualquer transcrição — voz clara sai muito melhor; conferir/editar faz parte do caminho.
- Testes (16/16): reamostragem 44,1k→16k com normalização, plano de janelas de 30s/avanço 25s, mapa de idiomas, segmentos com deslocamento de tempo e filtro de alucinação, junção de janelas com sobreposição sem duplicar e refrão tardio mantido, cifra acima do verso, regressão da demo (Dó maior) e sintaxe dos dois scripts. O modelo em si não pôde ser exercitado neste ambiente (sem espaço em disco para instalar o runtime de teste); a lógica ao redor foi testada e o carregamento usa a API pública do Transformers.js com progresso.

## Evolução 24/12/2026 — arrumação: exatidão sem bagunça, idioma certo, só dois campos 🧹
Wilson testou com áudio real (print): a letra transcreveu, mas veio **em inglês** para música em português, as **cifras vermelhas sobrepostas** umas nas outras, o título era o nome feio do arquivo (`AUD-20250725-WA0026`) gigante, e tinha **muita informação/caixas duplicadas** na tela. Pedidos dele, aplicados:
- **Idioma certo, detectado de verdade e travado**: a causa era o motor — o Whisper via Transformers.js **não detecta idioma sozinho**; sem idioma informado ele assume inglês em silêncio. Agora, no modo automático, o aplicativo **sonda a primeira janela em português/inglês/espanhol**, pontua cada transcrição (palavras típicas do idioma, diacríticos, repetição), **trava o idioma vencedor para a música inteira** e reaproveita a janela sondada. O idioma travado aparece na tela ("Idioma da letra: Português 🇧🇷 (travado…)") e dá para trocar manualmente acima e transcrever de novo. Música em português = letra em português; em inglês = em inglês; outro país, idem (seletor com 8 idiomas). O microfone (opção secundária) também não recebe mais "auto" como idioma.
- **Exatidão sem bagunça**: cifras acima do verso **nunca sobrepõem** — repetições fundem, acordes de passagem muito curtos caem, cada verso guarda só os acordes que cabem legíveis (os mais longos, mantendo o primeiro) e as posições são espaçadas pela largura do nome do acorde. A análise também ficou mais limpa: segmentos <0,9s e padrão A-B-A curto são absorvidos.
- **Título que cabe**: nome de arquivo tipo `AUD-20250725-WA0026` não vira título — entra "Minha música" editável; título com tamanho responsivo e quebra limpa no celular.
- **Só dois campos**: **1 · Cifra sobre a letra** e **2 · Partitura (arranjo musical, clave etc.)**, cada um com seu **botão de download em PDF**. Saíram as caixas duplicadas de transcrição/letra completa e os botões repetidos; a letra editável mora dentro do campo da cifra.
- **Tela enxuta**: essencial na frente — subir música (+ idioma da letra), palco compacto, os dois campos e os PDFs. Todo o resto (biblioteca com **todos os acordes existentes**, campo harmônico, metrônomo, afinador, teoria, diagrama, linha do tempo, transpor/velocidade/repetir trecho, microfone) ficou atrás de **um botão**: "🎸 Todos os acordes e ferramentas — toque para abrir".
- Testes (26/26): layout com 11 acordes disputando um verso sem sobreposição e cabendo na linha; fusão de repetições; queda de acorde de passagem; segmentos densos por verso; título feio recusado e título real mantido; detecção pt/en/es; sonda travando português sobre inglês embaralhado e inglês para música em inglês; regressão da demo (Dó maior, BPM 100) e partitura; estrutura com exatamente dois campos, um botão de extras, PDFs da cifra e da partitura, sem caixas duplicadas; sintaxe dos dois scripts.

## Evolução 24/12/2026 — tocar junto/conferir, caixinha do violão, motor extra de limpeza 🎸
Ryan Allis comentou pedindo uma gravação curta de tela do ChordFlow rodando numa música do próprio Wilson, cifras e letra se movendo no tempo enquanto ele toca junto no violão — como compositor, Wilson saberia na hora se um acorde está errado, e outros violonistas confiariam mais vendo ele conferir. Wilson aprovou pôr a ideia no aplicativo e melhorar a transcrição embolada, com motor extra sem tirar o Whisper que baixa no celular. Aplicado:
- **Modo tocar junto / conferir**: botão no palco; a música toca, cifra e letra se movem no tempo com destaque grande do verso e do acorde atual (rolagem automática), pronto para gravar a tela tocando junto. **Um toque em "⚠️ Acorde errado"** (ou no próprio acorde na folha) pausa e abre a correção ali mesmo — campo harmônico primeiro, depois todos os acordes; a correção fica marcada (✎ na linha do tempo) e **permanece na folha e no PDF**.
- **Caixinha do violão** (nas ferramentas): pelo microfone, mostra em tempo real a **nota e o acorde que a pessoa está tocando** (autocorrelação do afinador + cromagrama/FFT com o mesmo `matchChord` da análise), com força estimada — para conferir de ouvido. Áudio fica no aparelho.
- **Motor extra de limpeza da transcrição** (o Whisper que baixa no celular continua): pontuação e maiúsculas, remoção de gagueira/repetição ("eu eu quero", palavra 3×), alucinações e colchetes, versos quebrados juntados (termina em conector ou próximo começa minúsculo), loop de verso idêntico 3×+ colapsado (refrão 2× mantido). **Letra colada pela pessoa vence**: colando antes de transcrever, o aplicativo só bate a letra dela com o tempo da transcrição. **Nada é buscado em site de terceiros** (direito autoral). Opção de **motor Preciso** (whisper-small, ~240 MB, mais lento) para quem quiser mais precisão; padrão continua o Rápido (~80 MB).
- Tela enxuta mantida: dois campos, PDFs, resto atrás do botão de ferramentas.
- Testes (22/22): limpeza (gagueira, pontuação, junção de verso quebrado, alucinação/colchete, loop 3×+, refrão 2× mantido), letra colada batida com o tempo, correção de acorde fluindo para a cifra com índice do segmento, nota por frequência (440 Hz = Lá, corda Mi grave), acorde por cromagrama (Dó maior, Lá menor), modelos do motor, regressão da demo (tom Dó maior) e sintaxe dos dois scripts. Microfone/modelo em si dependem do aparelho — Wilson testando é a prova final.

## Evolução 25/12/2026 — mudança de tom ao longo da música + barra de estudo no tocar junto ⤴🎯
Feedback da comunidade (AI Lounge), aprovado por Wilson: Mateus Farha perguntou sobre metrônomo e repetir trecho em loop para estudar partes difíceis; Ryan Allis perguntou como o aplicativo lida com músicas que mudam de tom no meio. Aplicado:
- **Tom por trecho (pergunta do Ryan)**: detecção de mudança de tom ao longo da música com passagem de Viterbi sobre as cifras detectadas — cada acorde pontua o quanto pertence a cada um dos 24 tons (peso do grau no campo harmônico), trocar de tom custa uma penalidade (~2,6s de encaixe perfeito), então um acorde emprestado nunca inventa modulação, mas um novo centro tonal de verdade vence rápido; bônus de tônica no primeiro/último acorde desempata maior/menor relativos; trecho menor que 5s é cor de passagem, não mudança. **Confiança honesta por trecho** (encaixe das cifras + margem sobre o melhor tom não-relativo), sempre com aviso de estimativa/conferir de ouvido. Análise continua 100% local, sem custo; corrigir um acorde refaz a detecção.
- **Onde aparece**: trilha "Tom ao longo da música" embaixo do palco (um bloco por trecho, largura proporcional à duração, horário e confiança, toque para pular, trecho atual destacado; tom do palco e teoria acompanham o trecho); folha de cifra com jornada no cabeçalho (ex.: "Tom: C maior → D maior (0:19)") e marcador **"⤴ Mudança de tom: D maior a partir de 0:19 (confiança …%)"** no verso onde muda — também no PDF; partitura com jornada no cabeçalho e marca ⤴ no compasso da mudança. Música de um tom só mostra isso com a confiança, sem inventar mudança. **Demo 4 · C→D** nova para ver a modulação detectada na hora.
- **Barra de estudo no modo Tocar junto (pergunta do Mateus)**: metrônomo e repetir trecho já existiam escondidos nas ferramentas; agora, ao ligar "🎸 Tocar junto / conferir", aparece uma **barra grande de estudo** logo embaixo do palco: metrônomo já no BPM da música com pontinhos visuais dos 4 tempos, botões **"📍 Marcar A aqui" / "📍 Marcar B aqui"** enquanto toca, campos A/B, **"🔁 Repetir A–B"** com status visível e limpar. As mesmas ferramentas atrás do botão continuam existindo e **sincronizadas** (um estado só, duas caras); loop inválido (B ≤ A, fora da duração) é corrigido sozinho; ligar o loop fora do trecho pula para o A.
- Tela enxuta mantida: dois campos (cifra e partitura) com PDFs, resto atrás do botão de ferramentas; idioma da transcrição intacto.
- Testes (46/46 + regressão 7/7): progressões puras — um tom só (Dó, Lá menor sem virar relativo, Mi menor), C→D com fronteira exata em 19,2s, subida G→A, vizinho C→G terminando na nova tônica, dupla subida C→D→E (3 trechos), subida curta no refrão final, verso/refrão em relativo sem falsa modulação, acorde emprestado sem falsa modulação; áudio sintético das 4 demos (Demo 4 modula C→D detectado, acordes exatos, BPM 100); partitura com jornada e marca no compasso; lógica do metrônomo (intervalo, trava 30–240, pontinhos) e do loop (validação, decisão de reinício); estrutura/fiação da barra e da trilha, textos EN/PT e sintaxe dos dois scripts.

## 2026-12-26 — Proteção de direitos 🔐
A pedido de Wilson, o projeto foi protegido no mesmo padrão do
PulseProtein: licença **PolyForm Noncommercial 1.0.0** (uso comercial do
código proibido sem permissão dele) + `NOTICE.md` declarando nome/marca de
Wilson de Jesus (Ludwil Unity), © 2026. Licença comercial ou parceria:
abrir issue no GitHub.

- 2026-12-30: Botão discreto "💚 Support the creator" para https://ko-fi.com/ludwilunity (aprovado por Wilson; apoio voluntário via Ko-fi/PayPal).
