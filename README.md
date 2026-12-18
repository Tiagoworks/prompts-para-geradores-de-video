# Prompts para Geradores de Vídeo

Quem gera vídeo com IA conhece o jeito mais rápido de queimar créditos: você pede uma cena simples e o gerador devolve uma mão com seis dedos, troca o rosto do personagem no meio do plano, entorta o letreiro da fachada ou gera fala em inglês quebrado quando você pediu português. No modo imagem para vídeo (I2V), basta redescrever a foto inteira para o motor ignorar a imagem original e inventar outro cenário.

A `prompts-para-geradores-de-video` é uma **Skill Agent** em português do Brasil (padrão aberto `SKILL.md`) que converte pedidos casuais, fotos ou roteiros em prompts de direção cinematográfica calibrados para os motores ativos de geração e edição de vídeo com IA. **Otimizada para economia de janela de contexto (carregamento progressivo).**

**Tipo:** Skill Agent (opera em etapas obrigatórias com gates de validação e carregamento progressivo de referências para economizar janela de contexto).

## Por que gera cenas utilizáveis na primeira tentativa

- **Sem questionário para pedidos naturais:** se você pedir "café caindo em câmera lenta pro meu Reels" ou "comercial de perfume", a skill já aplica padrões práticos de proporção, duração, ritmo e som sem travar o fluxo com perguntas desnecessárias.
- **Execução em etapas com gates e loops:** conduz qualquer pedido (do plano único às sequências multi-cena, decupagens de roteiro e auditorias de defeito) por 3 etapas enxutas com gates binários (`PASS`/`CORRIGIR`) e loops cirúrgicos apenas no plano ou trecho reprovado.
- **Direção óptica e física filmável:** no lugar de adjetivos vazios como `cinematic` ou `hyper-realistic`, o prompt especifica suporte físico (`tripod`, `dolly`, `Steadicam`, `handheld`, `crane`), lente (`24 mm` a `100 mm macro`), paralaxe em primeiro plano, fonte real de luz e ações com peso, inércia e sombra de contato.
- **Áudio nativo sob controle:** em motores com som, organiza até 3 camadas (voz ou SFX ligado à ação visível, som ambiente e trilha opcional) e limita falas em português a 10 a 15 palavras por bloco de 6 a 8 segundos para preservar a sincronia labial. Em motores mudos, omite instruções de áudio e evita negações como `"No music"` onde o modelo só entende fraseado positivo.
- **Respeito ao material de entrada:** em I2V, descreve apenas movimento, câmera e som para preservar geometria e letreiros da foto; em transição de primeiro e último quadro, escreve só a ponte intermediária; em extensão, descreve apenas a próxima batida.
- **Carregamento progressivo e economia de contexto:** organiza os 6 guias principais em `references/` (módulos essenciais, Veo, Kling e Runway) e os 5 guias de motores específicos ou alternativos em `references/sub/`. O agente consulta apenas o arquivo necessário para cada pedido.
- **Parâmetros técnicos separados da prosa:** proporção, duração, resolução, `flow_shift`, `CFG`, frames e modos de interface saem em um bloco **Parâmetros externos**, mantendo o prompt principal limpo para copiar e colar.

## O que você pede e o que recebe

| Pedido | O que a skill entrega |
| :--- | :--- |
| "Faz um prompt de vídeo de café caindo em câmera lenta pro meu Reels" | Prompt visual em inglês (ou PT-BR, se pedido) com lente macro, luz especular, física do líquido em `9:16`, SFX tátil sem música inventada e parâmetros externos prontos. |
| "Quero animar essa foto da fachada da minha loja sem entortar o letreiro" | Prompt enxuto de I2V (35 a 70 palavras) com câmera travada ou push-in mínimo e movimento sutil de ambiente, sem redescrever a fachada. |
| "Cria um prompt de gato cozinhando falando em português com áudio nativo" | Escolha de motor com suporte real a PT-BR, diálogo dentro do limite de palavras para sincronia labial e sintaxe nativa de fala do motor selecionado. |
| "Meu vídeo saiu com a mão torta e o rosto mudou no meio, como corrijo?" | Diagnóstico direto com as causas prováveis, ajustes imediatos e reescrita do prompt mantendo a ideia original. |
| "Transforma esse roteiro de 3 cenas em prompts para Google Veo 3.1" | Bloco de continuidade (frase-âncora de personagem e luz) seguido de 3 planos separados dentro do teto de duração do Veo 3.1. |

## Motores cobertos (versões ativas)

- **Google Veo:** Veo 3.1, Veo 3.1 Fast, Veo 3.1 Lite (Vertex AI GA e Gemini Omni Flash).
- **Kling AI:** Kling 4.0 e Kling 4.0 Flash (até 30 s, áudio em PT-BR e Dolby Vision).
- **Runway:** Gen-4.5, Aleph 2.0 e Act-Two.
- **ByteDance Seedance:** Seedance 2.5 e 2.5-flash (até 30 s e áudio em PT-BR).
- **Alibaba Wan:** Wan 3.0 e Wan 3.0 Prime (até 30 s).
- **MiniMax Hailuo:** MiniMax H3 Max, H3 Max Turbo e H3 Reference.
- **Luma Ray:** Ray 3.2 (HDR/OpenEXR) e Ray 3.14 (Loop/Extend).
- **Meta Muse Video:** cobertura do preview fechado com roteamento automático para alternativas disponíveis em produção.
- **Open-source e alternativos:** Lightricks LTX-2.5, Tencent HunyuanVideo 1.5, Vidu Q4 e Q3 Pro, Pika 2.5, PixVerse V6 e C1.

## Relação com outras skills

Use `prompts-para-geradores-de-video` para geração, animação de foto (I2V), edição, decupagem e conserto de vídeo com IA. Para texto, código, agentes e imagens fixas, use `criador-de-prompts-para-ia`. Para vídeo renderizado por código (HTML, GSAP, FFmpeg ou Three.js), use `criar-videos-por-codigo`. Para roteiros falados prontos, use `copy-de-vendas-e-conversao` (copy comercial) ou `escrita-humana-sem-ia-ptbr` (roteiro editorial em PT-BR).

## Estrutura da skill

```text
prompts-para-geradores-de-video/
├── .gitignore
├── SKILL.md
├── README.md
├── LICENSE
└── references/
    ├── arquetipos-de-prompt.md
    ├── cinematografia-e-som.md
    ├── escolha-de-motor.md
    ├── google-veo.md
    ├── kling-e-runway.md
    ├── workflows-e-erros.md
    └── sub/
        ├── meta-muse-video.md
        ├── minimax-hailuo-e-luma.md
        ├── open-source-e-alternativos.md
        ├── seedance.md
        └── wan.md
```

## Instalação e uso

Funciona apenas com texto, sem scripts ou dependências locais. Baixe `prompts-para-geradores-de-video.zip` na aba Releases e importe pela interface de skills, ou copie a pasta `prompts-para-geradores-de-video/` para o diretório de skills do seu agente:

- **Chats e apps com suporte a Agent Skills (upload do `.zip`):** Claude (Claude.ai), Gemini (web e Chrome), ChatGPT (planos com Skills) e Grok Build
- **Claude Code:** `~/.claude/skills/prompts-para-geradores-de-video` ou `.claude/skills/prompts-para-geradores-de-video`
- **Google Antigravity, Codex, Grok Build, OpenCode, Roo Code e padrão aberto:** `.agents/skills/prompts-para-geradores-de-video`
- **Cursor:** `.cursor/skills/prompts-para-geradores-de-video`
- **GitHub Copilot e VS Code:** `.github/skills/prompts-para-geradores-de-video`
- **Gemini CLI:** `~/.gemini/skills/prompts-para-geradores-de-video` ou `.gemini/skills/prompts-para-geradores-de-video`

Depois de instalar, descreva a cena em português comum, cole o roteiro ou envie o prompt que deu defeito. A skill escolhe o motor quando você não citar um e entrega o prompt pronto para copiar.

## Licença

Distribuído sob a licença MIT por [Tiagoworks](https://github.com/Tiagoworks). Consulte [LICENSE](LICENSE).
