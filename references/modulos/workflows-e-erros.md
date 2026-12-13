# Workflows de Produção, Continuidade e Correção de Erros

Siga este guia transversal para manter consistência visual entre planos, decupar roteiros, escolher o fluxo certo e corrigir defeitos reais em vídeo com IA.

## 1. Estratégia de produção: imagem-âncora primeiro

- Para qualquer projeto com mais de 1 plano, gere primeiro as âncoras estáticas (folha de personagem em 2 a 4 ângulos, placas de cenário e paleta de luz) antes de animar (para escrever o prompt dessas imagens estáticas, delegue para `criador-de-prompts-para-ia`). Texto puro raramente mantém rosto, figurino e cenário idênticos entre vários clipes.
- Quando trabalhar só com texto em múltiplos planos, copie exatamente a mesma **frase-âncora fixa** (idade, traços faciais, roupa exata, paleta e fonte de luz) em todos os planos, sem parafrasear.
  - **Modelo de frase-âncora:** `Woman in her early 30s, shoulder-length dark curly hair tied halfway back, matte olive utility jacket over a cream ribbed tee, small gold hoop earrings, lit by soft 45-degree overcast daylight.`

## 2. Regras por tipo de fluxo

- **I2V (animar foto):** nunca redescreva roupas, rosto ou cenário já presentes na imagem. Foque 100% em movimento do sujeito, física secundária, câmera e áudio (nos motores com áudio). Limpe borrões de movimento da foto base antes de animar.
  - **Se o usuário só disser "anima essa foto" sem indicar movimento:** aplique 1 dos 3 movimentos seguros padrão conforme a cena: (1) `locked-off tripod` com vida ambiente (vapor, folhas, reflexos, piscar e respiração); (2) `subtle slow push-in` sobre retrato ou produto; (3) paralaxe lateral mínima sem cruzar texto ou fachadas.
- **Primeiro e Último Quadro:** gere o quadro final editando o quadro inicial para travar lente, cor e proporções. No prompt de vídeo, descreva somente a ponte física intermediária.
- **Extensão de vídeo:** termine o clipe base ainda no meio de um movimento (nunca congelado). No prompt da extensão, descreva apenas a próxima batida e reancore a referência original do Plano 1 contra deriva de rosto e cor.
- **Edição de vídeo (In-Context Edit):** estruture em 4 partes diretas: verbo de edição (`add`, `remove`, `replace`, `re-light`), alvo espacial exato, resultado físico observável (com sombra de contato e oclusão) e cláusula de preservação do restante. Mude 1 variável por passagem. **Exceção:** no Luma Modify Video V2, descreva positivamente o estado final desejado sem verbos como `remove` ou `replace`.
- **Multi-plano e diálogos:** mantenha linha de olhar consistente e respeite a regra dos 180 graus entre campo e contracampo. Evite dois personagens em contato físico apertado no mesmo plano aberto; separe em planos de 3 a 5 s.

## 3. Decupagem de roteiro em planos

1. Quebre cada cena do roteiro em planos compatíveis com o teto real do motor escolhido (4 a 8 s para máxima estabilidade; blocos contíguos de 2 a 5 s em motores multi-plano de até 30 s).
2. Fatie falas longas em blocos naturais de 10 a 15 palavras a cada 6 a 8 s, nunca cortando no meio de uma ideia.
3. Numere claramente (`Plano 1`, `Plano 2`...), mantendo a frase-âncora idêntica e variando apenas escala de plano, ação e batida de fala.

## 4. Diagnóstico rápido de defeitos

- **Dolly virou zoom plano:** faltou referência espacial. Adicione um elemento desfocado em primeiro plano (moldura, folha, ombro, poste) cruzando a borda da lente.
- **Corte indesejado no meio do plano:** excesso de ações encadeadas com `"then"` (comum em MiniMax e motores narrativos; exceção: HunyuanVideo 1.5 aceita `First..., then..., finally...`) ou salto brusco de escala. Reduza para 1 ação contínua e abra com `one continuous shot, no cuts`.
- **Rosto mudando no meio do plano (identity drift intra-clipe):** rotação rápida de cabeça, mudança brusca de luz ou rosto pequeno demais no quadro. Reduza o giro facial para até 45 graus, mantenha luz estável, aproxime o enquadramento (`MCU`/`MS`) e ancore com imagem de referência ou I2V.
- **Personagem duplicado (efeito gêmeo) com várias fotos:** o motor tratou ângulos diferentes como pessoas distintas. Agrupe explicitamente todas as fotos como 1 único sujeito e adicione trava contra duplicação.
- **Letreiros, placas ou logotipos derretendo em I2V:** câmera rápida ou órbita sobre texto pequeno. Trave a câmera (`locked-off tripod`) ou use `very slow push-in`, animando apenas luz, reflexos, folhas ou movimento secundário ao fundo.
- **Legendas automáticas indesejadas na tela:** aspas na fala dispararam texto na imagem. Use a sintaxe sem aspas do motor (dois-pontos no Veo, `{fala}` no Seedance) e acrescente `no subtitles`. **Exceção:** o LTX-2.5 usa aspas para fala.
- **Fala em português saindo em inglês ou com sotaque estranho:** motor sem PT-BR nativo (como Vidu) ou falta de marcação explícita de idioma. Explicite `in Brazilian Portuguese` antes da fala e use Seedance 2.5, Kling 4.0 ou Veo 3.1 (ou gere áudio externo + Lip Sync).
- **Música ou fala inventada em cena silenciosa:** motores com áudio nativo preenchem silêncio quando o prompt fica omisso. Proíba explicitamente música e diálogo e descreva o som ambiente real (nunca adicione essas proibições em motores mudos como Runway Gen-4.5 ou Luma Ray).
- **Mãos deformadas ou física derretendo:** velocidade excessiva ou objetos demais se movendo juntos. Reduza para batidas contáveis com peso, resistência e sombra de contato, e corte adjetivos vazios como `hyper-realistic`.
