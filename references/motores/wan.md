# Alibaba Wan 3.0

Escolha Alibaba Wan (`Wan 3.0` e `Wan 3.0 Prime`) para referências multimodais sem `@`, clonagem de timbre de voz, planos de até 30 segundos a 30 fps e controle preciso de cortes.

## Referências e travamento de sujeito

- Referencie ativos sem `@`: `Image 1`, `Video 1`, `Audio 1` (até 10 imagens, 5 vídeos, 5 áudios e 1 `file` ou `link`). Limite de imagem: JPG, PNG ou WebP até 20 MB (300 a 6000 px por lado).
- Abra com `Subject locking:` enxuto listando o que preservar e o que descartar, e feche com restrição curta no texto contra troca de rosto ou duplicação.
- Ao enviar grades de storyboard em 1 imagem, avise `do not animate storyboard grid as single image`.
- **Armadilha de `prompt_extend`:** deixe `prompt_extend: false` em prompts técnicos detalhados para o modelo não reescrever suas travas de câmera e `Subject locking:`; use `true` apenas em ideias muito curtas ou ao anexar `file`/`link`.

## Cortes, plano único e áudio

- Para multi-plano, use blocos de 2 a 5 s (`Shot 1 [0-3s]`, `Shot 2 [3-7s]`, podendo marcar diálogos por faixa como `0-8s: ...` e fechar com `Sound: ...`). Para plano único, abra com `Generate single shot, absolutely no hard cuts.` Imobilidade é um comando válido.
- O Wan tende a inventar diálogo e música se o prompt ficar omisso: declare `No dialogue. No voiceover. No background music.` sempre que quiser silêncio vocal ou sem trilha.
- Para voz em português com alta fidelidade, combine `Voice timbre references Audio 1` com `Lip sync` no modo Omni.

## Restrição crítica: Frames vs Omni

- Os modos Frames (`first_frame`/`last_frame`) e Omni (`reference_*`) são mutuamente exclusivos, e Frames não aceita `driving_audio`.
- Nunca combine `discarding the original backdrop` com `First frame: Use Image 1 as the first frame` quando a foto original tiver outro cenário (isso gera morphing imediato no quadro 2). Use `First frame: Use Image 1` somente quando a foto já estiver no cenário final; para trocar o cenário mantendo o rosto, use apenas `Subject locking:` no modo Omni.

## Exemplo pronto

> Generate single shot, absolutely no hard cuts. Subject locking: keep face, thin silver glasses, and charcoal knit sweater from Image 1 while placing the subject inside a quiet timber-paneled library, discarding the original studio backdrop. Voice timbre references Audio 1 with natural lip sync. Medium close-up on a 50 mm lens with a locked-off tripod camera and soft 45-degree northern window light grazing one side of the face against deep bookshelves in shadow. The speaker leans forward slightly to emphasize a point, blinks naturally, and lifts one corner of a thick cream page with dry fingertips, turning it smoothly onto the wooden desk. Sound: crisp paper rustle and dry, hushed library room tone. No background music. Avoid face swap, duplicate subjects, or distorted fingers.

**Parâmetros externos:** variante (`Wan 3.0` ou `Wan 3.0 Prime`), duração (`2` a `30` s; com `reference_video`, entrada + saída não passa de 30 s), resolução (`480P`, `720P`, `1080P` a 30 fps), `ratio` (`adaptive`, `16:9`, `9:16`, `1:1`), `audio` (`true`/`false`), `prompt_extend` (`false` em prompts detalhados), `seed`.
