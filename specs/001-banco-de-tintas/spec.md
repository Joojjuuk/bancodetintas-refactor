# Spec 001 — Banco de Tintas v1 (MVP)

Status: **rascunho** · Contexto: estudo pessoal · Idioma: pt-BR

## 1. Problema

Sobra tinta em casas e obras. Ela vence guardada ou vai pro lixo. Quem precisa de tinta (famílias, escolas, ONGs) não sabe onde achar. O Banco de Tintas conecta quem tem sobra a quem precisa, passando por um ponto de coleta e uma curadoria.

## 2. Papéis

- **Visitante:** vê catálogo e pontos de coleta.
- **Usuário:** conta com login. Pode ser **pessoa física** (CPF) ou **entidade** (CNPJ + razão social). Doa e pede tinta.
- **Admin:** autoriza doações e aprova pedidos.

Um usuário é doador e receptor ao mesmo tempo. Não existem dois cadastros.

## 3. Fora de escopo (v1)

Pagamento, frete, chat, notificação por e-mail/push, app mobile, mapa embutido, multi-idioma, migração de dados do v0, múltiplos perfis de admin, avaliação de usuários.

## 4. Histórias de usuário

Ordem = prioridade. Cada uma entrega valor sozinha.

### US1 — Ver o catálogo (visitante)

Quero ver tintas disponíveis e filtrar, para achar a que preciso sem criar conta.

- **REQ-001** O sistema deve listar apenas tintas com status `disponivel`.
- **REQ-002** O sistema deve permitir filtrar por cor, marca, acabamento, aplicação e ponto de coleta, e buscar por texto.
- **REQ-003** O sistema deve paginar a listagem.
- **REQ-004** O sistema não deve exibir tinta com validade vencida.
- **REQ-005** A página de detalhe deve mostrar todos os atributos da tinta e o ponto de coleta com endereço.

Aceite:
- Dado 3 tintas `disponivel` e 1 `pendente`, quando abro o catálogo, vejo 3.
- Dado uma tinta com validade ontem, quando abro o catálogo, ela não aparece.
- Dado filtro `marca=X`, vejo só tintas da marca X.

### US2 — Criar conta e entrar

- **REQ-010** O sistema deve permitir cadastro como pessoa física (nome, CPF, nascimento) ou entidade (razão social, CNPJ), com e-mail, senha, CEP, endereço e cidade.
- **REQ-011** CPF e CNPJ devem ser validados (dígitos verificadores) e únicos.
- **REQ-012** E-mail deve ser único.
- **REQ-013** O sistema deve autenticar por e-mail e senha e permitir sair.
- **REQ-014** Rotas de doar, pedir e admin devem exigir autenticação e papel.

Aceite:
- Dado CPF inválido, o cadastro falha com mensagem no campo.
- Dado e-mail já usado, o cadastro falha.
- Dado visitante em "Doar", sou levado ao login e volto depois de entrar.

### US3 — Doar tinta

- **REQ-020** O usuário autenticado deve poder cadastrar tinta: cor, marca, acabamento, aplicação, embalagem, quantidade (inteiro ≥ 1), validade, foto opcional e ponto de coleta.
- **REQ-021** A doação deve nascer `pendente` e não aparecer no catálogo.
- **REQ-022** O doador deve informar dias e horário em que pode entregar no ponto.
- **REQ-023** O doador deve ver suas doações e o status de cada uma.
- **REQ-024** O sistema deve recusar validade já vencida.

Aceite:
- Dado formulário válido, a doação existe como `pendente` e some do catálogo.
- Dado validade passada, o envio falha.

### US4 — Pedir tinta

- **REQ-030** O usuário autenticado deve poder pedir uma tinta `disponivel`, informando finalidade e data de retirada.
- **REQ-031** O pedido deve nascer `pendente`.
- **REQ-032** O mesmo usuário pode pedir a mesma tinta de novo se o pedido anterior foi recusado.
- **REQ-033** O usuário deve ver seus pedidos e status.
- **REQ-034** Data de retirada deve ser futura.
- **REQ-035** Usuário não pode pedir tinta que ele mesmo doou.

Aceite:
- Dado tinta `disponivel`, o pedido válido cria registro `pendente`.
- Dado data de retirada ontem, o pedido falha.

### US5 — Curadoria do admin

- **REQ-040** O admin deve ver filas de doações `pendente` e pedidos `pendente`.
- **REQ-041** O admin deve poder autorizar ou recusar doação. Autorizar muda a tinta para `disponivel`.
- **REQ-042** O admin deve poder aprovar ou recusar pedido. Aprovar muda a tinta para `reservada` e recusa automaticamente os outros pedidos pendentes da mesma tinta.
- **REQ-043** Toda decisão registra admin, data e, na recusa, motivo.
- **REQ-044** Admin deve poder marcar tinta `reservada` como `retirada` quando o receptor buscar.

Aceite:
- Dado dois pedidos pendentes da mesma tinta, aprovar um recusa o outro.
- Dado recusa sem motivo, a ação falha.
- Usuário comum recebe 403 em qualquer rota de admin.

### US6 — Pontos de coleta

- **REQ-050** O sistema deve listar pontos de coleta com endereço, cidade e CEP.
- **REQ-051** Cada ponto deve ter link para abrir no mapa externo (a partir de latitude/longitude).
- **REQ-052** Cada ponto deve mostrar quantas tintas `disponivel` tem.

## 5. Ciclo de vida da tinta

```
pendente --(admin autoriza)--> disponivel --(admin aprova pedido)--> reservada --(retirada)--> retirada
    \--(admin recusa)--> recusada
```

Transição fora do diagrama é erro. `disponivel` volta de `reservada` apenas se o admin cancelar a reserva `[NEEDS CLARIFICATION: existe cancelar reserva no v1?]`.

## 6. Requisitos não funcionais

- **REQ-090** Senhas nunca em texto puro nem em log.
- **REQ-091** Páginas públicas (catálogo, detalhe, pontos) devem carregar em menos de 2 s em rede local com 500 tintas.
- **REQ-092** Interface em WCAG 2.2 AA, navegável só por teclado, responsiva a partir de 360 px.
- **REQ-093** Foto limitada a tipo imagem e 2 MB.

## 7. Entidades (conceitual, sem colunas)

Usuário (PF ou entidade) · Ponto de coleta · Tinta · Pedido · Decisão do admin (histórico). Modelo de dados definitivo vai no `plan.md`.

## 8. Dúvidas abertas

- `[NEEDS CLARIFICATION]` Cancelar reserva existe no v1?
- `[NEEDS CLARIFICATION]` Quantidade é número de latas? O volume vem da "embalagem" (ex.: 3,6 L)?
- `[NEEDS CLARIFICATION]` Limite de pedidos ativos por usuário?
- `[NEEDS CLARIFICATION]` Validade mínima aceita na doação (ex.: 30 dias)?
- `[NEEDS CLARIFICATION]` Como nasce o primeiro admin: seed por comando artisan?
- `[NEEDS CLARIFICATION]` Docker/Sail ou runtimes nativos? (ver constituição §2)
