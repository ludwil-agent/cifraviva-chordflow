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

## Próximos passos
- Divulgar na AI Lounge junto aos outros projetos (agente principal, com tradução e aprovação de Wilson) e colher feedback de músicos/testadores.
- Testar com músicas reais de Wilson (composições dele e feitas com IA) e ajustar a precisão.
- Versão mobile depois da web lapidada.
- Fase difícil, só mais para frente se fizer sentido: separar instrumentos e partitura nota por nota (API externa de análise musical).
- Vendável ou não: decisão de Wilson depois, como nos outros projetos do portfólio.
