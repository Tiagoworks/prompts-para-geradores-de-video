# MiniMax H3 (Hailuo 3) e Luma Ray (3.2 / 3.14)

Escolha MiniMax H3 para comandos de câmera entre colchetes e áudio estéreo nativo; escolha Luma Ray para pipeline de cor VFX/HDR em 16-bit OpenEXR e edição em camadas sem áudio nativo.

## MiniMax H3 (H3 Max, H3 Max Turbo e H3 Reference)

- Estruture em 3 blocos fluidos: referências (`@image1`), sujeito e invariantes visuais, e ação física + câmera + luz motivada + som + restrições no texto (não possui campo de negative prompt).
- **Comandos de câmera entre colchetes:** use sintaxe oficial como `[Push in]`, `[Pan right]` ou `[Truck left, Pan right]` (até 3 comandos compatíveis simultâneos; nunca combine opostos como `[Push in, Pull out]`). Colchetes separados em sequência encadeiam movimentos.
- **Armadilha do `"then"`:** encadear ações com `"then"` dispara cortes indesejados. Para plano único, declare `One continuous shot, no cuts`.
- **Variantes e limites:** use `H3 Max` para entrega final (`1080p`), `H3 Max Turbo` para rascunhos rápidos (`768p`/`1080p`) e `H3 Reference` para consistência em até `2K`/`4K`. Aceita até 12 anexos (9 imagens, 3 vídeos, 3 áudios); keyframes e referências são mutuamente exclusivos. O áudio estéreo nativo tende a sair baixo, portanto descreva o foley com clareza e proíba música/diálogo quando indesejados.

## Luma Ray (Ray 3.2 e Ray 3.14)

- **Vídeo totalmente mudo em T2V e I2V:** nunca escreva falas, SFX ou `"No music"` (Modify e Reframe apenas preservam o áudio do vídeo original).
- Escreva em fraseado **estritamente positivo** com cerca de **90 a 110 palavras** (limite máximo da plataforma de 6.000 caracteres). Use verbos já no meio da ação (`striding`, nunca `begins to run`), detalhe física secundária e corte palavras-gatilho artificiais (`"vibrant"`, `"whimsical"`, `"hyper-realistic"`).
- **Pipeline VFX, HDR e Layers:** Ray 3.2 oferece `HDR 16-bit` com exportação `OpenEXR ACES` (linear `ACES2065-1`: não aplique LUT de câmera, use transformada Rec.709 ou Rec.2020 PQ; exige HDR ativo com custo triplicado e **não funciona no Modify Video**), `Character Reference`, `Layers` (edição em camadas) e até 16 keyframes em I2V (64 no Modify Video V2). No Modify Video V2, descreva positivamente o estado final desejado sem verbos como `remove` ou `replace`.
- **Escolha entre variantes:** `Ray 3.2` para HDR/EXR e Character Reference (sem Loop/Extend); `Ray 3.14` para `1080p` nativo, Seamless Loop e Extend de 5 s (sem EXR/Character Reference).

## Exemplos prontos

**MiniMax H3 (colchetes de câmera, paralaxe e foley consistente):**
> Keep face and matte yellow raincoat from @image1. One continuous shot, no cuts. Medium shot on a 35 mm lens rising past the blurred edge of a parked scooter mirror in the lower foreground for clear parallax. A courier stands under steady night rain on a neon-lit crosswalk, wet fingers pulling his helmet chinstrap taut until the buckle clicks while rainwater runs off the glossy visor and beads down the stiff raincoat folds, faint breath vapor drifting in cool air. [Push in, Pedestal up] slowly as cyan and amber signage reflects across slick asphalt. Clear stereo sound of steady rain tapping plastic visor and wet tires hissing over pavement, no music, no dialogue.

**Luma Ray 3.2 (mudo, ~100 palavras, verbo em curso e paralaxe real):**
> Medium wide tracking shot on a 35 mm anamorphic lens gliding low beside a trail runner striding firmly along a misty coastal ridge at sunrise. Out-of-focus windblown coastal grass sweeps across the lower foreground edge, accentuating crisp parallax and oval bokeh as her shoulders pump in steady rhythm and each heel strike compresses into damp earth, kicking fine arcs of loose gravel and dust behind her shoes. Her dark technical windbreaker ripples briskly against the sea breeze while low golden rim light cuts through drifting fog, carving warm highlights along her back and dark textured granite rocks with deep natural shadows preserved across the cliffside.

**Parâmetros externos:**
- **MiniMax H3:** variante (`H3 Max`, `H3 Max Turbo`, `H3 Reference`), duração (`4` a `15` s), resolução (`768p`, `1080p`, `2K`, `4K`), proporções (`9:16`, `3:4`, `1:1`, `4:3`, `16:9`, `21:9`), anexos (até 12) ou `keyframes`. Sem Negative Prompt.
- **Luma Ray:** variante (`Ray 3.2` T2V `5/10` s ou I2V `5` s; `Ray 3.14` `1080p` Loop/Extend `5` s), `HDR 16-bit / OpenEXR ACES`, `Layers`, `seed`, `keyframes`, `Motion` (`1-9`) e `Structure` (`1-9`) no Modify Video V2. Sem Negative Prompt e sem áudio nativo.
