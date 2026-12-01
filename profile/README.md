<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./banner-escuro.svg">
    <img alt="Apprumo — suas finanças no prumo" src="./banner-claro.svg" width="100%">
  </picture>
</p>
<p align="center">
  <strong>Plataforma de controle financeiro pessoal.</strong><br>
  Despesas, rendas, cartões, parcelas, metas e reservas em um só lugar, com projeções que você pode confiar.
</p>
<p align="center">
  <img alt="Status: em construção" src="https://img.shields.io/badge/status-em%20constru%C3%A7%C3%A3o-F59E0B?style=flat-square">
  <img alt="Idioma: pt-BR" src="https://img.shields.io/badge/idioma-pt--BR-536775?style=flat-square">
</p>

---
 
## Sobre
 
O **Apprumo** nasce para responder a uma pergunta simples: *quanto eu posso gastar de verdade?*
 
Para isso, ele cruza o que entra, o que sai e o que já está comprometido (parcelas, faturas, metas e reservas) e mostra quatro saldos: **atual**, **previsto**, **comprometido** e **livre**.
 
## O que vem por aí
 
<table>
  <tr>
    <td width="33%" valign="top">
      <strong>Despesas e rendas</strong><br>
      <sub>Fixas, variáveis e extras, com categorias e controle mensal.</sub>
    </td>
    <td width="33%" valign="top">
      <strong>Cartões e faturas</strong><br>
      <sub>Vários cartões, limite, faturas e compras parceladas.</sub>
    </td>
    <td width="33%" valign="top">
      <strong>Parcelamentos</strong><br>
      <sub>Parcelas geradas automaticamente e pagas uma a uma.</sub>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <strong>Objetivos</strong><br>
      <sub>Metas com aportes e acompanhamento de progresso.</sub>
    </td>
    <td valign="top">
      <strong>Reserva de emergência</strong><br>
      <sub>Simplificada, por custo de vida ou híbrida.</sub>
    </td>
    <td valign="top">
      <strong>Planejamento</strong><br>
      <sub>“Quero juntar R$ 20.000 em 12 meses”, com o aporte mensal calculado.</sub>
    </td>
  </tr>
</table>
## Repositórios
 
| | Repositório | Stack |
|---|---|---|
| **API** | [`backend`](https://github.com/Apprumo/backend) | ![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-6.1-092E20?style=flat-square&logo=django&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) |
| **Web** | [`frontend`](https://github.com/Apprumo/frontend) | ![Angular](https://img.shields.io/badge/Angular-22-DD0031?style=flat-square&logo=angular&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind-v4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white) |
 
## Arquitetura
 
```mermaid
flowchart LR
    U([Usuário]) --> W["Web<br/>Angular · Vercel"]
    W -- "REST + JWT" --> A["API<br/>Django REST Framework"]
    A --> P[(PostgreSQL)]
    A --> Q["Celery + Redis<br/>tarefas assíncronas"]
```
 
## Princípios
 
- **Uma fonte da verdade.** Toda regra e todo cálculo financeiro ficam na API; a interface só exibe.
- **Seus dados são só seus.** Isolamento completo entre usuários.
- **Previsibilidade.** Projeções consistentes mês a mês, sem surpresas.
- **Feito em português.** Código, API, testes e documentação em pt-BR.
## Roadmap
 
| Etapa | Escopo | Situação |
|---|---|---|
| **MVP** | Autenticação, despesas, rendas, categorias, parcelamentos, cartões, objetivos, reserva e cálculo mensal | Em planejamento |
| **Investimentos** | Demonstrativo da carteira, aportes, resgates e rentabilidade | Planejado |
| **Futuro** | Importação de faturas em PDF, Open Finance, notificações, dashboards e análise com IA | Ideias |
 
---
 
<p align="center">
  <sub>Desenvolvido por <strong>Iasmin Borba</strong> · projeto de estudo e evolução contínua</sub>
</p>
 
