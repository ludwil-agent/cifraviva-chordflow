# CifraViva 🎸 ChordFlow

**Drop any song — see its chords, key, tempo and lyrics in sync.**

▶️ **Try it now:** https://ludwil-agent.github.io/cifraviva-chordflow/

CifraViva was born from a real pain: you compose a song (maybe with AI), you love it… and then you have no idea how to play it on guitar. Chord sites are often wrong, and figuring out the key by ear is hard when you're starting out.

So: drop the audio file, press play, and watch the chord of the moment big on screen — with the next chord coming, the guitar diagram, the key, the BPM, and *why* that chord is there, explained in plain language.

## What it does

- 🎵 **Any audio file** (mp3/wav/ogg) — analyzed **100% locally in your browser**. Nothing is uploaded, ever.
- 🎸 **Chords in sync** with playback: current chord huge, next chord preview, clickable timeline.
- 🎼 **Key + BPM detection** with an honest confidence meter.
- 📝 **Lyrics sync**: paste the lyrics, verses are split and highlighted with the chord above each line.
- 🎤 **Automatic full-song lyric transcription**: upload a song and the reading starts by itself — chords/key are analyzed and the song plays from the beginning while the browser's speech recognition transcribes the **whole song** through the microphone, restarting by itself at every pause without losing or duplicating verses, with live progress (verses captured so far). At the end, the complete lyrics appear below with the chord above each verse; press stop anytime to interrupt. Tips for capturing everything: volume up, no headphones, close to the speaker, quiet room. If the browser needs a tap to allow the microphone, one big obvious button appears. Honest note: it is an estimate of what was heard, so check and edit; nothing is fetched from the internet, and pasting/typing the lyrics manually always works the same.
- 🎸 **Chord sheet (cifra)**: guitar-school sheet with the song name, key, strumming tempo, lyrics with the red chord above the exact spot where it changes, sections and chord diagrams — with the **full lyrics written out below the chords**, save as PDF.
- 📜 **Full lyrics box**: the song's own words, written in full below the chord sheet with the song name, and its own **Save full lyrics as PDF** button. The transcribe button also sits right next to the song controls; as soon as lyrics are transcribed or pasted, they appear below the chords right away. If there are no lyrics yet, the sheet says so clearly and shows the way — nothing is invented or fetched.
- 🎼 **Sheet music**: estimated transcription below the stage — treble-clef staff, the detected chords' notes in each 4/4 measure, chord symbol above, key signature, BPM and confidence — with a **Save as PDF / print** button for a clean sheet.
- 🧠 **Music theory for beginners**: harmonic field of the key, chord functions (tonic / subdominant / dominant) explained simply.
- 👆 **Guitar diagrams** for every chord, plus a chord library.
- 🔁 **Study tools**: transpose (+/−), slow down playback, loop a section, metronome, microphone tuner.
- 🌎 English by default — the language button shows the current language's flag: EN 🇺🇸 = English, PT 🇧🇷 = Portuguese.
- ▶️ Three built-in demo songs (original, generated in your browser) to try instantly.

## Honest limits

Chord detection from audio is estimation, not magic. Clean recordings with clear harmony work best; dense mixes, heavy distortion or lots of modulation will confuse it. The confidence meter tells you how much to trust it — your ear is the final judge. The sheet music is an estimated transcription of the detected chords, not a note-by-note score of every instrument; separating instruments is a future phase.

## Tech

Single `index.html`, zero dependencies, zero server, zero cost. WebAudio + FFT chromagram + chord-template matching + Krumhansl key profiles + onset-autocorrelation BPM, all in vanilla JS.

## Feedback welcome 🙏

Musicians, beginners, teachers: try it with your own songs and tell us what it got right or wrong. Issues and ideas are very welcome — this is an open portfolio project by **Wilson de Jesus (Ludwil Unity)**, São Paulo, Brazil, alongside [Gilded Grove](https://github.com/ludwil-agent/gilded-grove-deckbuilder) and [QuickFill Vault](https://github.com/ludwil-agent/quickfill-vault).

---

# CifraViva 🎸 ChordFlow (Português)

**Jogue qualquer música — veja cifras, tom, andamento e letra em sincronia.**

▶️ **Teste agora:** https://ludwil-agent.github.io/cifraviva-chordflow/

A CifraViva nasceu de uma dor real: você compõe uma música (talvez com IA), ama a música… e não sabe como tocar no violão. Sites de cifra erram muito, e tirar o tom de ouvido é difícil para quem está começando.

Então: jogue o arquivo de áudio, aperte o play e veja o acorde do momento bem grande na tela — com o próximo acorde, o diagrama do violão, o tom, o BPM e *por que* aquele acorde está ali, explicado em linguagem simples.

Tudo é analisado **localmente no seu navegador**: nada é enviado para servidor, grátis e privado. Inclui letra sincronizada, campo harmônico, transposição, repetir trecho, metrônomo, afinador e **partitura** (transcrição estimada dos acordes detectados, pauta com clave de sol e cifra acima de cada compasso) com botão para **salvar em PDF**. O botão de idioma mostra a bandeira da linguagem atual: EN 🇺🇸 = inglês, PT 🇧🇷 = português.

**Novo — folha de cifra:** uma segunda caixa no formato clássico de escola de violão: título grande da música, tom, batida/andamento no canto, sua letra com a cifra vermelha acima do ponto exato onde o acorde muda, marcações de seção tipo [Refrão] e diagramas dos acordes embaixo — também salvável em PDF. Cole sua própria letra em qualquer idioma (português, inglês, espanhol…) ou sua música autoral; nada é buscado na internet, e sem letra a folha mostra a progressão de acordes. As duas caixas levam o nome da música que a pessoa subiu.

**Novo — letra completa escrita abaixo das cifras:** a própria letra da música, a história dela, aparece escrita por inteiro abaixo das cifras na folha de cifra e numa caixa própria de letra completa com o nome da música, com botão para **salvar a letra completa em PDF**; o PDF da cifra também inclui a letra completa abaixo. O botão de transcrever fica bem ao lado da música, e assim que a letra é transcrita ou colada ela aparece abaixo das cifras na hora. Sem letra ainda, a folha avisa claramente e mostra o caminho — nada é inventado nem buscado na internet.

**Novo — transcrição automática da música completa:** ao subir a música, a leitura começa sozinha — cifras/tom são analisados e a música toca desde o começo enquanto o reconhecimento de fala do navegador transcreve a **música inteira** pelo microfone, reiniciando sozinho em cada pausa sem perder nem duplicar versos, com progresso ao vivo (versos capturados até agora). No fim, a letra completa aparece embaixo com a cifra em cima de cada verso; botão para parar quando quiser. Dicas para capturar tudo: volume alto, sem fone, perto da caixa de som, ambiente quieto. Se o navegador exigir um toque para liberar o microfone, aparece um botão grande e óbvio. Aviso honesto: é uma estimativa do que foi ouvido, então confira e edite; nada é buscado na internet, e colar/digitar a letra manualmente funciona exatamente igual.

**Limite honesto:** detectar cifra de áudio é estimativa, não mágica. O medidor de confiança mostra quanto confiar — o ouvido é o juiz final. A partitura é a transcrição estimada dos acordes, não nota por nota de cada instrumento.

Feedback de músicos, iniciantes e professores é muito bem-vindo! Projeto aberto de **Wilson de Jesus (Ludwil Unity)**, São Paulo.
