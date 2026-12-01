# Apprumo

**Controle financeiro pessoal em uma única plataforma.**

O Apprumo centraliza a vida financeira do usuário: despesas, rendas, cartões de crédito, parcelamentos, objetivos, reserva de emergência, planejamento e investimentos.

---

## Repositórios

| Repositório | Stack | Papel |
|---|---|---|
| [**backend**](https://github.com/Apprumo/backend) | Python 3.12+ · Django 6.1 · DRF · PostgreSQL | API REST (`/api/v1/`), regras de negócio e todos os cálculos financeiros |
| [**frontend**](https://github.com/Apprumo/frontend) | Angular 22 · Spartan/ui · Tailwind v4 | SPA que consome a API e apresenta os dados ao usuário |

---

## Como as peças se encaixam

```mermaid
flowchart LR
    U([Usuário]) --> F["Frontend<br/>Angular 22 · Vercel"]
    F -- "HTTPS + JWT<br/>/api/v1/" --> B["Backend<br/>Django + DRF"]
    B --> DB[(PostgreSQL<br/>gerenciado)]
    B --> R[(Redis)]
    R --> C["Celery<br/>tarefas assíncronas"]
```

- **Frontend** hospedado na **Vercel**.
- **API** hospedada fora da Vercel, com **PostgreSQL gerenciado** (detalhes em `apprumo-backend/docs/hospedagem.md`).
- Comunicação via **JWT** (Simple JWT), com CORS liberado para o domínio do frontend.

---

## Princípios

- **Toda lógica financeira vive no backend.** O frontend não calcula saldo, reserva, parcela nem aporte: só chama a API e formata valores em reais.
- **Isolamento total por usuário.** Cada usuário enxerga apenas os próprios dados.
- **Previsibilidade e consistência.** Cálculos centralizados, integridade dos dados e separação de responsabilidades.
- **Português brasileiro em tudo.** Código, rotas, API, testes, mensagens e documentação.
- **Instantes em UTC** no banco; formatação local fica na apresentação.

---

## Funcionalidades

| Módulo | O que faz |
|---|---|
| Autenticação | Cadastro, login e JWT |
| Despesas | Fixas e variáveis, categorias personalizadas, status de pagamento, controle mensal |
| Rendas | Fixas e extras, aplicação automática em meses futuros |
| Parcelamentos | Geração automática de parcelas, pagamento individual, projeção futura |
| Cartões | Múltiplos cartões, limite, faturas e compras parceladas |
| Objetivos | Metas, aportes manuais, progresso e distribuição automática |
| Reserva de emergência | Simplificada, por custo de vida ou híbrida |
| Planejamento | Planos como "juntar R$ 20.000 em 12 meses" |
| Investimentos | Demonstrativo da carteira: ativos, aportes, resgates e rentabilidade |

### Tipos de saldo

| Saldo | Significado |
|---|---|
| Atual | Dinheiro disponível agora |
| Previsto | Projeção futura |
| Comprometido | Parcelas futuras já assumidas |
| Livre | Quanto ainda dá para gastar |

---

## Rodando localmente

**Backend** (`http://localhost:8000/api/v1`)

```bash
make requirements
make env
make banco   # Postgres local
```

Passo a passo completo em `docs/desenvolvimento.md`.

**Frontend** (`http://localhost:4200`)

Node `^22.22.3` (ver `.nvmrc`).

```bash
npm install
npm start
```

A URL da API fica em `src/app/nucleo/ambiente.ts`.

---

## Trabalho assistido por IA

Os dois repositórios seguem o mesmo fluxo, com a constituição de cada projeto em `AGENTS.md`:

| Comando | Uso |
|---|---|
| `/nova-feature` | Implementar uma funcionalidade nova |
| `/melhoria` | Evoluir algo que já existe |
| `/analisa-bug` | Investigar um problema |
| `/corrigir-bug` | Corrigir um problema já analisado |
| `/revisar` | Revisar o trabalho antes de integrar |

---

## Roadmap

- **MVP:** autenticação, despesas, rendas, categorias, parcelamentos, cartões, objetivos, reserva de emergência e cálculo mensal.
- **Fase 4:** investimentos (cadastro de ativos, aportes e resgates, demonstrativo agregado).
- **Depois:** dividendos e preço médio automático, importação de faturas em PDF, OCR, Open Finance, integração bancária, notificações, dashboards avançados e IA para análise financeira.

---

## Autora

**Iasmin Borba**

Projeto desenvolvido para estudos, organização financeira pessoal e evolução contínua da arquitetura do sistema.
