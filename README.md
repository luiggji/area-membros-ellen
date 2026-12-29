<div align="center">

<img src="docs/brand/v2/02_LOGO_VARIANTS/horizontal-on-cream.png" alt="Caixa Forte" width="380">

# Caixa Forte: área de membros

**Educação, comunidade e encontros para advogados que querem gerir melhor o próprio escritório.**

![Next.js](https://img.shields.io/badge/Next.js-16-5B2A3C?logo=nextdotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-11-5B2A3C?logo=nestjs&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20RLS-5B2A3C?logo=supabase&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-5B2A3C?logo=typescript&logoColor=white)
![Turborepo](https://img.shields.io/badge/Turborepo-monorepo-5B2A3C?logo=turborepo&logoColor=white)
![CI](https://github.com/luiggji/area-membros-ellen/actions/workflows/ci.yml/badge.svg?branch=develop)

[O que já funciona](#o-que-já-funciona) · [Telas](#telas) · [Arquitetura](#arquitetura) · [Rodar localmente](#rodando-localmente) · [Contribuir](#como-contribuir-git-flow)

<img src="docs/qa/screenshots/cf-177/inicio-1440.png" alt="Início da área de membros, no modo demonstração" width="100%">

</div>

## Sobre

A Caixa Forte é uma comunidade premium de **educação e networking para advogados**, idealizada por Ellen Conrado. Reúne
assinatura, cursos, um Cofre de materiais, comunidade sem mensagens privadas, jornada de planejamento e o
**Café Estratégico**, o encontro presencial com ingresso, QR e check-in.

O produto é independente. A integração com o portal Ellen Conrado vem depois.

> **Em desenvolvimento ativo.** As telas deste README são de desenvolvimento, com pessoas, cursos e números
> **fictícios**. Pagamento e membros reais ainda não entraram.

Documentação de produto em [`docs/`](docs/00_LEIA_PRIMEIRO.md) · ordem de execução em
[`docs/BACKLOG.md`](docs/BACKLOG.md) · regras de trabalho em [`CLAUDE.md`](CLAUDE.md)

## O que já funciona

### Para o membro

| Área               | O que faz                                                                                                                                                         |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Conta              | Cadastro com consentimento LGPD, confirmação por e-mail, entrar, recuperar e redefinir senha                                                                      |
| Área do membro     | Menu minimalista (6 destinos + Mais), drawer no celular, estados vazios honestos onde a tela ainda não existe                                                     |
| Assinatura         | Mostra o acesso real (assinatura ou concessão), lido no servidor                                                                                                  |
| Cursos             | Catálogo com **disponíveis** e **programados com a data verdadeira**, filtro e página do curso                                                                    |
| Aulas              | Player com conteúdo **só para quem tem acesso** (ou aula aberta); vídeo por link assinado e temporário (provedor de vídeo: P-007)                                 |
| Progresso          | Marcar aula como concluída, "Continuar: próxima aula", "x de y aulas concluídas" — só números reais                                                               |
| Cofre de Materiais | Materiais por assunto; **só assinantes baixam**, por link de 60 s gerado no clique                                                                                |
| Diretório          | Perfil público só para quem aceita aparecer, com o contato sempre privado. A busca por UF, cidade, área e nome já existe na API; a tela com dados reais ainda não |

### Para a equipe (owner com verificação em duas etapas)

| Área             | O que faz                                                                                                        |
| ---------------- | ---------------------------------------------------------------------------------------------------------------- |
| Painel da equipe | Acesso por papel (owner, comercial, técnico); ações sensíveis exigem MFA                                         |
| Conteúdo         | Cursos, módulos e aulas sem deploy: rascunho, agendado (horário de Brasília) ou publicado; texto e vídeo da aula |
| Cofre            | Envio de arquivos direto ao bucket privado, com conferência do arquivo real; publicar, despublicar, excluir      |
| Planos e preços  | Planos e versões de preço para **novas** vendas, sem mexer em quem já assina                                     |
| Grupos           | Grupos temáticos da comunidade: criar, editar, publicar e ocultar, com auditoria                                 |
| Acessos          | Concessão manual de acesso com validade, motivo e revogação                                                      |
| Auditoria        | Toda alteração da equipe vai para uma trilha de auditoria imutável                                               |

### Modo demonstração

Com `DEMO_MODE=true`, o `/app` e o `/admin` mostram as telas do MVP com conteúdo de exemplo, incluindo comunidade,
conexões, encontros ao vivo, Café Estratégico, check-in e relatórios. Serve para validar o produto antes de cada módulo
ter dados reais. Uma faixa no topo avisa que é demonstração, e o modo **nunca liga em produção**.

### Ainda não existe (sem data prometida)

Pagamento e checkout (Stripe), e-mails transacionais (Resend), feed e publicações da comunidade, encontros ao vivo, Café
Estratégico (ingresso, QR e check-in), diagnóstico e planejamento, home com dados reais. A ordem está em
[`docs/BACKLOG.md`](docs/BACKLOG.md) §2.1.

## Telas

**Com dados do banco de desenvolvimento**

| Aula (player)                                                          | Cofre de Materiais                                            |
| ---------------------------------------------------------------------- | ------------------------------------------------------------- |
| ![Player da aula](docs/qa/screenshots/cf-083/player-1440.png)          | ![Cofre](docs/qa/screenshots/cf-085/cofre-assinante-1440.png) |
| **Planos e preços (owner)**                                            | **Entrar**                                                    |
| ![Planos](docs/qa/screenshots/cf-041/admin-planos-novo-preco-1440.png) | ![Entrar](docs/qa/screenshots/cf-030/entrar-1440.png)         |

**No modo demonstração**

| Cursos                                                        | Conexões                                                             |
| ------------------------------------------------------------- | -------------------------------------------------------------------- |
| ![Cursos](docs/qa/screenshots/cf-177/cursos-1440.png)         | ![Conexões](docs/qa/screenshots/cf-175/conexoes-1440.png)            |
| **Café Estratégico**                                          | **Painel da equipe**                                                 |
| ![Café Estratégico](docs/qa/screenshots/cf-175/cafe-1440.png) | ![Painel da equipe](docs/qa/screenshots/cf-176/visao-geral-1440.png) |

Celular (390 px): [Cofre](docs/qa/screenshots/cf-085/cofre-assinante-390.png) ·
[Aula concluída](docs/qa/screenshots/cf-084/player-concluida-390.png) ·
[Check-in](docs/qa/screenshots/cf-176/checkin-valido-390.png). Todas as evidências por item ficam em
[`docs/qa/screenshots/`](docs/qa/screenshots/).

## Segurança e privacidade

- **Autorização sempre no servidor**: papéis (RBAC), RLS no Postgres em toda tabela e paywall na
  API e no banco — nunca só na tela. `service_role` jamais no navegador.
- **Conteúdo pago protegido**: texto da aula só com acesso; vídeo e arquivos por **links assinados
  de vida curta**; bucket privado; nenhuma URL pública permanente.
- **Pagamento** só ativará acesso por webhook assinado e idempotente (ainda não integrado).
- **LGPD**: consentimento versionado, logs sem dados pessoais, diretório opt-in, sem
  mensagens privadas no MVP.
- **CI** em toda PR: lint, typecheck, testes, build, testes de RLS (pgTAP), auditoria de
  dependências, varredura de segredos (gitleaks) e SAST (Semgrep).

## Arquitetura

```mermaid
flowchart LR
  M["Membro e equipe"] --> W["Web<br/>Next.js 16"]
  W --> A["API<br/>NestJS 11"]
  W --> AU["Supabase Auth"]
  A --> R{"Tem permissão<br/>e acesso?"}
  R -- sim --> DB[("Postgres<br/>RLS em toda tabela")]
  R -- sim --> ST["Storage privado<br/>link assinado e curto"]
  R -- não --> N["Recusa no servidor"]
  C["packages/contracts<br/>schemas zod"] -.-> W
  C -.-> A
```

O acesso ao conteúdo pago é decidido **no servidor**, nunca na tela. Web e API compartilham os mesmos contratos: se um
formato muda, o erro aparece na compilação, antes de chegar a quem usa.

### Stack

pnpm + Turborepo · Node 24 · TypeScript strict · **Next.js 16** (App Router, Tailwind 4) ·
**NestJS 11** · **Supabase** (Postgres, Auth, Storage) · zod · Vitest e Jest · pgTAP.

```
apps/web           Next.js — rotas finas em src/app, lógica em src/modules/<contexto>
apps/api           NestJS — src/modules/<contexto>/{domain,application,infrastructure,presentation}
packages/ui        tokens do design v1.1 (sidebar vinho, canvas creme) + componentes
packages/contracts schemas zod compartilhados web ↔ api (+ tipos gerados do banco)
packages/config    tsconfig/eslint compartilhados
supabase/          migrations, testes de RLS (pgTAP), seeds e scripts fictícios
docs/              PRD, decisões, backlog, ADRs, QA, runbooks
```

Arquitetura limpa: as dependências só apontam para dentro (`domain` não conhece Nest, Next nem
Supabase). Decisões em [`docs/D_DECISION_LOG.md`](docs/D_DECISION_LOG.md) e
[`docs/adr/`](docs/adr/).

## Rodando localmente

Requisitos: Node **24** (`.nvmrc`) e pnpm **12**.

```bash
pnpm install
cp apps/web/.env.example apps/web/.env.local
cp apps/api/.env.example apps/api/.env
pnpm dev          # web http://localhost:3000 · api http://localhost:4000/api/v1/health
```

Sem Supabase configurado, web e API sobem com estados vazios honestos. Com um projeto Supabase de
desenvolvimento: `npx supabase db push --linked` (migrations), `pnpm seed:dev` (pessoas de teste
fictícias) e `pnpm storage:setup` (bucket privado). Rotas internas úteis: `/design` (componentes)
e `/status` (saúde de web, API e dependências).

| Script                                       | Descrição                                      |
| -------------------------------------------- | ---------------------------------------------- |
| `pnpm dev`                                   | web + api em modo watch                        |
| `pnpm check`                                 | format + lint + typecheck + testes + build     |
| `pnpm lint` / `pnpm typecheck` / `pnpm test` | gates de qualidade isolados                    |
| `pnpm openapi:export`                        | gera `docs/api/openapi.json`                   |
| `pnpm seed:dev` / `pnpm storage:setup`       | dados fictícios e bucket privado (dev/staging) |
| `pnpm branch:check`                          | valida o nome da branch (Git Flow)             |

## Como contribuir (Git Flow)

1. Issue real no GitHub.
2. Branch a partir de `develop`: `tipo/<numero-da-issue>-slug` (ex.: `feat/96-catalogo-cursos`).
3. Commits pequenos (Conventional Commits em português) e `pnpm check` verde.
4. PR para `develop` com `Closes #<issue>`, evidência e screenshots 1440/390 quando há tela.
5. CI verde + review (bloqueia só P0/P1, segurança e critério de aceite) → squash merge.
6. Release por PR `develop → main` com tag SemVer.

Detalhes: [`docs/H_GUIA_CLAUDE_CODE_GITFLOW.md`](docs/H_GUIA_CLAUDE_CODE_GITFLOW.md).

## Créditos

Produto e conteúdo: **Ellen Conrado**. Engenharia: **Luiz Felipe Borges** ([@luiggji](https://github.com/luiggji)). Marca
e materiais Caixa Forte: todos os direitos reservados.
