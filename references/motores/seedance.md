# ByteDance Seedance 2.5

Escolha ByteDance Seedance (`Seedance 2.5` e `Seedance 2.5-flash`) para áudio nativo em 11 idiomas (incluindo português), planos de até 30 segundos e amplo suporte a referências multimodais.

## Aviso crítico sobre rostos reais

- O Seedance 2.5 **bloqueia rostos humanos reais sem autorização verificada**. Para rostos reais de clientes ou atores sem autorização na plataforma, use personagem sintético ou direcione para Kling 4.0, Vidu Q4 ou Wan 3.0.

## Referências multimodais (`@Image1`, `@Video1`, `@Audio1`)

- Aceita até 30 imagens, 10 vídeos e 10 áudios, com faixa ideal de precisão entre 1 e 8 imagens e 1 a 5 vídeos ou áudios.
- Padronize sempre as tags no topo do prompt em ordem de entrada (`@Image1`, `@Video1`, `@Audio1`) dizendo exatamente qual atributo extrair e o que descartar (`only face and olive jacket from @Image1, without original background`).
- Ao enviar vários ângulos do mesmo objeto ou sujeito, agrupe explicitamente (`All three images show one lamp. Only one lamp.`) e acrescente trava contra duplicação (`no duplicate character, no twin effect`).

## Ritmo, cortes e áudio nativo em PT-BR

- **Multi-plano:** use blocos contíguos em segundos inteiros (`0-3s`, `3-7s`, `7-15s`) sem lacunas. Para plano contínuo, abra com `One continuous shot, no jump cuts`.
- **Fala em português:** explicite `in Brazilian Portuguese` e use `Personagem (emoção): {fala}` para evitar legendas indesejadas.
- **Trava contra música inventada:** mantenha a política de áudio enxuta no topo e no fechamento listando sinônimos (`No music, BGM, score, soundtrack, synth, or drone; only natural ambience and action sounds`) e marque `Dialogue: None` nos trechos silenciosos, sem deixar esses cabeçalhos sufocarem a prosa cinematográfica.

## Frames vs Omni (mutuamente exclusivos)

- **Modo Frames:** usa `first_frame` e `last_frame` (`ratio: adaptive`), nunca combinado com referências Omni.
- **Modo Omni:** cobre `reference`, `edit` e `extend`. Em `edit`, defina `duration: -1` para manter a duração original. Como `4K` tem latência maior, valide câmera e bloqueio primeiro com `draft: true` (480p).

## Exemplo pronto

> Audio policy: No music, BGM, score, soundtrack, synth, or drone; only natural ambience and action sounds. Reference: use only face and olive jacket from @Image1 without original background; no duplicate character, no twin effect. One continuous shot, no jump cuts. Medium tracking shot on a 35 mm lens gliding beside a cyclist as a blurred iron streetlamp post crosses the foreground edge for crisp parallax. Low late-afternoon sunlight backlights swirling damp leaves and casts long warm highlights across wet brick pavement while she squeezes the handbrakes, the front fork compresses firmly, and her boot plants onto the slick brick with a dark contact shadow. Cyclist (slightly breathless, in Brazilian Portuguese): {Cheguei bem na hora.} SFX: crisp rubber brake squeak, wet tire hiss over brick, firm boot step. Natural street ambience. No music, BGM, score, or soundtrack.

**Parâmetros externos:** variante (`Seedance 2.5` ou `2.5-flash`), `duration` (`4` a `30` s, ou `-1` em `edit`), resolução (`480p`, `720p`, `1080p`, `4K`), `generate_audio` (`true`/`false`), `ratio` (`adaptive` ou fixo), `draft` (prévia 480p antes de 4K), `return_last_frame`, `output_format: mov` (em `edit`/`extend`). Não possui `seed` nem `camera_fixed`.
