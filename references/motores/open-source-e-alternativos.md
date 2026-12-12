# Motores Open-Source e Alternativos

Aplique estas regras para pipelines locais (`LTX-2.5` e `HunyuanVideo 1.5`) e plataformas ágeis de consistência e efeitos (`Vidu Q4 / Q3 Pro`, `Pika 2.5` e `PixVerse V6 / C1`).

## Lightricks LTX-2.5 (local / open-weights)

- Escreva em 1 único parágrafo contínuo no presente (4 a 8 frases, abaixo de 200 palavras), trocando emoções abstratas por sinais físicos filmáveis. Suporta áudio nativo (falas **entre aspas**), audio-to-video, lip sync e sequências multi-plano de 2 a 4 cortes (até 20 s / 4K no tier Fast).
- **Pegadinhas rígidas de parâmetros:** largura e altura devem ser múltiplos de **32** (`1920x1080` falha; use **`1920x1088`** em 16:9 ou **`1088x1920`** em 9:16) e quadros em `8n + 1` (`97`, `121`, `161`). No modelo `dev`, use Multimodal Guider CFG (vídeo ~`3.0`, áudio ~`7.0`), STG e `rescale`. Na receita `distilled` em dois estágios, rode 8 steps em meia resolução + upscale latente 2x + 3 steps em resolução cheia com CFG `1.0`. Opcionalmente use o enhancer `Gemma 4 E2B-it`.

## Tencent HunyuanVideo 1.5 (local / open-weights)

- Fórmula fluida: sujeito, movimento, cena, plano, câmera, luz, estilo e atmosfera, encadeando ações com `First..., then..., finally...`. Gera **vídeo mudo** (nunca coloque bloco de áudio), entende inglês e chinês e renderiza texto 3D nativo em cena.
- **Hardware, parâmetros e licença:** roda a partir de `14 GB` de VRAM com offloading e oferece super-resolução nativa para `1080p`. **`flow_shift`** crítico: `5.0` (480p), `9.0` (720p T2V) e `7.0` (720p I2V). Use `CFG 6.0` e `30-50` steps no modelo base, ou `CFG 1.0` e `8-12` steps no `step-distilled`. A `Tencent Hunyuan Community License` não é válida na UE, Reino Unido e Coreia do Sul.

## Vidu Q4 e Vidu Q3 Pro

- **Vidu Q4 (I2V e referência-para-vídeo, sem T2V):** aceita até **15 imagens de referência** (`@subject1`, `@subject2`...), até **3 referências de voz** e saída **4K 10-bit**. Delegue 100% da aparência às referências sem redescrever o sujeito; descreva apenas ação, cenário e luz.
- **Vidu Q3 Pro:** use quando precisar de **T2V** (até 16 s). Áudio nativo cobre inglês, chinês e japonês (**não suporta português nativo**; para PT-BR, gere sem voz e use Lip Sync externo).

## Pika 2.5 e PixVerse (V6 e C1)

- **Pika 2.5:** prompts enxutos (5 a 10 s) com 1 verbo claro; forte em efeitos rápidos e trocas pontuais (`Pikaffects`, `Pikaframes`, `Pikaswaps`, `Modify Region`), com menor consistência facial em multi-plano.
- **PixVerse:** `V6` para multi-plano narrativo (até 15 s em 1080p, 8 proporções incluindo `21:9`, áudio nativo com BGM/SFX) e `C1` para ação rápida. Em múltiplas referências, escreva `@nome ` com espaço obrigatório após o identificador.

## Exemplos prontos

**LTX-2.5 (parágrafo único, sinais físicos, paralaxe e fala entre aspas):**
> Medium shot on a 50 mm lens pushing slowly past the blurred edge of a raised car hood in the foreground inside a dim garage where a cool overhead fluorescent tube hums against a sharp shaft of late afternoon sun from the open bay door. A mechanic with heavy eyelids, slouched shoulders, and grease streaked across his temple wipes oil from his knuckles with a red cotton rag. He exhales sharply, drops the heavy rag onto the steel workbench with a dull thud, and raises his eyes saying "That belt won't survive another hundred miles." Faint hum of fluorescent light and quiet garage ambience, no music.

**HunyuanVideo 1.5 (mudo, encadeamento temporal):**
> Medium wide tracking shot on a 35 mm lens moving smoothly past wet glass storefront mullions in the foreground. First, a courier in a navy parka steps onto a rain-slick avenue illuminated by warm amber neon signage spelling "OPEN 24H" in glowing 3D letters overhead; then, he shifts a damp cardboard parcel onto one hip as headlights sweep across puddles; finally, he pushes open the heavy glass door as mist drifts inside.

**Vidu Q4 (referência pura sem redescrever sujeito):**
> Medium close-up on an 85 mm lens with a gentle dolly-in past blurred café window foliage. @subject1 leans over a dark marble bistro table lit by crisp side morning sunlight, lifts a small white porcelain espresso cup with steady fingers, and turns calmly toward the sunlit street outside.

**Parâmetros externos:**
- **LTX-2.5:** resolução múltipla de `32` (`1920x1088`), frames `8n + 1`, `CFG` (vídeo `3.0` / áudio `7.0` dev; `1.0` distilled 8+3 steps), `STG`, `rescale`.
- **HunyuanVideo 1.5:** `CFG` (`6.0` base / `1.0` distilled), `30-50` steps (`8-12` step-distilled), `flow_shift` (`5.0` 480p, `9.0` 720p T2V, `7.0` 720p I2V), `14 GB` VRAM mín.
- **Vidu Q4 / Q3 Pro:** `@subject{id}` (até 15 refs no Q4), até 3 `VoiceId`, `movement_amplitude`, `4K 10-bit` (Q4) ou até `16` s (Q3 Pro). Sem PT-BR nativo.
- **Pika 2.5 / PixVerse:** `5-10` s, `Pikaffects`/`Pikaframes`/`Pikaswaps`/`Modify Region` (Pika); `V6` (`15` s `1080p`) / `C1`, `camera_movement`, `template_id`, `audio: true` (PixVerse).
