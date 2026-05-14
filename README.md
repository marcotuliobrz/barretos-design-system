# Barretos Country / GR Group — Design System Skill

Sistema visual aprovado para todos os produtos digitais da GR Group. Use esta skill quando for gerar **landing pages**, **emails**, **banners** ou **qualquer UI** das marcas Barretos Country Thermas, GR Hotels, GR Ticket, GR Marketing.

## Conteúdo

| Arquivo | Descrição |
|---|---|
| **SKILL.md** | Skill principal — tokens, motion, componentes, padrões, anti-patterns, checklist. Funciona em qualquer LLM. |
| **landing-template.html** | Boilerplate completo de landing page (1 arquivo único, abre no navegador). Hero cinematográfico + welcome + stats + áreas + footer. Reveal e parallax inclusos. |
| **email-template.html** | Boilerplate de email transacional (table-based, inline styles). Hero + resumo de pedido + 3 destaques + footer. Compatível Gmail/Outlook/Apple Mail. |
| **README.md** | Este arquivo — instruções de instalação por plataforma. |

## Instalação por plataforma

### Claude Code (recomendado)

**Opção A — escopo de projeto** (já está aqui):
A pasta `skills/barretos-design/` no projeto é descoberta automaticamente em conversas que rodam dentro deste diretório.

**Opção B — escopo global** (para usar em qualquer projeto):
```bash
mkdir -p ~/.claude/skills/barretos-design
cp -r skills/barretos-design/* ~/.claude/skills/barretos-design/
```
Depois reinicie o Claude Code. A skill aparece na lista de skills disponíveis e é ativada quando você pede algo da GR Group.

**Ativação manual**:
> "Use a skill barretos-design para gerar uma landing page de campanha de inverno."

### Codex CLI / Codex Web

Codex lê arquivos `AGENTS.md` ou prompts colados:

**Opção A** — copiar para o repo destino:
```bash
cp skills/barretos-design/SKILL.md AGENTS.md
```
Codex passa AGENTS.md no contexto automaticamente.

**Opção B** — no prompt:
> "Aplique o design system contido em SKILL.md (cole conteúdo). Gere [peça] respeitando tokens, componentes e anti-patterns."

### Gemini CLI

```bash
mkdir -p ~/.gemini/skills/barretos-design
cp -r skills/barretos-design/* ~/.gemini/skills/barretos-design/
```

Ative na sessão:
> "Activate skill barretos-design"

Ou referencie no `~/.gemini/GEMINI.md`:
```markdown
## Active skills
- barretos-design (em ~/.gemini/skills/barretos-design/SKILL.md)
```

### ChatGPT (Custom GPT ou Projects)

**Custom GPT**:
1. Crie um novo GPT
2. Em **Instructions**, cole o conteúdo completo de `SKILL.md`
3. Em **Knowledge**, faça upload de `landing-template.html` e `email-template.html`
4. Nomeie: "GR Group Design System"

**Projects (ChatGPT Plus/Team)**:
1. Crie um Project chamado "GR Group / Barretos"
2. Em **Instructions** do projeto, cole SKILL.md
3. Em **Files**, suba os 2 templates HTML
4. Toda conversa do projeto vai aplicar a skill

**Conversa avulsa**:
Cole o conteúdo de SKILL.md como primeira mensagem, depois faça o pedido.

### Cursor / Windsurf / outros IDEs com AI

Coloque `SKILL.md` na raiz do projeto como `.cursorrules` ou similar arquivo de regras. Os IDEs leem automaticamente.

## Como pedir (prompts prontos)

**Landing page nova**:
> Crie uma landing page para a campanha "Verão no Thermas 2027" seguindo a skill barretos-design. Hero com foto da piscina principal, headline em 3 linhas com cascade, CTAs primário+glass, marquee na base. 6 seções: welcome, stats, áreas, processo, galeria, FAQ. Footer profissional 4 colunas.

**Email transacional**:
> Email de confirmação de compra de ingresso usando a skill barretos-design (email-template.html como base). Variáveis: nome do cliente, código de venda 14 dígitos, data da visita, lista de ingressos com preço, total em Geist Mono laranja. CTA "Baixar ingressos" primary.

**Componente isolado**:
> Card de produto seguindo a skill barretos-design para mostrar "Day Use Premium" com foto, preço R$ 299,90 em mono laranja, badge "Mais vendido" no canto, hover lift -3px.

**Ajustar peça existente**:
> Refatore o HTML/CSS abaixo para seguir a skill barretos-design — trocar fontes para Switzer/Geist Mono, cores pros tokens, botões pra pill, etc. Não mudar a estrutura semântica nem o conteúdo.

## Atualizando a skill

Sempre que o design system evoluir (cor nova, motion novo, componente novo) atualize:

1. `SKILL.md` (este diretório)
2. Os 2 templates HTML pra manter sincronizado
3. Bump da versão no rodapé do SKILL.md (semver `MAJOR.MINOR`)
4. Replicar para os destinos onde a skill está instalada (`~/.claude/skills/`, `~/.gemini/skills/`, Custom GPT, etc.)

Para projetos da GR Group que usam React + Vite (como o próprio GR Ticket), o `DESIGN_SYSTEM.md` na raiz do projeto tem a versão dev-friendly com mais código TS/JSX.

## Limitações conhecidas

- **Custom properties (CSS variables) em email**: não funcionam em Outlook desktop. Os templates de email usam hex direto.
- **`backdrop-filter`**: ainda não funciona em alguns clientes (Firefox antigo, alguns webviews mobile). Sempre tem fallback com `background` sólido.
- **`color-mix(in oklch, ...)`**: requer Chrome 111+/Safari 16.2+/Firefox 113+. Em browsers antigos cai pro fallback do background-color base.
- **`scroll-driven animations`**: Chrome 115+. Por isso os parallax/reveal aqui usam JS (IntersectionObserver + RAF), não CSS scroll-timeline.

## Versão

**1.0** · maio 2026 · Mantenedor: GR Group / Marco Tulio Marques Alvares.
