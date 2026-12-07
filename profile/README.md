# 🏋️ BarbiApp

> *A academia inteira no celular do aluno, a gestão na mão de quem cuida dela.*

Plataforma de gestão de academias que conecta academia, equipe e aluno num só lugar. O aluno acompanha treino, aulas, evolução física e mensalidades pelo app; a academia gerencia alunos, matrículas, planos, cobranças e aulas pelo app ou pelo computador, com a própria identidade visual.

Projeto final desenvolvido em equipe, reunindo as matérias de **Desenvolvimento Mobile** e **Microsserviços**.

🌐 **[CONHEÇA O PROJETO](https://aamandabraun.github.io/interactive-gym-landing/)**: apresentação interativa com o app e o painel para testar no navegador ou no celular.

<br>

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white)

<br>

## 📸 Telas

### App do aluno
<table>
  <tr>
    <td align="center"><img src="img/aluno-inicio.jpg" width="140" alt="Início do aluno"><br><sub><b>Início</b><br>BarbiApp · escuro</sub></td>
    <td align="center"><img src="img/aluno-aulas.jpg" width="140" alt="Aulas com reserva de vaga"><br><sub><b>Aulas</b><br>Neon · escuro</sub></td>
    <td align="center"><img src="img/aluno-evolucao.jpg" width="140" alt="Evolução física com gráfico do peso"><br><sub><b>Evolução</b><br>Natureza · claro</sub></td>
    <td align="center"><img src="img/aluno-perfil.jpg" width="140" alt="Perfil com escolha de tema"><br><sub><b>Perfil</b><br>BarbiApp · escuro</sub></td>
  </tr>
</table>

### App da academia
<table>
  <tr>
    <td align="center"><img src="img/academia-painel.jpg" width="140" alt="Painel do administrador"><br><sub><b>Painel</b><br>Energia · claro</sub></td>
    <td align="center"><img src="img/academia-aulas.jpg" width="140" alt="Grade de aulas coletivas"><br><sub><b>Aulas coletivas</b><br>Minimalista · claro</sub></td>
    <td align="center"><img src="img/academia-perfil-aluno.jpg" width="140" alt="Perfil do aluno com bioimpedância"><br><sub><b>Perfil do aluno</b><br>Brutalista · escuro</sub></td>
  </tr>
</table>

### Painel web
<img src="img/web-dashboard.jpg" width="560" alt="Dashboard do painel web com alunos, convites, matrículas, cobranças e aulas do dia">

### Tema da unidade
<img src="img/temas.png" width="560" alt="Os 10 estilos de tema prontos">

<br>

## 🚀 Funcionalidades

### Para o aluno
- ✅ Ativação da conta por convite enviado pelo WhatsApp
- ✅ Fichas de treino montadas pelo próprio aluno: dias fixos, vezes por semana ou rodízio
- ✅ Treino anotado na hora: o Início sugere o próximo treino da ficha, o aluno registra séries e cargas, e o dia entra na frequência, mesmo sem internet
- ✅ Sequência de dias, calendário de frequência e histórico de treinos
- ✅ Aulas coletivas com reserva de vaga e caixa de avisos
- ✅ Evolução física com bioimpedância e gráfico do peso
- ✅ Matrícula, mensalidades e novidades da academia

### Para a academia
- ✅ Painel com alunos ativos, convites pendentes e matrículas que vencem
- ✅ Cadastro de alunos com acompanhamento de cada etapa do convite
- ✅ Gestão de planos, matrículas, cobranças, avaliações e aulas coletivas
- ✅ Tema da unidade: 10 estilos prontos ou um tema do zero, aplicado no app e no painel

<br>

## 📚 Matérias

### 📱 Desenvolvimento Mobile: o app em Flutter
O centro do projeto é um único app para Android e iOS, usado tanto pelo aluno quanto pela equipe da academia, cada um com as próprias abas.

- **Arquitetura em camadas:** telas, ViewModels, repositórios e serviços, cada camada falando só com a de baixo
- **Design system próprio:** tokens de cor, tipografia e espaçamento, 21 componentes reutilizáveis e tema Claro, Escuro ou Sistema
- **Tema por unidade:** cores e fonte da academia aplicadas em tempo real, com contraste garantido
- **Autenticação completa:** convite, login, sessão renovada ao abrir o app, recuperação de senha por deep link e acesso por perfil
- **Acessibilidade e responsividade:** um teste abre cada tela em celular pequeno, em paisagem e com fonte dobrada, e falha se algo estourar
- **Funciona sem internet:** banco local SQLite guarda fichas e treinos, e uma fila envia o que foi anotado offline quando a conexão volta
- **Qualidade contínua:** a cada PR, o GitHub Actions roda a análise estática e mais de 1.200 testes
- **52 telas** com estados de carregando, vazio, erro e sucesso

### 🧩 Microsserviços: os serviços em volta da API
A API em NestJS é a única fonte de dados do sistema. Em volta dela rodam serviços separados, cada um atrás de uma interface e opcional: se um cair, o resto segue funcionando.

| Serviço | Tecnologia | O que faz |
|---------|------------|-----------|
| 💬 WhatsApp | Evolution API em contêiner Docker, com banco próprio | Envia convites e links de senha; entrega e leitura voltam por webhook protegido |
| 🔔 Push | Firebase | Leva os avisos ao celular; sem ele, ficam na caixa de avisos do app |
| ⏱️ Segundo plano | Trabalhos dentro da API | Fila de envio dos convites e lembretes automáticos de hora em hora |

<br>

## 🗂️ Repositórios

O código fica em repositórios privados. O app e o painel são clientes da mesma API.

| Repositório | Função | Stack |
|-------------|--------|-------|
| 🔒 `app` | App mobile para alunos e administradores | Flutter |
| 🔒 `web` | Painel de gestão no computador, só para administradores | Next.js |
| 🔒 `api` | Backend, regras de negócio e banco de dados | NestJS + PostgreSQL |
| 🌐 [`interactive-gym-landing`](https://github.com/aamandabraun/interactive-gym-landing) | Apresentação interativa do projeto | HTML, CSS e JavaScript |

```
App (Flutter) ──┐
                ├──▶ API (NestJS) ──▶ PostgreSQL
Web (Next.js) ──┘        │
                         ├──▶ WhatsApp (Evolution API · Docker)
                         └──▶ Push (Firebase)
```

<br>

## 📊 Em Números

| 📱 Telas no app | 🧱 Componentes | 🔌 Endpoints na API | 🧪 Testes automáticos |
|:---:|:---:|:---:|:---:|
| **52** | **21** | **99** | **1.793** |

<br>

## 🔭 Próximos Passos

- 🚀 **Publicação na nuvem:** API, banco e WhatsApp em contêineres, com deploy automático a cada merge na `main`
- 💳 **Pagamento com cartão:** o aluno paga a mensalidade pelo Stripe direto no app, e a cobrança é baixada sozinha
- 🔔 **Notificações no celular:** avisos de aula, cobrança e novidades chegando como push, mesmo com o app fechado
- 💬 **WhatsApp oficial:** convites e links de senha pela API oficial da Meta, no lugar da Evolution
- 🔗 **Integrações:** catraca, sistema de gestão e relógios esportivos da academia conversando com o BarbiApp por API e webhooks
- 🏆 **Gamificação:** pontos por treino, trocados por produtos da academia
- 🧱 **Maior personalização:** um aplicativo modular para cada tipo de negócio

<br>

## 👥 Equipe

- **Amanda** — UI/UX e design system · [@aamandabraun](https://github.com/aamandabraun)
- **Gabriel** — Integrações e full stack · [@gabrielblankk](https://github.com/gabrielblankk)
- **Juan** — Arquitetura e backend · [@vectr444](https://github.com/vectr444)
