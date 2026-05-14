# Templates · Barretos Country Design System

Modelos prontos para abrir, editar e publicar. Todos seguem a skill `barretos-design` (tokens, componentes, motion).

## Landings (3)

| Arquivo | Caso de uso | Estrutura |
|---|---|---|
| **landing-verao-2027.html** | Campanha de temporada com countdown e 3 pacotes | Hero full-bleed + countdown + 3 cards de pacote com "Mais vendido" + CTA strip + footer |
| **landing-day-use.html** | Pacote premium B2C, tom editorial | Hero split foto+copy + inclusões numeradas + galeria mosaic + tabela comparativa + CTA + footer |
| **landing-fazendinha.html** | Área para crianças, tom familiar/warm | Hero sol+foto vertical com badge animado + 4 atividades coloridas + depoimento + 2 cards de preço + info strip + footer |

## Emails (3)

| Arquivo | Caso de uso | Estrutura |
|---|---|---|
| **email-confirmacao-compra.html** | Transacional após pagamento aprovado | Hero gradient + CTA "Baixar" + resumo de pedido (código, data, itens, total laranja) + foto banner + 3 atrações + dica amarela + footer |
| **email-lembrete-visita.html** | Lembrete 1 dia antes da visita | Hero sol warm + data+código + checklist 4 itens com ✓ verde + bloco "Como chegar" indigo + CTA + footer |
| **email-promo-campanha.html** | Broadcast promocional com preço destacado | Hero foto multiply + preço gigante (72px) laranja + 3 destaques + escassez "128 restantes" + galeria 3 fotos + CTA secundário + footer |

## Como usar

### Abrir e visualizar
Cada `.html` é totalmente standalone — abre direto no Chrome/Firefox/Safari sem build:

```
file:///C:/Marco/Apps/GR%20TICKET/skills/barretos-design/templates/landing-verao-2027.html
```

Em emails: abra no navegador para preview rápido, ou cole o HTML inteiro num cliente de teste (Litmus, Email on Acid, Mailtrap) para conferir Gmail/Outlook/Apple Mail.

### Customizar

Cada template tem áreas `{{ marcadas }}` (em alguns) e conteúdo de exemplo (na maioria). Para usar em campanha real:

1. Trocar headlines/copy mantendo o ritmo (hero h1 sempre em 3 linhas com `<span>` para o cascade animado).
2. Atualizar URLs de imagens: usar o helper `cdn(id, w, h, name)` do SKILL.md ou substituir por suas próprias.
3. Atualizar links de CTA (`href="#"`) para URLs reais.
4. Atualizar telefone, email e endereço do footer se for outra unidade da GR Group.
5. Para variantes de marca (não-Barretos): trocar a paleta `:root` mantendo a mesma estrutura.

### Combinar / remixar

As seções são modulares. Você pode pegar:
- Hero do `landing-day-use.html` (split editorial) + cards de preço do `landing-verao-2027.html` + footer de qualquer um.
- Resumo de pedido do `email-confirmacao-compra.html` dentro de um lembrete customizado.
- Galeria mosaic do `landing-day-use.html` em qualquer landing.

### Performance

| Template | Tamanho HTML | Fonts externas | JS |
|---|---|---|---|
| Landings | 15–22 KB | Switzer + Geist Mono | IntersectionObserver inline |
| Emails | 6–10 KB | Geist Mono (com fallback Menlo) | nenhum (table-based puro) |

Os emails não dependem de JS nem de custom properties para funcionar em Outlook desktop (todos os valores críticos estão em hex inline).

## Próximas variações sugeridas

Se precisar de mais cobertura, posso gerar:

- `landing-corporate-event.html` — B2B para venda de pacotes a empresas
- `landing-checkout-direct.html` — landing focada apenas em conversão (stepper + calendar + form)
- `email-carrinho-abandonado.html` — recuperação de carrinho 24h após abandono
- `email-feedback-postvisita.html` — pesquisa de satisfação 1 dia depois da visita
- `email-aniversario-cliente.html` — cupom especial em mês de aniversário
- `landing-fim-de-ano.html` — campanha sazonal Réveillon/Natal
- `landing-hotel-package.html` — para GR Hotels integrar parque + hospedagem

## Versão

1.0 · maio 2026 · Pronto para uso interno GR Group.
