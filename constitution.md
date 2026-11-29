# Constituição — Banco de Tintas v1

Regras que valem para toda spec, plano e tarefa. Mudar aqui exige commit próprio e justificativa.

## 1. Método (SDD)

1. Spec antes de código. Nenhum código nasce sem requisito `REQ-*` ou tarefa que o cite.
2. Spec descreve **o quê** e **por quê**. **Como** vive no `plan.md`.
3. Todo requisito tem ID estável e critério de aceite testável.
4. Dúvida vira `[NEEDS CLARIFICATION]`. Nunca chutar em silêncio.
5. Spec e código mudam no mesmo commit. Spec desatualizada é bug.
6. Rastreio: `REQ` → tarefa (`T-*`) → teste. Sem teste, o requisito não está pronto.

## 2. Stack

- **API:** Laravel (versão estável atual), PHP 8.3+, autenticação por Sanctum.
- **Web:** Next.js (App Router) + TypeScript. Consome só a API, sem acesso direto ao banco.
- **Banco:** PostgreSQL 16 em dev, teste e produção.
- **Monorepo:** `apps/api` e `apps/web`.
- **Local:** sem XAMPP. Docker Compose sobe só o Postgres (`compose.yaml` na raiz). API e web rodam nativas (PHP, Composer, Node) para HMR e debug rápidos. Sem Sail.

## 3. Qualidade

- Idioma da interface e do domínio: **pt-BR**. Código em inglês (nomes de classe, tabela e coluna em inglês); texto visível ao usuário em pt-BR.
- Entrada validada na borda (`FormRequest` na API). Nunca confiar no cliente.
- Autorização por Policy. Papel checado no servidor.
- Senha com hash do Laravel. Zero segredo no repositório; `.env` fora do git, `.env.example` dentro.
- Erro ao usuário em linguagem simples; detalhe técnico só no log.
- Teste de feature por critério de aceite. Sem suíte exaustiva, sem mock de banco: testes rodam contra um Postgres de teste real (banco `bancodetintas_test` no mesmo container).
- Acessibilidade: WCAG 2.2 AA (contraste, foco visível, teclado, labels).

## 4. Simplicidade (ponytail)

- Sem abstração que ninguém pediu: sem repository, sem camada de serviço para CRUD simples, sem pacote novo para o que o framework já faz.
- Preferir o que o Laravel e o Next já entregam (validation, policies, pagination, Server Components).
- Atalho consciente ganha comentário `ponytail:` com o limite e o caminho de upgrade.

## 5. Design

- Direção visual definida com a skill `impeccable`: `PRODUCT.md` e `DESIGN.md` na raiz, **antes** de qualquer tela.
- Tokens (cor, tipo, espaço) em um lugar só. Sem cor hardcoded em componente.

## 6. Git

- Branch `main`. Commits no formato Conventional Commits, em inglês, assinados pelo autor humano do repo.
- Sem coautoria/atribuição de IA nos commits (decisão do dono).
- Um commit por tarefa quando possível.
