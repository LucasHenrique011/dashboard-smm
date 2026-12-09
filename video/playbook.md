# Playbook de vídeo do Lucas

Manual comum dos agentes de vídeo. Todos leem este arquivo antes de trabalhar.
Atualize-o sempre que o Lucas aprovar ou reprovar algo.

## Fluxo da equipe

```
material bruto
   │
   ▼
1. decupador ──────────► projetos/<nome>/decupagem.md + transcricao.json + folhas/
   │
   ├──► 2. pesquisador-broll ─► projetos/<nome>/pesquisa.md (b-roll, músicas em alta, referências)
   ├──► 3a. planejador-motion ► projetos/<nome>/motion-plan.md ──► LUCAS APROVA (STATUS: APROVADO)
   │         │
   │         ▼
   ├──► 3b. motion-designer ──► projetos/<nome>/motions/*.mov|mp4 (HyperFrames; só com o plano aprovado)
   │
   ▼
4. editor-video ───────► projetos/<nome>/out/<nome>-vN.mp4 + trilha separada + legenda.srt
   │
   ▼
5. revisor-video ──────► projetos/<nome>/revisao-vN.md ──► volta para o editor (máx. 2 voltas)
   │
   ▼
Lucas finaliza no CapCut e conta o que mudou → atualizar este playbook
```

Cada agente começa sem memória da conversa: tudo o que ele precisa tem que estar
em `projetos/<nome>/briefing.md` e nos arquivos das etapas anteriores.
A pasta `projetos/` fica no scratchpad da sessão ou em `/home/user/dashboard-smm/video/projetos/`
(não versionada: vídeos são grandes demais para o git).

## Briefing (modelo: projetos/<nome>/briefing.md)
- Cliente e objetivo (ex.: Cube, autoridade em educação).
- Formato e duração (Reels 9:16, 45 a 60 s).
- Ordem obrigatória (ex.: começa com o rosto do professor por 2 s).
- O que evitar (criança fazendo graça para a câmera, mexendo no nariz, take tremido, barriga exposta).
- Autorização de imagem (ex.: pais autorizaram os rostos das crianças).
- Entregáveis (com ou sem legenda, trilha separada, HD).

## Estilo do Lucas (base: Reels da troca de faixas, editado por ele do zero no CapCut)

### Cor
- Cores naturais e vivas do iPhone: verde do tatame forte, luz quente, pele bonita.
- NÃO usar grade de cinema (dessaturar, puxar para azul, vinheta, ruído). Ele reprovou: o tatame ficou azul-esverdeado e os cantos ficaram escuros.

### Enquadramento
- Planos abertos que dão contexto (palco com o público, plateia de pais, fila de crianças).
- Não usar zoom para "consertar" o take: se precisa recortar muito, troque o take.

### Câmera dinâmica (pedido do Lucas em 08/12/2026)
- Ele quer zooms e movimentos de câmera dinâmicos: push-in lento em quem fala, punch-in na palavra-chave
  e no beat, pull-out para revelar, pan acompanhando a ação, shake só em impacto.
- 30 a 50% dos takes com movimento, sempre com ease e sincronizado com o beat ou a fala.
- Receitas e limites estão no agente `editor-video` (seção "Zooms e movimentos de câmera").

### Estrutura de um Reels de evento
1. Rosto de quem fala por cerca de 2 a 2,5 s (com voz).
2. Logo em seguida, um take que mostra o tema (ex.: close das medalhas em "promoção de faixa").
3. Durante a fala: takes de cerca de 1,4 s que ilustram o que é dito (agradece os pais → plateia/abraço).
4. Fim da fala → FLASH BRANCO → highlights.
5. Highlights são cerca de 70% do vídeo: ação contínua (rolamentos, quedas, projeções), muitas crianças diferentes.
6. Final emocional (turma sorrindo com medalhas, entrega de faixa, abraço) + fade para preto.

### Ritmo (medido: 40 takes em 63 s)
- Corte CONSTANTE de cerca de 1,4 a 1,8 s. A energia vem da ação dentro do take e da música, não de cortes mais rápidos.
- Take de 3 a 4 s só quando há várias ações seguidas no mesmo plano.
- Energia > perfeição: aceita algum tremor e motion blur se a ação for boa.

### Câmera lenta (ele APROVOU)
- 3 a 5 momentos-chave a 0,5x ou 0,6x, interpolados: medalha, abraço, projeção no alto.
- ffmpeg: `setpts=PTS/0.5,minterpolate=fps=30:mi_mode=mci:mc_mode=aobmc:me_mode=bidir:vsbmc=1`
  (recortar ANTES do minterpolate para renderizar mais rápido).

### Legenda
- Pequena, branca, sem caixa, 1 a 2 linhas, no terço inferior (cerca de 80% da altura).
- Termina antes do flash branco (senão some no branco).
- Fonte "System": SF Pro não roda no Linux; usar Inter Display Bold como substituta.

### Som
- Música: instrumental de 80 a 90 BPM. Fica baixa sob a voz ("volume 20" no CapCut = música SOZINHA a cerca de −28 a −30 dB RMS, com a voz cerca de 12 dB acima; medir a margem voz − música em janelas de 50 ms: a mediana deve passar de 8 dB) e tem um DROP no meio dos highlights (sobe para cerca de −6 a −9 dB RMS).
- AAC: em trechos muito comprimidos o encoder nativo do ffmpeg gera estalos; usar `-aac_coder fast` e limiter com teto de −2 dBFS.
- Ele escolhe a música em alta no CapCut: SEMPRE entregar também uma versão sem música e a trilha separada.
- FALA: NÃO picotar pausas curtas (< 0,4 s): soa robótico. Cortar só erros e pausas longas, com crossfade de 80 a 150 ms (acrossfade), nunca fade até o silêncio.
- NUNCA colocar o corte de imagem exatamente na emenda da fala: usar J/L cut (a imagem troca um pouco antes ou um pouco depois). Ele reclamou: "corta o som a cada corte".

## Checagens que o revisor pegou (formatura)
- Flashes de fotógrafo de 1 quadro: congelar o quadro anterior (freezeframes).
- Cinegrafista/fotógrafo no canto do quadro: se o recorte não resolve sem cortar rosto, trocar o take.
- Não repetir a mesma turma ou fantasia 3 vezes na montagem.
- Se a música tem um "break" (queda de cerca de 1 s), cortar a imagem nele e preencher com aplauso real do evento.

## Erros que já cometemos (não repetir)
- Usar POV ou texto na tela quando ele pediu "sem legenda nenhuma".
- Corte sem contexto: começar a fala no meio da ideia. Começar um pouco antes.
- Grade de cinema em vídeo de criança/evento.
- Pausas da fala picotadas e cortes de imagem nas emendas.
- Take com criança cumprimentando errado ou desfocada como destaque.

## Técnica (ambiente cloud)
- Material chega do Mac do Lucas em partes zip de 30 MB:
  - leve: `avconvert --preset Preset640x480`;
  - HD: `avconvert --preset Preset1920x1080`;
  - dividir com `zip -rq -s 30m`.
- Uploads chegam em `/root/.claude/uploads/<sessão>/` com prefixo aleatório (`${b#*-}` remove).
- Juntar as partes: `zip -q -s 0 X.zip --out full.zip && unzip -tq full.zip`.
- zsh no Mac: nunca mandar `rm` com glob (dá "no matches found" e quebra a cadeia `&&`).
- Nome de arquivo com espaço (`judo capcut.MOV`): sempre usar aspas e `find` em vez de glob.
- Transcrição: faster-whisper (small ou medium, int8, CPU) com `word_timestamps=True`.
  - Decodificar o áudio com ffmpeg para numpy (o av.open do faster-whisper quebra).
  - O download do modelo exige os hosts do Hugging Face liberados no ambiente.
- Tremor: phase correlation entre frames, com passa-alta no deslocamento.
- Folhas de contato: frames a 2 fps, 12 colunas, com o tempo escrito em cada quadro, para olhar com o Read.
- HyperFrames (motions): `npm i hyperframes@0.10.22` numa pasta do scratchpad + `npx hyperframes skills update`
  (as skills vão para `~/.claude/skills`). Sempre com `HYPERFRAMES_NO_TELEMETRY=1 DO_NOT_TRACK=1`.
  Testado no cloud: render 1080x1920 30 fps funcionando com o Chrome do sistema e o ffmpeg 6.1.
  O ambiente é temporário: em sessão nova, instalar de novo.


## Regra: b-roll e imagens de apoio (Lucas, 09/12)
- Nunca usar b-roll de banco gratuito (Mixkit, Pexels, Pixabay, Coverr etc.) nos vídeos. Peça ao Lucas para enviar as imagens ou deixe o espaço livre para ele preencher.
- Quando faltar imagem de apoio, só SUGIRA: trecho em segundos, o que mostrar e por que ajuda, em `imagens-de-apoio.md` do projeto.
