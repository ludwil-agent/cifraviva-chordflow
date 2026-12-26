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
- ✍️ **Automatic lyric transcription from the file itself**: upload the audio and the full lyrics are transcribed automatically — **no microphone, no playback needed**. A multilingual Whisper motor runs inside your browser (Transformers.js/WASM); the first song downloads ~80 MB once and it stays saved on your device, then it works offline and free, with a progress bar (motor download, then part i of n). The lyric language is **detected for real and locked** (the browser Whisper motor does not auto-detect — left alone it silently assumes English, so we probe the first window in Portuguese/English/Spanish, score each transcript and lock the winner; the locked language is shown on screen and can be changed manually). Portuguese song = Portuguese lyrics, English song = English lyrics. The complete lyrics appear below with the chord above each verse, in the chord sheet and PDFs. Honest note: singing over instruments is hard, so it is an estimate — check and edit; nothing is uploaded or fetched, and pasting/typing manually always works the same. (Singing into the mic remains as a secondary option.)
- 🎸 **Chord sheet (cifra)**: guitar-school sheet with the song name, key, strumming tempo, lyrics with the red chord above the exact spot where it changes, sections and chord diagrams — with the **full lyrics written out below the chords**, save as PDF.
- 🧹 **Clean, exact layout — only two fields**: **1 · Chords over the lyrics** and **2 · Sheet music**, each with its PDF button. Chords above a verse never overlap (repeats merge, passing chords drop, positions are spaced), an ugly file name never becomes a giant title, and everything else — chord library with **all existing chords**, harmonic field, metronome, tuner, theory — sits behind one **"All chords & tools"** button.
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

**Novo — transcrição automática direto do arquivo, sem microfone:** subiu o arquivo de áudio, a letra completa é transcrita sozinha do próprio arquivo, sem dar play. O motor (Whisper multilíngue) roda dentro do navegador: na primeira música baixa ~80 MB uma vez e fica guardado no aparelho, depois funciona sem internet e de graça, com barra de progresso. O idioma da letra é **detectado de verdade e travado** (o motor no navegador não detecta sozinho e assumia inglês; agora sonda a primeira janela em português/inglês/espanhol, pontua e trava o vencedor, mostrando na tela e permitindo trocar manualmente) — música em português sai em português, em inglês sai em inglês. **Tela enxuta, só dois campos**: 1 · Cifra sobre a letra e 2 · Partitura, cada um com PDF; cifras nunca sobrepostas; nome feio de arquivo não vira título gigante; todo o resto (todos os acordes, campo harmônico, metrônomo, afinador, teoria) atrás de um botão "Todos os acordes e ferramentas". A letra aparece embaixo com a cifra em cima de cada verso, na folha de cifra e nos PDFs. Aviso honesto: cantar por cima dos instrumentos é difícil, é uma estimativa — confira e edite; nada é enviado nem buscado na internet, e colar/digitar manualmente funciona igual. Cantar no microfone ficou como opção secundária.

**Limite honesto:** detectar cifra de áudio é estimativa, não mágica. O medidor de confiança mostra quanto confiar — o ouvido é o juiz final. A partitura é a transcrição estimada dos acordes, não nota por nota de cada instrumento.

Feedback de músicos, iniciantes e professores é muito bem-vindo! Projeto aberto de **Wilson de Jesus (Ludwil Unity)**, São Paulo.

**New — Play along / check (a beta tester's idea, approved by Wilson):** tap "🎸 Play along / check" and the song plays while chords and lyrics move in time with a big highlight on the current verse and chord — made for screen-recording while you play along on guitar. As the composer, you know instantly if a chord is wrong: one tap on "⚠️ Wrong chord" (or on the chord itself in the sheet) opens the correction right there, and the fixed chord stays in the sheet and the PDF.

**New — Guitar box:** in the tools, the microphone hears your violão/guitar and shows the note and chord you are playing in real time, to check by ear.

**New — key changes over time (a beta tester's question):** songs that change key in the middle (the final-chorus lift, a bridge in another key) are now tracked section by section. A **key-over-time track** under the player shows each key section sized by its duration, with its start time and an honest confidence % — tap a section to jump there. The chord sheet marks **"⤴ Key change: D major from 0:19 (confidence …%)"** right where it happens (also in the PDF), the sheet music shows the key journey and marks the measure, and the stage key/theory follow the section you are in. Detection is a Viterbi pass over the detected chords (harmonic-field fit + a switching penalty, so one borrowed chord never invents a modulation) — 100% local, no cost. It is an estimate: confidence is shown, your ear is the judge, and correcting a chord re-runs it. Try **Demo 4 · C→D** to see a modulation detected.

**New — practice bar in play-along mode (another beta tester's idea):** tap "🎸 Play along / check" and the **metronome + repeat-section loop** appear big right under the player — no digging in the tools. The metronome starts on the song's BPM with a 4-beat visual; mark **A** and **B** while the song plays ("📍 Set A here"), tap "🔁 Repeat A–B" and study the tricky part on loop (slow it down in the tools). The same controls in the tools stay in sync.

**New — extra cleanup motor for the transcription:** the Whisper motor that downloads to the phone stays; a second motor cleans its writing (punctuation, capitals, stutter/repetition and hallucination removal, broken verses joined). Paste your own lyrics before transcribing and they win — the app only matches them to the transcription timing. Nothing is fetched from the internet. A "Precise" motor option (bigger model, ~240 MB, slower) is there for whoever wants more accuracy.

## License & names

Source code: **[PolyForm Noncommercial License 1.0.0](LICENSE)** — free to
study, test, use and share for **noncommercial purposes only**; commercial
use of the code is not permitted under that license.

**CifraViva** and **ChordFlow** are names and creative work of
**Wilson de Jesus (Ludwil Unity)**, © 2026 — see [NOTICE.md](NOTICE.md).
The license grants no right to use those names or branding as your own
product. Want a commercial license or a partnership? Open an issue and let's
talk.
