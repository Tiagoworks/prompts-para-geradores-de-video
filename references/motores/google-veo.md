# Google Veo (Veo 3.1)

Escolha Google Veo para vídeo com áudio nativo integrado e alta aderência cinematográfica. Em produção, direcione sempre para os modelos GA na Vertex AI (`Veo 3.1`, `Veo 3.1 Fast`, `Veo 3.1 Lite`) ou para `Gemini Omni Flash`, evitando endpoints Preview descontinuados.

## Fórmula, densidade e câmera

- Estruture em prosa contínua fluida na ordem: enquadramento e câmera, sujeito, ação física, cenário, iluminação motivada e fechamento com frases separadas de áudio.
- **Densidade calibrada:** 40 a 75 palavras para I2V ou planos curtos de 4 s sem diálogo; 75 a 130 palavras para T2V de 6 a 8 s com física, luz motivada e áudio em 3 camadas. Escreva a direção visual em inglês e mantenha falas em português (`in Brazilian Portuguese`).
- Defina 1 escala de plano, 1 movimento coerente (movimentos compostos naturais como `slow dolly-in with gentle rack focus` funcionam bem; nunca use movimentos conflitantes ou em zigue-zague) e 1 lente com paralaxe real em primeiro plano.

## Áudio nativo (sempre ativo)

- Identifique quem fala por traço visual concreto (`the barista in the green apron`), nunca por pronome vago.
- **Evite aspas na fala:** use dois-pontos sem aspas para impedir legendas indesejadas na tela. Se precisar usar aspas, acrescente `no subtitles`.
- Limite a fala a até 15 palavras em um plano de 8 s. Vincule cada `SFX:` a uma ação realmente visível no quadro, descreva o `Ambient noise:` e feche com `No music` ou `No dialogue` quando não quiser trilha ou voz. Nunca combine som ambiente intenso com `dead silence`.

## Fluxos avançados e pegadinhas de API

- **I2V e primeiro/último quadro:** anime imagens a partir de 720p sem redescrever a aparência já visível. Com `image` e `lastFrame`, descreva apenas a ponte intermediária.
- **Referências (`referenceImages`):** aceita até 3 imagens de `asset` (personagem, objeto ou cenário). O `Veo 3.1 Lite` não suporta `referenceImages`, não faz extensão de vídeo e limita a saída a `1080p` (sem `4k`).
- **Extensão de vídeo:** soma 7 s por chamada (até 20 extensões), aceita apenas vídeo gerado anteriormente pelo próprio Veo e fica travada em `720p`. A continuidade vocal quebra se o último segundo do clipe anterior estiver silencioso.
- **Pegadinha de `personGeneration`:** use `allow_all` em T2V e extensão; em I2V, `lastFrame` e `referenceImages`, o valor aceito pela API é `allow_adult`.
- **`negativePrompt`:** atua apenas no visual (termos secos sem `"no"` ou `"don't"`); bloqueios de som e legendas (`No music`, `no subtitles`) devem permanecer na prosa principal.

## Exemplo pronto

> Medium tracking shot on a 50 mm lens gliding slowly past a blurred stack of ceramic cups on the left edge of the counter for natural parallax. A barista in a dark green canvas apron tilts a stainless pitcher, pouring a thick glossy ribbon of steamed milk into an espresso cup, then sets the cup gently onto the scratched oak counter with a dark contact shadow. Soft 45-degree morning sunlight from a tall street window cuts through rising steam and rim-lights her knuckles. She lifts her gaze and speaks in Brazilian Portuguese in a warm, unhurried voice: Seu latte de aveia está pronto. SFX: soft liquid pour into porcelain followed by a crisp ceramic tap on wood. Ambient noise: quiet morning cafe murmur. No music, no subtitles.

**Parâmetros externos:** variante (`Veo 3.1`, `Veo 3.1 Fast` ou `Veo 3.1 Lite`), `aspectRatio` (`16:9` ou `9:16`, sem quadrado e fora da prosa), `resolution` (`720p`, `1080p` ou `4k`), `durationSeconds` (`4`, `6` ou `8`; obrigatório `8` para `1080p`, `4k`, referências ou extensão), 24 fps fixos, `personGeneration` (`allow_all` ou `allow_adult`), `negativePrompt` (apenas termos visuais secos).
