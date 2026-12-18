# Kling AI (4.0) e Runway (Gen-4.5 / Aleph 2.0 / Act-Two)

Escolha Kling 4.0 para planos de até 30 s, áudio estéreo nativo em português, multi-plano e Dolby Vision; escolha Runway para vídeo mudo com controle incremental positivo, edição cirúrgica em 1080p e transferência de atuação.

## Kling AI (Kling 4.0 e Kling 4.0 Flash)

- Escreva como direção de curta-metragem cobrindo câmera com paralaxe, ação física com peso, cenário, iluminação motivada e som. Suporta planos contínuos ou multi-plano de **3 a 30 segundos**.
- Marque viradas de ritmo por segundo (`At the 4th second...`) e, para plano-sequência sem cortes, abra com `One continuous long take without any cuts`.
- **Multi-Shot e Multi-Keyframes:** aceita corte automático, `Custom Multi-Shot` (`Shot 1`, `Shot 2`) e até **10 keyframes** para conduzir transições longas.
- **Omni Reference e Elements:** aceita até **15 ativos** (até 10 imagens, 5 vídeos somando 30 s, 7 Elements com até 3 em vídeo) e áudio de referência exclusivo para voz. **Regra crítica:** quando um Element já tiver timbre de voz vinculado, nunca redescreva o tom de voz no prompt para não gerar conflito vocal.
- **Áudio nativo em português:** o Kling 4.0 suporta **português nativamente** (além de EN, ZH, JA, KO, ES, DE, FR e HI) com áudio estéreo de 2 canais e múltiplos falantes (`Personagem (tom): fala`). Declare explicitamente `No background music` quando quiser apenas voz e foley.

## Runway (Gen-4.5, Aleph 2.0 e Act-Two)

- **Vídeo mudo em Gen-4.5 e Aleph 2.0:** esses dois modelos não geram áudio nativo (apenas `Act-Two` trabalha com voz e atuação). Nunca inclua blocos de som, SFX nem `"No music"` nesses prompts.
- **Fraseado estritamente positivo e incremental:** comece pelo movimento essencial e adicione camadas limpas. Nunca escreva negações (`"no camera movement"` causa o oposto); use `locked-off tripod camera, camera remains still`.
- **I2V (Gen-4.5):** jamais redescreva roupas ou rosto que já estão no primeiro quadro. Refira-se a `the subject` ou posição espacial (`the subject on the left`) e concentre-se em peso corporal, luz e física secundária.
- **Aleph 2.0 (edição de vídeo):** edita clipes de **2 a 30 segundos em 1080p** (inclusive vídeos multi-plano), com prévia no **Edit Studio** antes do render. Use verbos diretos (`add`, `remove`, `change`, `replace`, `re-light`, `re-style`) + alvo + interação com luz/sombra + preservação do restante.
- **Act-Two (atuação):** transfere vídeo guia de 3 a 30 s (recomendado enquadramento **da cintura para cima / waist-up**) para 1 personagem; sobre imagem controla corpo e ambiente, sobre vídeo controla apenas o rosto. Referencie ativos com `@[Image 1]`, `@[Audio 1]` ou `@nome_salvo`.

## Exemplos prontos

**Kling 4.0 (plano único com física, paralaxe e áudio nativo):**
> One continuous long take without any cuts. Medium shot on a 50 mm lens with a slow dolly-in gliding past a blurred bisque clay vase on the right foreground edge. A ceramicist in a heavy linen apron presses both thumbs firmly into a spinning wet stoneware bowl as thin pale slip ribbons down her wrists, lit by soft 45-degree side daylight from tall studio windows with crisp specular highlights on the wet clay. At the 4th second, she eases pressure off the foot pedal, slows the wheel to a steady crawl, and wipes a stray strand of hair with the back of her wrist. SFX: low electric hum of the wheel slowing down and soft wet friction of palms against clay. Quiet sunlit studio ambience, no background music, no dialogue.

**Runway Gen-4.5 (I2V mudo estritamente positivo):**
> Locked-off tripod camera, camera remains still. The subject on the left exhales slowly as his shoulders drop half an inch, turning his head smoothly toward the rain-streaked window while cool silver reflections from sliding raindrops travel across his cheekbone and brow. His eyes follow a single water trail down the glass as a thin ribbon of steam curls upward from the mug resting on the wooden table.

**Parâmetros externos:**
- **Kling 4.0 / 4.0 Flash:** duração (`3` a `30` s), resolução (`1080p`, `4K`), `10-bit HDR` / `Dolby Vision`, proporções (incluindo `16:9`, `9:16`, `21:9`), `Omni Reference`, `Multi-keyframes`, `Negative Prompt` (útil para mãos e macro).
- **Runway:** Gen-4.5 (`4-8` s ou `5/10` s em `720p` + `Upscale 4K`); Aleph 2.0 (`2-30` s em `1080p`, `Edit Studio`); proporções (`16:9`, `9:16`, `1:1`, `4:3`, `3:4`, `21:9`), `Fixed Seed`, `Facial Expressiveness` (padrão `3` no Act-Two). Sem campo de Negative Prompt.
