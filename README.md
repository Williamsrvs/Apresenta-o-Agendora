<p align="center"><img src="app/static/img/agendora-logo.png" alt="Agendora" width="360"></p>

# Agendora — Plataforma de agendamento online multi-estabelecimento

*Agende • Organize • Conquiste*

Plataforma **SaaS multi-tenant** de agendamento para qualquer negócio que trabalha com hora marcada:
barbearias, salões de beleza, estúdios de estética, clínicas, consultórios e outros.

O cliente agenda por um **link público** (ou pela própria área do cliente), recebe a **confirmação no WhatsApp**
com posição na fila e horário previsto, e é **encaixado automaticamente** quando alguém cancela.
O estabelecimento controla a **capacidade diária**, opera o dia em tempo real, cobra por **Pix (ou link de pagamento)**
no provedor que preferir e acompanha **dashboards e relatórios**. Cada novo estabelecimento começa com
**30 dias de teste gratuito**.

> Projeto desenvolvido a partir do pacote de especificação (PRD/PRS) "Sistema de Agendamento Multi-tenant",
> adaptado para **PostgreSQL** + **Flask** + **HTMX**. Veja [docs/ADAPTACAO-LOCAL.md](docs/ADAPTACAO-LOCAL.md).

---

## Sumário
1. [Perfis de usuário](#1-perfis-de-usuário)
2. [Funcionalidades](#2-funcionalidades)
3. [Regras de negócio](#3-regras-de-negócio)
4. [Pagamentos (qualquer provedor)](#4-pagamentos-qualquer-provedor)
5. [WhatsApp e e-mail](#5-whatsapp-e-e-mail)
6. [Segurança e LGPD](#6-segurança-e-lgpd)
7. [Visual e usabilidade](#7-visual-e-usabilidade)
8. [Arquitetura](#8-arquitetura)
9. [Instalação](#9-instalação)
10. [Configuração (.env)](#10-configuração-env)
11. [Comandos administrativos](#11-comandos-administrativos)
12. [Rotinas automáticas](#12-rotinas-automáticas)
13. [Testes](#13-testes)
14. [Mapa de telas (rotas)](#14-mapa-de-telas-rotas)
15. [Estrutura do projeto](#15-estrutura-do-projeto)
16. [Colocando em produção](#16-colocando-em-produção)
17. [Decisões e limitações conhecidas](#17-decisões-e-limitações-conhecidas)
18. [Página de divulgação](#18-página-de-divulgação)
19. [Marca e contato](#19-marca-e-contato)

---

## 1. Perfis de usuário

| Perfil | Quem é | Acesso |
|---|---|---|
| **Cliente** | Quem agenda o serviço | Link público do estabelecimento (sem conta) **ou** área do cliente (`/cliente`) com conta própria |
| **Profissional** | Quem atende | Painel do dia, fila de espera, cobrança |
| **Lojista** | Dono/gestor do estabelecimento | Tudo do profissional + gestão, relatórios e configurações |
| **DEV (desenvolvedor)** | Quem mantém e vende a plataforma (Date Analytics) | Console `/dev`: lojistas, contratos, logs de erro e desempenho |

O lojista também opera as telas do profissional. Os três acessos são **separados**:
- **DEV** entra só por `/dev/entrar` (usuário + senha) e só vê o console DEV;
- **lojista/profissional** entra por `/login` (e-mail + senha ou link por e-mail) — contas DEV são recusadas ali;
- **cliente** entra por `/cliente/entrar` (WhatsApp/e-mail + senha).

---

## 2. Funcionalidades

### 2.1 Cliente
- **Link público de agendamento** (`/agendar/<estabelecimento>`): escolha do serviço (nome, duração e preço),
  da data (só dias de funcionamento) e do horário livre.
- **Dia lotado**: a tela avisa, indica a **próxima data com vaga** e oferece a **fila de espera** daquele dia.
- **Cadastro rápido** (nome + WhatsApp) ou **conta de cliente** com WhatsApp **confirmado por código**.
- **Agendamento com 1 clique** para quem está logado (dados preenchidos pela conta).
- **Comprovante online** (`/agendamento/<código>`) com status, posição na fila e horário previsto, atualizado sozinho.
- **Área do cliente** (`/cliente`): próximos agendamentos de **todos os estabelecimentos**, fila de espera, histórico,
  "Agendar de novo", cancelamento (libera a vaga e encaixa o próximo da fila), edição de dados e troca de senha.
- **Busca de estabelecimentos** por nome, bairro ou cidade.
- Avisos no WhatsApp: confirmação, entrada na fila, **encaixe** e cancelamento.

### 2.2 Profissional
- **Hoje** (tempo real): lista do dia por ordem de fila, com contadores (agendados, aguardando, em atendimento,
  concluídos, vagas restantes) e filtro "meus clientes / todos".
- Ações por atendimento: **Iniciar atendimento → Concluir**, **Marcar falta**, **Cancelar** (com encaixe automático)
  e cronômetro do atendimento em andamento.
- **Fila de espera do dia** e encaixes realizados.
- **Cobrança**: gera Pix (QR + copia e cola) ou link de pagamento no provedor do estabelecimento, acompanha a
  confirmação ao vivo e permite **confirmação manual** quando o provedor não confirma sozinho.

### 2.3 Lojista
- **Primeiros passos** (onboarding) com checklist e o link público para divulgar.
- **Dashboard**: atendidos hoje, em espera, ocupação e valor recebido; gráficos de atendidos × em espera e de ocupação;
  **duração média real × estimada por serviço** (medida do início ao fim de cada atendimento).
- **Agenda semanal**: filtros "amanhã" e "semana atual", navegação entre semanas, ocupação por dia (ex.: 18/20),
  atribuição de profissional, cancelamento com motivo e **agendamento manual**.
- **Fila de espera** por data, com o status da notificação de cada cliente.
- **Caixa do dia**: totais por forma de pagamento, transações e atendimentos concluídos ainda sem pagamento.
- **Clientes**: busca, visitas, faltas, último atendimento e histórico (agendamentos e mensagens).
- **Relatórios imprimíveis** (ou "Salvar PDF" pelo navegador): **semanal** (capacidade, agendados, concluídos,
  cancelamentos, faltas, ocupação, encaixes, duração média) e **diário financeiro** por forma de pagamento.
- **Configurações**:
  - dados do estabelecimento, logo e link público (copiar / compartilhar no WhatsApp);
  - **funcionamento**: dias abertos, horários, **capacidade máxima por dia da semana**, intervalo entre horários e
    **exceções de data** (feriado, folga ou capacidade diferente);
  - **serviços** (nome, duração, preço, ordem; desativar sem apagar o histórico);
  - **profissionais** (com ou sem login; convite por e-mail);
  - **pagamentos** (provedor e credenciais — ver seção 4);
  - **WhatsApp** do estabelecimento (opcional — sem ele, usa o WhatsApp da plataforma);
  - **assinatura**: dias restantes do teste, histórico e contato para contratar.
- O próprio lojista pode **criar a conta** em `/criar-conta` e começar o teste de 30 dias.

### 2.4 Console DEV (desenvolvedor) — `/dev`
Login próprio em **`/dev/entrar`**, separado do lojista e do cliente. A sessão do console só vale se foi aberta por ali.
Menu do DEV:
- **Painel administrativo** (`/dev/`): saúde do sistema (aplicação, latência e espaço do banco, CPU, erros em aberto,
  requisições e tempo de resposta da última hora) e resumo dos lojistas.
- **Central do lojista** (`/dev/central`): lojistas cadastrados, em teste, com contrato ativo, suspensos, testes vencendo,
  mensalidades vencidas, receita mensal, conversão, gráfico de cadastros × conversões e lista "Precisa de atenção".
- **Lojistas** (`/dev/lojistas`): abas com contagem, busca, filtros, ações rápidas (+7 dias, suspender/reativar, WhatsApp)
  e exportação em planilha. Na **ficha** de cada lojista: **ativar, suspender, reativar ou cancelar o acesso**, prazo do
  teste (+7/+15/+30 dias ou data exata), plano, mensalidade, "pago até", "Recebi o pagamento", anotações internas,
  reenviar acesso, profissionais, uso e histórico.
- **Novo lojista** (`/dev/lojistas/novo`): cadastra a loja e envia o convite ao responsável.
- **Desempenho** (`/dev/desempenho`): usuários (lojistas, profissionais, clientes, contas de cliente, acessos 24h),
  **clientes e volume de dados por lojista**, agendamentos por dia (30 dias), **CPU, memória e disco do servidor**,
  requisições (volume, tempo médio, p95, erros 5xx, telas mais lentas) e **banco de dados** (espaço ocupado × capacidade,
  conexões, latência, cache, tabelas que mais ocupam espaço). A parte "ao vivo" se atualiza a cada 15 s.
  A capacidade do banco vem de `DB_STORAGE_LIMIT_MB` (Neon gratuito = 512). A CPU do próprio banco fica no painel da Neon.
- **Logs de erro** (`/dev/logs`): todo erro da aplicação, das rotinas automáticas e das integrações é gravado
  automaticamente (tabela `error_logs`), **agrupado** por tipo/local com número de ocorrências, rota, usuário, loja e
  traceback. Filtros, gráfico por hora, "Resolver", "Resolver todos" e "Gerar erro de teste". Resolvidos há mais de 30 dias
  e registros com mais de 90 dias são apagados todo dia às 04:00 (rotina `purge_error_logs`).
- **WhatsApp da plataforma**: status, conexão por QR Code e mensagem de teste.

---

## 3. Regras de negócio
- **Capacidade diária**: o número de agendamentos de um dia **nunca** ultrapassa o limite configurado. A criação é
  atômica no banco (trava por estabelecimento + data); testado com 20 pedidos simultâneos para 1 vaga.
- Exceções de data têm prioridade sobre a tabela semanal; dia fechado não aparece para o cliente.
- Cada horário aceita até **N clientes simultâneos**, onde N = profissionais ativos (mínimo 1).
- **Posição na fila e horário previsto** são calculados pela ordem dos horários e pela duração estimada dos serviços,
  e recalculados a cada cancelamento, falta ou encaixe.
- **Fila de espera**: só para dias lotados, sem duplicidade; ao cancelar ou marcar falta, o primeiro da fila é
  **encaixado automaticamente** e avisado pelo WhatsApp.
- **Status do atendimento**: aguardando → em atendimento → concluído (ou aguardando → falta). Faltas de dias passados
  são marcadas automaticamente às 23:59.
- Um mesmo WhatsApp não pode ter dois agendamentos ativos no mesmo dia.
- **Teste de 30 dias**: ao vencer, o estabelecimento fica **somente leitura** e o link público fica indisponível,
  até ser convertido ou ter o teste estendido. Aviso por e-mail 3 dias antes.
- Preço e duração do serviço ficam "congelados" no agendamento (alterações futuras não mudam o histórico).

---

## 4. Pagamentos (qualquer provedor)
O sistema **não depende de um banco ou gateway específico**. Em **Configurações → Pagamentos**, cada estabelecimento
escolhe onde recebe e informa só as credenciais da própria conta. O dinheiro cai direto na conta do estabelecimento.

| Provedor | Credenciais | Confirmação |
|---|---|---|
| **Mercado Pago** | Access token (+ assinatura do webhook) | Automática (webhook + consulta a cada minuto) |
| **InfinitePay** | InfiniteTag (+ chave de API opcional) | Automática via webhook com o sistema publicado na internet; senão, manual |
| **Banco — API Pix do Banco Central** (Itaú, Bradesco, Santander, BB, Inter, Sicoob, Sicredi, Caixa…) | URL da API, URL do token, Client ID/secret, certificado digital, chave Pix | Automática (consulta a cada minuto) |
| **Pix por chave** (qualquer banco, sem integração) | Chave Pix, nome e cidade do recebedor | Manual ("Confirmar recebimento") |

- O **Pix copia e cola** é gerado no padrão do Banco Central (BR Code com valor e identificador), validado contra o
  exemplo oficial.
- A **InfinitePay** gera um **link de pagamento** (Pix ou cartão): o cliente lê o QR com a **câmera** do celular e
  escolhe Pix na página da InfinitePay (esse QR não é lido pela área Pix do app do banco).
- Credenciais ficam **cifradas** e **nunca são exibidas novamente**; campos secretos em branco mantêm o valor salvo.
- O webhook nunca é usado como prova de pagamento: o sistema **sempre consulta o provedor** antes de dar baixa.
  Eventos repetidos são ignorados.
- Se o cliente pagar com cartão (InfinitePay), o caixa registra como cartão.
- Novos provedores: basta criar uma classe em `app/services/gateways/providers.py` (campos, `validate`,
  `create_charge`, `check_status`, `parse_webhook`) e registrá-la em `PROVIDERS`.

---

## 5. WhatsApp e e-mail
**Mensagens enviadas (somente saída, sem robô de conversa):** confirmação do agendamento (posição, data, horário
previsto e link do comprovante), entrada na fila, encaixe, cancelamento e códigos de verificação da área do cliente.

**Provedores do WhatsApp da plataforma** (em ordem de prioridade):
1. **Z-API Omni** (`ZAPI_CHANNEL_ID` + `ZAPI_SECRET_KEY` da conta);
2. **Z-API clássico** (`ZAPI_INSTANCE_URL` + `ZAPI_CLIENT_TOKEN`);
3. **Evolution API** (`EVOLUTION_API_URL` + `EVOLUTION_API_KEY`), que também permite um número por estabelecimento.

As mensagens entram em uma **fila com até 3 tentativas**; o envio é imediato e repetido a cada minuto.
O número da plataforma atende todos os estabelecimentos que não conectaram um número próprio.
Sem provedor configurado e com `WHATSAPP_LOG_ONLY=true`, as mensagens (e códigos) aparecem só no log do servidor.

**E-mail (Resend):** convites, recuperação de senha, link de acesso sem senha, avisos de fim do teste e mudanças de
assinatura. Sem `RESEND_API_KEY`, os e-mails e links aparecem no log do servidor.

---

## 6. Segurança e LGPD
- **Isolamento entre estabelecimentos no próprio banco** (Row Level Security): um usuário de um estabelecimento não
  lê nenhuma linha de outro — coberto por teste automatizado.
- Papéis de banco equivalentes a anônimo / autenticado / serviço; a aplicação troca de papel a cada transação.
- Senhas com hash; **bloqueio de 15 minutos** após 5 senhas erradas na área do cliente.
- **WhatsApp do cliente confirmado por código** (6 dígitos, 10 minutos, uso único, máx. 5 tentativas, reenvio a cada
  minuto) — impede que alguém use o número de outra pessoa.
- Proteção **CSRF** em todos os formulários; limite de tentativas por IP/telefone no agendamento público, no login e
  na recuperação de senha.
- Credenciais de pagamento e WhatsApp **cifradas** (cofre `vault`, chave `APP_ENCRYPTION_KEY`).
- Comprovante público por código aleatório de 128 bits, exibindo só o primeiro nome do cliente.
- **LGPD**: coleta mínima (nome, WhatsApp, e-mail opcional), finalidade declarada e consentimento de WhatsApp registrado.
- Auditoria: histórico de mudanças de status dos atendimentos e da assinatura.

---

## 7. Visual e usabilidade
- **Tema claro e escuro** com botão em todas as telas; a escolha fica salva no navegador (sem escolha, segue o aparelho).
- Menu lateral com **categorias recolhíveis** (lembra o que ficou aberto) e ícones; saudação personalizada no topo.
- Login e cadastro modernos, com painel ilustrado; área do cliente com **barra de navegação estilo app** no celular.
- Telas em **tempo real** (painel do dia, fila, caixa, agenda, comprovante) com atualização automática.
- Layout **responsivo** (celular, tablet, computador) e relatórios prontos para impressão.
- **Marca Agendora** em local padronizado: componente `partials/brand.html` (logo que troca sozinha no tema escuro,
  ícone do menu lateral e crédito do desenvolvedor) e favicon em `app/static/img/`.

---

## 8. Arquitetura
- **Backend:** Python 3.11+ / **Flask**, **psycopg 3** com pool de conexões.
- **Banco:** **PostgreSQL 15+** (em uso: PostgreSQL 18 no Neon). As regras críticas (capacidade, fila, encaixe,
  status, relatórios) são **funções do banco**; isolamento por RLS.
- **Frontend:** HTML renderizado no servidor (Jinja) + **HTMX** para atualizações parciais; Chart.js no dashboard;
  sem framework JavaScript pesado.
- **Rotinas:** APScheduler dentro do processo web (ou disparo externo por HTTP/CLI).
- **Integrações:** Mercado Pago, InfinitePay, API Pix do Banco Central, Z-API / Evolution API, Resend.

---

## 9. Instalação
Requisitos: **Python 3.11+** (testado com 3.13) e **PostgreSQL 15+** com um usuário que possa criar papéis
(o superusuário `postgres` ou o dono do banco no Neon).

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
python -m app.cli gen-key        # cole o resultado em APP_ENCRYPTION_KEY no .env
```

Preencha `DATABASE_URL` no `.env`, crie o banco vazio e aplique o schema:

```powershell
python -m app.cli init-db                       # tabelas, funções, RLS e migrações
python -m app.cli create-dev --user admin --name "Seu Nome"   # usuário DEV (a senha é pedida na tela)
python -m app.cli seed-demo                     # opcional: estabelecimento de demonstração
python run.py                                    # http://localhost:5000
```

Em um banco já existente, aplique só as novidades com `python -m app.cli migrate`.

**Dados de demonstração** (`seed-demo`): `http://localhost:5000/agendar/loja-demo`, lojista `dono@demo.local`,
profissional `profissional@demo.local` (senha `Demo1234`). Troque ou remova antes de usar com clientes reais.

---

## 10. Configuração (.env)

| Variável | Para quê |
|---|---|
| `DATABASE_URL` | Conexão do PostgreSQL (no Neon, a URL com `-pooler`; comandos de estrutura usam a conexão direta automaticamente) |
| `TEST_DATABASE_URL` | Banco dos testes — **apagado e recriado** a cada execução |
| `SECRET_KEY` | Chave das sessões (texto longo e aleatório) |
| `APP_ENCRYPTION_KEY` | Chave do cofre de credenciais (gere com `python -m app.cli gen-key`; guarde com segurança) |
| `PUBLIC_BASE_URL` | Endereço público do sistema (links do WhatsApp e webhooks) |
| `CRON_SECRET` | Senha das rotinas disparadas por HTTP (`/internal/jobs/<nome>`) |
| `ENABLE_SCHEDULER` | Executa as rotinas dentro do servidor (`true`/`false`) |
| `SALES_CONTACT_EMAIL` / `SALES_CONTACT_WHATSAPP` | Contato comercial exibido em "Assinatura" |
| `DB_STORAGE_LIMIT_MB` | Capacidade do banco em MB, usada no painel DEV > Desempenho (padrão 512 = Neon gratuito) |
| `ZAPI_OMNI_URL`, `ZAPI_CHANNEL_ID`, `ZAPI_SECRET_KEY` | WhatsApp da plataforma via Z-API Omni |
| `ZAPI_INSTANCE_URL`, `ZAPI_CLIENT_TOKEN` | WhatsApp da plataforma via Z-API clássico |
| `EVOLUTION_API_URL`, `EVOLUTION_API_KEY`, `EVOLUTION_PLATFORM_INSTANCE` | WhatsApp via Evolution API |
| `WHATSAPP_LOG_ONLY` | Desenvolvimento: sem provedor, só registra as mensagens no log |
| `RESEND_API_KEY`, `EMAIL_FROM` | Envio de e-mails |
| `PIX_FAKE_GATEWAY` | Desenvolvimento: simula pagamentos sem provedor (**nunca em produção**) |

As credenciais de pagamento **não** ficam no `.env`: cada estabelecimento cadastra as suas na tela de Pagamentos.

---

## 11. Comandos administrativos
```powershell
python -m app.cli gen-key                      # gera APP_ENCRYPTION_KEY
python -m app.cli init-db                      # banco novo: schema completo + migrações
python -m app.cli migrate                      # aplica migrações pendentes (db/migrations)
python -m app.cli create-dev [--user admin] [--name N]   # cria o DEV ou redefine a senha dele
python -m app.cli seed-demo                    # estabelecimento de demonstração
python -m app.cli run-job <nome>               # executa uma rotina manualmente
```
`create-dev` cria um usuário DEV (ou troca a senha de um existente). Esqueceu a senha do DEV? Rode o mesmo comando.
O DEV não fica vinculado a nenhuma loja. (`create-admin` é o nome antigo e continua funcionando.)

---

## 12. Rotinas automáticas
| Rotina | Frequência | O que faz |
|---|---|---|
| `send_whatsapp_notifications` | 1 min | Envia a fila de mensagens (até 3 tentativas) |
| `sync_pending_payments` | 1 min | Consulta o provedor das cobranças pendentes |
| `expire_pending_pix` | 15 min | Expira cobranças vencidas (depois de conferir no provedor) |
| `check_trial_expirations` | 03:00 | Suspende testes vencidos e avisa 3 dias antes |
| `mark_stale_no_shows` | 23:59 | Marca faltas de dias passados e expira filas antigas |

Com `ENABLE_SCHEDULER=true` rodam dentro do servidor. Também podem ser disparadas por
`POST /internal/jobs/<nome>` com `Authorization: Bearer <CRON_SECRET>` ou por `python -m app.cli run-job <nome>`.

---

## 13. Testes
```powershell
python -m pytest -q
```
21 testes, entre eles: concorrência no último horário (20 pedidos para 1 vaga), isolamento entre estabelecimentos,
feriado e próxima data, fila e encaixe com notificações, transições de status, estabelecimento vencido somente leitura,
área do cliente (código, bloqueio, isolamento, cancelamento) e pagamentos (Pix por chave, InfinitePay com webhook,
sigilo das credenciais). Os testes de banco usam `TEST_DATABASE_URL`; sem ela, só os testes estáticos rodam.

---

## 14. Mapa de telas (rotas)
| Área | Rotas principais |
|---|---|
| Página inicial | `/` |
| Agendamento público | `/agendar/<slug>`, `/agendar/<slug>/data-horario`, `/agendar/<slug>/cadastro`, `/agendamento/<código>` |
| Área do cliente | `/cliente`, `/cliente/entrar`, `/cliente/cadastro`, `/cliente/verificar`, `/cliente/agendar`, `/cliente/conta`, `/cliente/recuperar-senha` |
| Acesso (lojista/profissional/admin) | `/login`, `/criar-conta`, `/recuperar-senha`, `/redefinir-senha`, `/aceitar-convite` |
| Profissional | `/profissional/hoje`, `/profissional/fila-espera`, `/profissional/cobranca/<id>` |
| Lojista | `/painel/dashboard`, `/painel/agenda`, `/painel/fila-espera`, `/painel/caixa`, `/painel/clientes`, `/painel/relatorios/semanal`, `/painel/relatorios/diario`, `/painel/onboarding`, `/painel/configuracoes/*`, `/painel/assinatura` |
| DEV | `/dev/entrar`, `/dev/`, `/dev/central`, `/dev/lojistas`, `/dev/lojistas/novo`, `/dev/lojistas/<id>`, `/dev/desempenho`, `/dev/logs`, `/dev/whatsapp` (endereços antigos `/admin/...` redirecionam) |
| Integrações | `/webhooks/pagamentos/<provedor>`, `/internal/jobs/<nome>` |

Endereços antigos `/barbeiro/...` redirecionam para `/profissional/...`.

---

## 15. Estrutura do projeto
```
app/
  __init__.py            criação do app, CSRF, erros, filtros
  config.py              configurações (.env)
  db.py                  pool de conexões e papéis do banco
  auth.py                sessão, papéis e permissões
  jobs.py                rotinas agendadas
  cli.py                 comandos administrativos
  routes/                public, client, auth, barber (profissional), panel (lojista), admin, webhooks
  services/              booking, customer_portal, accounts, admin, payments, whatsapp, email, vault, errorlog, metrics
    gateways/            provedores de pagamento (Mercado Pago, InfinitePay, API Pix, Pix por chave) e gerador de Pix
  templates/             telas (Jinja + HTMX)
  static/                CSS e JavaScript
db/
  schemas.sql            schema completo (tabelas, funções, triggers, views, RLS)
  migrations/            002 área do cliente · 003 provedores de pagamento
docs/ADAPTACAO-LOCAL.md  mapeamento do pacote original (Supabase) para PostgreSQL local
marketing/index.html     página de divulgação para lojistas (estática)
tests/                   testes automatizados
```

---

## 16. Colocando em produção
- Servidor WSGI (ex.: `waitress-serve --call app:create_app`) atrás de HTTPS, com `debug` desligado.
- `PUBLIC_BASE_URL` com o endereço público (necessário para webhooks de pagamento e links do WhatsApp).
- `WHATSAPP_LOG_ONLY=false`, `PIX_FAKE_GATEWAY=false`, `SECRET_KEY` e `CRON_SECRET` fortes.
- Guarde `APP_ENCRYPTION_KEY` com segurança: sem ela, as credenciais salvas não podem ser lidas.
- Com mais de um processo web, deixe `ENABLE_SCHEDULER=true` em apenas um.
- Troque as senhas dos usuários de demonstração ou remova-os.

---

## 17. Decisões e limitações conhecidas
- **Mudanças em relação ao PDR original:** o cliente pode ter conta própria e cancelar sozinho; o lojista pode se
  cadastrar sozinho; pagamentos aceitam vários provedores; o "tempo real" usa atualização periódica (HTMX) em vez do
  Realtime do Supabase; o PDF dos relatórios é gerado pelo navegador ("Imprimir / Salvar PDF").
- **InfinitePay** não fornece código Pix pela API (só link de pagamento) e não tem ambiente de teste.
- **API Pix dos bancos:** os endereços e o certificado são informados pelo estabelecimento (variam por banco);
  ainda não validado com um banco real.
- A confirmação automática por webhook exige o sistema publicado na internet; localmente, valem a consulta periódica
  (Mercado Pago, bancos) ou a confirmação manual.
- Fora do escopo: lembrete antes do horário, robô de conversa no WhatsApp, escolha de profissional pelo cliente,
  pagamento antecipado e aplicativo nativo.

---

## 18. Página de divulgação
`marketing/index.html` é uma **página estática** (um único arquivo, sem servidor) para apresentar a plataforma a
lojistas e **fechar a implantação**. Pode ser publicada em qualquer hospedagem de site estático.
Usa a logo de `marketing/assets/` (publique a pasta junto). No início do arquivo há um bloco `CONFIG` para ajustar o **WhatsApp comercial**, o **e-mail** e o **link do teste grátis**.
O formulário de interesse monta a mensagem com os dados do lojista e abre o WhatsApp ou o e-mail.

---

## 19. Marca e contato
- **Sistema:** Agendora
- **Desenvolvedor:** Williams Rodrigues — Date Analytics
- **WhatsApp:** (82) 98109-0042 · **E-mail:** dateanalytics@outlook.com

Arquivos da marca: `app/static/img/agendora-logo.png` (fundo claro), `agendora-logo-dark.png` (fundo escuro),
`agendora-icon.png` / `agendora-icon-256.png` (ícone), `favicon.png` e `apple-touch-icon.png`.
A página de divulgação usa cópias em `marketing/assets/`.
# agendora
# Apresenta-o-Agendora
