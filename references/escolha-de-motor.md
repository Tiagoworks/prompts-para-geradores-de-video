# Escolha Rápida de Motor

Use esta matriz quando o usuário não citar um motor específico ou perguntar qual gerador escolher. Escolha 1 motor primário, explique o motivo em meia linha e carregue o guia correspondente em `references/` (motores principais) ou `references/sub/` (motores especializados).

## Matriz por objetivo do pedido

| Objetivo principal | Motor primário | Alternativa imediata | Ponto crítico de atenção |
| :--- | :--- | :--- | :--- |
| **Fala nativa em português (PT-BR)** | Seedance 2.5 ou Kling 4.0 | Google Veo 3.1 (Vertex/GA) | Evitar Vidu (só EN/ZH/JA) e motores mudos (Runway Gen-4.5, Luma Ray) |
| **Comercial, produto ou Reels rápido** | Kling 4.0 ou Google Veo 3.1 | Seedance 2.5 | Em Reels/TikTok, bloquear música inventada para o criador usar áudio da plataforma |
| **Multi-plano nativo (até 30 s)** | Kling 4.0 ou Seedance 2.5 | Alibaba Wan 3.0 | Usar blocos contíguos de 2 a 5 s ou Custom Multi-Shot |
| **I2V limpo e controlado** | Runway Gen-4.5 ou Kling 4.0 | Google Veo 3.1 ou Luma Ray 3.2 | Runway e Luma são mudos e exigem fraseado estritamente positivo |
| **Edição cirúrgica de vídeo existente** | Runway Aleph 2.0 (até 30 s, 1080p) | Luma Modify Video V2 ou Seedance Omni | Luma exige estado final positivo (sem `remove`/`replace`); Aleph é mudo |
| **VFX, HDR e color grading** | Luma Ray 3.2 (16-bit OpenEXR ACES) | Kling 4.0 (10-bit HDR / Dolby Vision) | Luma é mudo e EXR não funciona em Modify Video |
| **Consistência forte de rosto e personagem** | Vidu Q4 (I2V/Ref até 15 imagens) ou Kling 4.0 | Wan 3.0 ou Runway Act-Two (atuação) | Seedance bloqueia rostos humanos reais sem autorização; Vidu Q4 não tem T2V |
| **Pipeline local / open-weights** | Lightricks LTX-2.5 (com áudio nativo) | HunyuanVideo 1.5 (mudo, texto 3D) | LTX exige resolução múltipla de 32 (`1920x1088`); Hunyuan exclui UE/UK/KR |
| **Efeitos rápidos ou ação estilizada** | PixVerse V6/C1 | Pika 2.5 | V6 para multi-plano narrativo; C1 para ação rápida; Pika para efeitos prontos |

## Mapa de áudio nativo e português

- **Suportam PT-BR nativo:** Seedance 2.5 (`Personagem (emoção): {fala}`), Kling 4.0 (`Personagem (tom): fala`, estéreo 2 canais) e Google Veo 3.1 (`sujeito says: fala` sem aspas). Sempre explicite `in Brazilian Portuguese` no prompt em inglês.
- **Áudio nativo sem português garantido:** Vidu Q4 / Q3 Pro (EN/ZH/JA), Wan 3.0 (prefira `reference_audio` + `Lip sync` para PT-BR), MiniMax H3 e LTX-2.5 (melhor em inglês).
- **Motores mudos (sem áudio nativo):** Runway Gen-4.5, Runway Aleph 2.0, Luma Ray 3.2 / 3.14 e HunyuanVideo 1.5. Nunca polua prompts desses motores com blocos de diálogo, SFX ou `"No music"`.
- **Preview fechado (não recomendar como produção hoje):** Meta Muse Video ainda está em preview inicial sem API pública oficial; se o usuário precisar gerar agora, direcione para Veo 3.1, Seedance 2.5 ou Kling 4.0.
