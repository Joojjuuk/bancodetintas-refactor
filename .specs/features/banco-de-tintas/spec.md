# Banco de Tintas v1 Specification

**Approved**: pendente

## Problem Statement

Sobra tinta em casas e obras: vence guardada ou vai pro lixo. Quem precisa (famílias, escolas, ONGs) não sabe onde achar. O Banco de Tintas conecta quem doa a quem pede, com um ponto de coleta no meio e um admin que cura o que entra e sai. Estudo pessoal: o foco é aprender SDD, e o v1 substitui o protótipo PHP/XAMPP (`Joojjuuk/BancoDeTintas`).

## Goals

- [ ] Visitante encontra uma tinta disponível em até 3 interações (abrir catálogo, filtrar, abrir detalhe).
- [ ] Doação e pedido percorrem o ciclo completo (pendente, processado pelo admin, retirada) sem intervenção manual no banco.
- [ ] Nenhuma tinta fica em dois pedidos aprovados ao mesmo tempo.

## Out of Scope

| Feature | Reason |
| ------- | ------ |
| Pagamento, frete, entrega a domicílio | Retirada no ponto de coleta apenas |
| Chat entre usuários | Sem contato direto; admin intermedeia |
| E-mail e push | Status só na tela no v1 |
| Recuperação de senha | Depende de e-mail |
| Mapa embutido | Link para mapa externo basta |
| App mobile | Web responsivo cobre |
| Migração de dados do protótipo | Dados do protótipo eram de teste |
| Múltiplos perfis de admin | Um papel `admin` basta |
| Avaliação de usuários | Fora do MVP |
| Edição de doação ou pedido depois de criado | Cancelar e criar de novo |
| Parcial de lote (pedir parte das latas) | Pedido leva o lote inteiro |

---

## Assumptions & Open Questions

| Assumption / decision | Chosen default | Rationale | Confirmed? |
| --------------------- | -------------- | --------- | ---------- |
| Cancelar doação | Doador cancela enquanto a doação não está `disponivel` (`pendente` ou `aguardando_entrega`) | Resposta do usuário: "até antes de ficar disponível" | y |
| Cancelar pedido | Receptor cancela pedido `pendente` ou `aprovado` (antes da retirada). Cancelar `aprovado` devolve a tinta ao estoque (`disponivel`) | Resposta do usuário: se não vai buscar, não pode ficar preso em `aprovado` | y |
| Lote | Pedido leva o lote inteiro (todas as latas da doação) | Resposta do usuário | y |
| Reserva esquecida | Admin marca `nao_retirado`: pedido vira `nao_retirado` e a tinta volta a `disponivel` | Resposta do usuário | y |
| Listas de opções | `embalagem` (com volume em litros), `acabamento` e `aplicação` são listas mantidas pelo admin. `cor` e `marca` são texto livre | Resposta do usuário | y |
| Opções iniciais | Acabamento: Fosco, Acetinado, Semibrilho, Brilhante. Aplicação: Parede interna, Parede externa, Madeira, Metal, Piso | Palpite razoável; admin edita depois | n |
| Descarte | Status `descartada` para tinta `disponivel` ou `reservada` que vazou, secou ou ficou inadequada; exige motivo | Resposta do usuário | y |
| Fila de pedidos | Aprovar um pedido não recusa os outros da mesma tinta: eles ficam `pendente` como fila de espera. Se o aprovado cair (cancelado, `nao_retirado`), o admin aprova o próximo | Resposta do usuário | y |
| Quantidade | Número de latas inteiro ≥ 1; volume vem de `embalagem` | Resposta do usuário | y |
| Limite de pedidos ativos | 3 por usuário (`pendente` ou `aprovado`) | Resposta do usuário | y |
| Validade mínima na doação | 30 dias a partir da data do envio | Resposta do usuário | y |
| Primeiro admin | Comando `php artisan app:create-admin` | Resposta do usuário | y |
| Banco | PostgreSQL 16 via Docker Compose | Constituição §2 | y |
| Idioma | Interface em pt-BR | Resposta do usuário | y |
| Fotos | Disco local da API, tipo imagem, até 2 MB | Estudo local; S3 só em produção | n |
| Throttle de login | 5 tentativas por minuto por e-mail e IP | Padrão do Laravel | n |
| Tinta vencida | Validade checada na leitura (catálogo, pedido, aprovação). Sem job agendado, sem status `vencida` | Resposta do usuário | y |
| Concorrência | Aprovar pedido trava a linha da tinta numa transação | Padrão do Postgres/Laravel | n |

**Open questions:** none - all resolved or logged above.

---

## User Stories

### P1: Ver o catálogo ⭐ MVP

**User Story**: Como visitante, quero ver e filtrar tintas disponíveis para achar a que preciso sem criar conta.

**Why P1**: É a vitrine. Sem ela não há valor visível.

**Acceptance Criteria**:

1. WHEN visitante abre o catálogo THEN the system SHALL listar apenas tintas com status `disponivel`.  <!-- CAT-01 -->
2. WHEN visitante aplica filtro por cor, marca, acabamento, aplicação, embalagem ou ponto de coleta THEN the system SHALL listar apenas tintas que satisfazem todos os filtros aplicados.  <!-- CAT-02 -->
3. WHEN visitante digita texto na busca THEN the system SHALL listar tintas cuja cor, marca ou aplicação contém o texto, sem diferenciar maiúsculas e acentos.  <!-- CAT-03 -->
4. WHEN o resultado excede 12 tintas THEN the system SHALL paginar em páginas de 12.  <!-- CAT-04 -->
5. WHEN visitante abre o detalhe de uma tinta `disponivel` THEN the system SHALL mostrar cor, marca, acabamento, aplicação, embalagem, quantidade de latas, validade, foto e o ponto de coleta com endereço.  <!-- CAT-05 -->
6. IF visitante abre o detalhe de uma tinta que não está `disponivel` THEN the system SHALL responder 404.  <!-- CAT-06 -->
7. IF nenhum resultado satisfaz os filtros THEN the system SHALL mostrar a mensagem "Nenhuma tinta encontrada" e o botão "Limpar filtros".  <!-- CAT-07 -->
8. WHILE o catálogo carrega THEN the system SHALL mostrar indicador de carregamento.  <!-- CAT-08 -->
9. IF a API falha ao listar THEN the system SHALL mostrar "Não foi possível carregar as tintas" e o botão "Tentar de novo".  <!-- CAT-09 -->
10. WHEN visitante abre o catálogo THEN the system SHALL omitir tintas com validade anterior à data corrente.  <!-- CAT-10 -->

**Independent Test**: Com 3 tintas `disponivel` e 1 `pendente` no banco, abrir o catálogo mostra 3; filtrar por uma marca mostra só ela.

---

### P1: Criar conta e entrar ⭐ MVP

**User Story**: Como pessoa ou entidade, quero criar conta e entrar para doar e pedir tinta.

**Why P1**: Doar e pedir exigem identidade.

**Acceptance Criteria**:

1. WHEN visitante envia cadastro de pessoa física com nome, CPF, nascimento, e-mail, senha, CEP, endereço e cidade válidos THEN the system SHALL criar o usuário com papel `usuario` e iniciar a sessão.  <!-- AUTH-01 -->
2. WHEN visitante envia cadastro de entidade com razão social, CNPJ, e-mail, senha, CEP, endereço e cidade válidos THEN the system SHALL criar o usuário com papel `usuario` e iniciar a sessão.  <!-- AUTH-02 -->
3. IF CPF ou CNPJ tem dígito verificador inválido THEN the system SHALL rejeitar o cadastro com erro no campo documento.  <!-- AUTH-03 -->
4. IF CPF, CNPJ ou e-mail já existe THEN the system SHALL rejeitar o cadastro com erro no campo repetido.  <!-- AUTH-04 -->
5. IF a senha tem menos de 8 caracteres THEN the system SHALL rejeitar o cadastro com erro no campo senha.  <!-- AUTH-05 -->
6. IF pessoa física tem menos de 18 anos na data do cadastro THEN the system SHALL rejeitar o cadastro com erro no campo nascimento.  <!-- AUTH-06 -->
7. WHEN usuário envia e-mail e senha corretos THEN the system SHALL iniciar a sessão.  <!-- AUTH-07 -->
8. IF e-mail ou senha estão incorretos THEN the system SHALL mostrar "E-mail ou senha incorretos" sem revelar qual dos dois falhou.  <!-- AUTH-08 -->
9. IF o mesmo e-mail falha o login 5 vezes em 1 minuto THEN the system SHALL responder 429 até o minuto seguinte.  <!-- AUTH-09 -->
10. WHEN usuário autenticado escolhe "Sair" THEN the system SHALL encerrar a sessão e invalidar o token.  <!-- AUTH-10 -->
11. IF visitante acessa doar, pedir, minhas doações, meus pedidos THEN the system SHALL levar ao login e voltar à página pedida após entrar.  <!-- AUTH-11 -->
12. IF usuário sem papel `admin` acessa rota de admin THEN the system SHALL responder 403.  <!-- AUTH-12 -->
13. The system SHALL armazenar a senha apenas com hash e nunca registrar a senha em log.  <!-- AUTH-13 -->
14. WHEN o comando `php artisan app:create-admin` roda com e-mail e senha THEN the system SHALL criar usuário com papel `admin`.  <!-- AUTH-14 -->

**Independent Test**: Cadastrar PF, sair, entrar de novo; CPF inválido é rejeitado; usuário comum recebe 403 em `/admin`.

---

### P1: Doar tinta ⭐ MVP

**User Story**: Como usuário, quero cadastrar uma tinta que sobrou para que outra pessoa a use.

**Why P1**: Sem oferta não há catálogo.

**Acceptance Criteria**:

1. WHEN usuário autenticado envia cor, marca, acabamento, aplicação, embalagem, quantidade, validade, ponto de coleta, dias e horário de entrega válidos THEN the system SHALL criar a doação com status `pendente`.  <!-- DOA-01 -->
2. WHILE a doação não está `disponivel` THEN the system SHALL omitir a tinta do catálogo.  <!-- DOA-02 -->
3. IF a validade é anterior a 30 dias da data do envio THEN the system SHALL rejeitar a doação com erro no campo validade.  <!-- DOA-03 -->
4. IF a quantidade não é inteiro maior ou igual a 1 THEN the system SHALL rejeitar a doação com erro no campo quantidade.  <!-- DOA-04 -->
5. IF a foto não é imagem ou excede 2 MB THEN the system SHALL rejeitar a doação com erro no campo foto.  <!-- DOA-05 -->
6. WHEN doador abre "Minhas doações" THEN the system SHALL listar suas doações com status e motivo da recusa quando houver.  <!-- DOA-06 -->
7. WHEN doador cancela doação `pendente` ou `aguardando_entrega` THEN the system SHALL mudar o status para `cancelada`.  <!-- DOA-07 -->
8. IF doador cancela doação em qualquer outro status THEN the system SHALL responder 409.  <!-- DOA-08 -->
9. IF o doador tenta ver ou cancelar doação de outro usuário THEN the system SHALL responder 404.  <!-- DOA-09 -->
10. WHEN doador não tem doações THEN the system SHALL mostrar "Você ainda não doou" e o botão "Doar uma tinta".  <!-- DOA-10 -->
11. IF embalagem, acabamento ou aplicação enviados não são opções ativas THEN the system SHALL rejeitar a doação com erro no campo da opção.  <!-- DOA-11 -->
12. WHILE a doação está `aguardando_entrega` THEN the system SHALL mostrar ao doador o ponto de coleta, os dias e o horário combinados.  <!-- DOA-12 -->

**Independent Test**: Doar com dados válidos cria `pendente`; tinta não aparece no catálogo; cancelar muda para `cancelada`.

---

### P1: Pedir tinta ⭐ MVP

**User Story**: Como usuário, quero pedir uma tinta disponível informando a finalidade e quando retiro.

**Why P1**: Fecha o ciclo da doação.

**Acceptance Criteria**:

1. WHEN usuário autenticado envia finalidade e data de retirada válidas para uma tinta `disponivel` THEN the system SHALL criar o pedido com status `pendente`.  <!-- PED-01 -->
2. IF a data de retirada não é futura THEN the system SHALL rejeitar o pedido com erro no campo data.  <!-- PED-02 -->
3. IF a finalidade tem menos de 10 caracteres THEN the system SHALL rejeitar o pedido com erro no campo finalidade.  <!-- PED-03 -->
4. IF usuário tem 3 pedidos `pendente` ou `aprovado` THEN the system SHALL rejeitar novo pedido com a mensagem "Limite de 3 pedidos ativos".  <!-- PED-04 -->
5. IF usuário pede tinta que ele mesmo doou THEN the system SHALL rejeitar o pedido.  <!-- PED-05 -->
6. IF a tinta não está `disponivel` ou tem validade anterior à data corrente THEN the system SHALL rejeitar o pedido com 409.  <!-- PED-06 -->
7. IF usuário já tem pedido `pendente` ou `aprovado` para a mesma tinta THEN the system SHALL rejeitar o pedido.  <!-- PED-07 -->
8. WHEN usuário abre "Meus pedidos" THEN the system SHALL listar seus pedidos com status e motivo da recusa quando houver.  <!-- PED-08 -->
9. WHEN usuário cancela pedido `pendente` ou `aprovado` THEN the system SHALL mudar o status do pedido para `cancelado`.  <!-- PED-09 -->
10. IF usuário cancela pedido em qualquer outro status THEN the system SHALL responder 409.  <!-- PED-10 -->
11. IF usuário tenta ver ou cancelar pedido de outro usuário THEN the system SHALL responder 404.  <!-- PED-11 -->
12. WHEN usuário não tem pedidos THEN the system SHALL mostrar "Você ainda não pediu" e o botão "Ver catálogo".  <!-- PED-12 -->
13. WHEN usuário cancela pedido `aprovado` THEN the system SHALL devolver a tinta ao status `disponivel`.  <!-- PED-13 -->
14. WHILE um pedido `pendente` tem a tinta `reservada` para outro pedido THEN the system SHALL mostrar "Na fila" em "Meus pedidos".  <!-- PED-14 -->

**Independent Test**: Pedir tinta disponível cria `pendente`; quarto pedido é rejeitado; pedir a própria doação é rejeitado.

---

### P1: Curadoria do admin ⭐ MVP

**User Story**: Como admin, quero conferir doações e aprovar pedidos para garantir que só tinta boa circule e que cada tinta tenha um único destinatário.

**Why P1**: Sem curadoria o catálogo e os pedidos não andam.

**Acceptance Criteria**:

1. WHEN admin abre a fila THEN the system SHALL listar doações `pendente`, doações `aguardando_entrega` e pedidos `pendente`, mais antigos primeiro.  <!-- ADM-01 -->
2. WHEN admin autoriza doação `pendente` THEN the system SHALL mudar a tinta para `aguardando_entrega` e registrar admin e data.  <!-- ADM-02 -->
3. WHEN admin confirma o recebimento de doação `aguardando_entrega` THEN the system SHALL mudar a tinta para `disponivel` e registrar admin e data.  <!-- ADM-03 -->
4. WHEN admin recusa doação `pendente` ou `aguardando_entrega` com motivo THEN the system SHALL mudar a tinta para `recusada` e registrar admin, data e motivo.  <!-- ADM-04 -->
5. WHEN admin aprova pedido `pendente` de tinta `disponivel` THEN the system SHALL mudar o pedido para `aprovado`, a tinta para `reservada` e registrar admin e data.  <!-- ADM-05 -->
6. WHEN admin aprova um pedido THEN the system SHALL manter os demais pedidos `pendente` da mesma tinta como fila de espera.  <!-- ADM-06 -->
7. WHEN admin recusa pedido `pendente` com motivo THEN the system SHALL mudar o pedido para `recusado` e registrar admin, data e motivo.  <!-- ADM-07 -->
8. IF admin recusa ou descarta sem informar motivo THEN the system SHALL rejeitar a ação com erro no campo motivo.  <!-- ADM-08 -->
9. WHEN admin marca pedido `aprovado` como retirado THEN the system SHALL mudar o pedido para `retirado` e a tinta para `retirada`.  <!-- ADM-09 -->
10. WHEN admin marca pedido `aprovado` como não retirado THEN the system SHALL mudar o pedido para `nao_retirado` e a tinta para `disponivel`.  <!-- ADM-10 -->
11. IF dois admins aprovam pedidos diferentes da mesma tinta ao mesmo tempo THEN the system SHALL aprovar um e responder 409 ao outro.  <!-- ADM-11 -->
12. IF admin age sobre item que não está no status esperado pela ação THEN the system SHALL responder 409 sem alterar o item.  <!-- ADM-12 -->
13. WHEN a fila está vazia THEN the system SHALL mostrar "Nada pendente".  <!-- ADM-13 -->
14. IF admin aprova pedido de tinta com validade anterior à data corrente THEN the system SHALL responder 409.  <!-- ADM-14 -->
15. WHEN admin descarta tinta `disponivel` ou `reservada` com motivo THEN the system SHALL mudar a tinta para `descartada` e registrar admin, data e motivo.  <!-- ADM-15 -->
16. WHEN admin descarta uma tinta THEN the system SHALL recusar os pedidos `pendente` e `aprovado` dessa tinta com o motivo "Tinta descartada".  <!-- ADM-16 -->
17. IF admin aprova pedido cuja tinta não está `disponivel` THEN the system SHALL responder 409.  <!-- ADM-17 -->
18. WHILE a tinta de um pedido `pendente` está `reservada` THEN the system SHALL mostrar o pedido na fila como "Na fila" sem a ação de aprovar.  <!-- ADM-18 -->

**Independent Test**: Doação passa por `pendente`, `aguardando_entrega`, `disponivel`; com dois pedidos, aprovar um deixa o outro `pendente` "Na fila" e a tinta `reservada`; cancelar o aprovado devolve a tinta e o próximo pode ser aprovado.

---

### P1: Listas de opções ⭐ MVP

**User Story**: Como admin, quero manter as listas de embalagem, acabamento e aplicação para que doadores escolham só opções válidas e o filtro fique limpo.

**Why P1**: A doação e o catálogo dependem das listas.

**Acceptance Criteria**:

1. The system SHALL carregar como dados iniciais, todas ativas: embalagem 0,9 L, 3,6 L, 15 L e 18 L; acabamento Fosco, Acetinado, Semibrilho e Brilhante; aplicação Parede interna, Parede externa, Madeira, Metal e Piso.  <!-- LST-01 -->
2. WHEN admin cria opção com rótulo válido em uma lista (e volume em litros, quando embalagem) THEN the system SHALL salvar a opção como ativa.  <!-- LST-02 -->
3. WHEN admin edita o rótulo ou o volume de uma opção THEN the system SHALL atualizar a opção.  <!-- LST-03 -->
4. WHEN admin desativa uma opção THEN the system SHALL omiti-la do formulário de doação e do filtro e manter as tintas que já a usam.  <!-- LST-04 -->
5. IF admin cria opção com rótulo já existente na mesma lista THEN the system SHALL rejeitar com erro no campo rótulo.  <!-- LST-05 -->
6. IF o volume de embalagem não é número maior que 0 THEN the system SHALL rejeitar com erro no campo volume.  <!-- LST-06 -->

**Independent Test**: Desativar 3,6 L some do formulário de doação e do filtro; tintas antigas de 3,6 L continuam exibindo o rótulo.

---

### P2: Pontos de coleta

**User Story**: Como visitante, quero ver onde entregar e retirar tintas.

**Why P2**: Útil, mas o catálogo já mostra o ponto de cada tinta.

**Acceptance Criteria**:

1. WHEN visitante abre "Pontos de coleta" THEN the system SHALL listar cada ponto com endereço, cidade, CEP e quantidade de tintas `disponivel`.  <!-- PTO-01 -->
2. WHEN visitante escolhe "Abrir no mapa" de um ponto THEN the system SHALL abrir o mapa externo nas coordenadas do ponto.  <!-- PTO-02 -->
3. The system SHALL carregar os 3 pontos do protótipo (Jundiaí-SP) como dados iniciais.  <!-- PTO-03 -->

**Independent Test**: A lista mostra os 3 pontos com contagem correta de tintas disponíveis.

---

## Edge Cases

- IF a requisição não autenticada chega a rota protegida THEN the system SHALL responder 401.
- IF o payload tem campo inválido THEN the system SHALL responder 422 com erro por campo, em pt-BR.
- IF ocorre erro interno THEN the system SHALL mostrar mensagem genérica ao usuário e registrar o detalhe em log.
- WHEN admin aprova, recusa ou autoriza THEN the system SHALL registrar a decisão em histórico imutável.

---

## Requirement Traceability

| Requirement ID | Story | Phase | Status |
| -------------- | ----- | ----- | ------ |
| CAT-01 | P1: Ver o catálogo | - | Pending |
| CAT-02 | P1: Ver o catálogo | - | Pending |
| CAT-03 | P1: Ver o catálogo | - | Pending |
| CAT-04 | P1: Ver o catálogo | - | Pending |
| CAT-05 | P1: Ver o catálogo | - | Pending |
| CAT-06 | P1: Ver o catálogo | - | Pending |
| CAT-07 | P1: Ver o catálogo | - | Pending |
| CAT-08 | P1: Ver o catálogo | - | Pending |
| CAT-09 | P1: Ver o catálogo | - | Pending |
| CAT-10 | P1: Ver o catálogo | - | Pending |
| AUTH-01 | P1: Criar conta e entrar | - | Pending |
| AUTH-02 | P1: Criar conta e entrar | - | Pending |
| AUTH-03 | P1: Criar conta e entrar | - | Pending |
| AUTH-04 | P1: Criar conta e entrar | - | Pending |
| AUTH-05 | P1: Criar conta e entrar | - | Pending |
| AUTH-06 | P1: Criar conta e entrar | - | Pending |
| AUTH-07 | P1: Criar conta e entrar | - | Pending |
| AUTH-08 | P1: Criar conta e entrar | - | Pending |
| AUTH-09 | P1: Criar conta e entrar | - | Pending |
| AUTH-10 | P1: Criar conta e entrar | - | Pending |
| AUTH-11 | P1: Criar conta e entrar | - | Pending |
| AUTH-12 | P1: Criar conta e entrar | - | Pending |
| AUTH-13 | P1: Criar conta e entrar | - | Pending |
| AUTH-14 | P1: Criar conta e entrar | - | Pending |
| DOA-01 | P1: Doar tinta | - | Pending |
| DOA-02 | P1: Doar tinta | - | Pending |
| DOA-03 | P1: Doar tinta | - | Pending |
| DOA-04 | P1: Doar tinta | - | Pending |
| DOA-05 | P1: Doar tinta | - | Pending |
| DOA-06 | P1: Doar tinta | - | Pending |
| DOA-07 | P1: Doar tinta | - | Pending |
| DOA-08 | P1: Doar tinta | - | Pending |
| DOA-09 | P1: Doar tinta | - | Pending |
| DOA-10 | P1: Doar tinta | - | Pending |
| DOA-11 | P1: Doar tinta | - | Pending |
| DOA-12 | P1: Doar tinta | - | Pending |
| PED-01 | P1: Pedir tinta | - | Pending |
| PED-02 | P1: Pedir tinta | - | Pending |
| PED-03 | P1: Pedir tinta | - | Pending |
| PED-04 | P1: Pedir tinta | - | Pending |
| PED-05 | P1: Pedir tinta | - | Pending |
| PED-06 | P1: Pedir tinta | - | Pending |
| PED-07 | P1: Pedir tinta | - | Pending |
| PED-08 | P1: Pedir tinta | - | Pending |
| PED-09 | P1: Pedir tinta | - | Pending |
| PED-10 | P1: Pedir tinta | - | Pending |
| PED-11 | P1: Pedir tinta | - | Pending |
| PED-12 | P1: Pedir tinta | - | Pending |
| PED-13 | P1: Pedir tinta | - | Pending |
| PED-14 | P1: Pedir tinta | - | Pending |
| ADM-01 | P1: Curadoria do admin | - | Pending |
| ADM-02 | P1: Curadoria do admin | - | Pending |
| ADM-03 | P1: Curadoria do admin | - | Pending |
| ADM-04 | P1: Curadoria do admin | - | Pending |
| ADM-05 | P1: Curadoria do admin | - | Pending |
| ADM-06 | P1: Curadoria do admin | - | Pending |
| ADM-07 | P1: Curadoria do admin | - | Pending |
| ADM-08 | P1: Curadoria do admin | - | Pending |
| ADM-09 | P1: Curadoria do admin | - | Pending |
| ADM-10 | P1: Curadoria do admin | - | Pending |
| ADM-11 | P1: Curadoria do admin | - | Pending |
| ADM-12 | P1: Curadoria do admin | - | Pending |
| ADM-13 | P1: Curadoria do admin | - | Pending |
| ADM-14 | P1: Curadoria do admin | - | Pending |
| ADM-15 | P1: Curadoria do admin | - | Pending |
| ADM-16 | P1: Curadoria do admin | - | Pending |
| ADM-17 | P1: Curadoria do admin | - | Pending |
| ADM-18 | P1: Curadoria do admin | - | Pending |
| LST-01 | P1: Listas de opções | - | Pending |
| LST-02 | P1: Listas de opções | - | Pending |
| LST-03 | P1: Listas de opções | - | Pending |
| LST-04 | P1: Listas de opções | - | Pending |
| LST-05 | P1: Listas de opções | - | Pending |
| LST-06 | P1: Listas de opções | - | Pending |
| PTO-01 | P2: Pontos de coleta | - | Pending |
| PTO-02 | P2: Pontos de coleta | - | Pending |
| PTO-03 | P2: Pontos de coleta | - | Pending |

**Coverage:** 77 total, 0 mapped to tasks, 77 unmapped ⚠️

---

## Sources

- Protótipo `Joojjuuk/BancoDeTintas` (PHP/PDO, XAMPP): origem do domínio, dos atributos da tinta e dos 3 pontos de coleta. Sem capturas de tela: a arte nasce depois, no `DESIGN.md`.
- Respostas do usuário nesta conversa: stack, limites, validade, admin.

---

## Success Criteria

- [ ] Ciclo completo (doar, autorizar, pedir, aprovar, retirar) passa em teste de ponta a ponta contra Postgres.
- [ ] Zero rota de admin acessível a usuário comum.
- [ ] Catálogo com 500 tintas responde em menos de 2 s na máquina local.
