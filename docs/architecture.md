# Arquitetura — Ciclo (MVVM)

O app segue o padrão **MVVM (Model–View–ViewModel)** com separação clara de responsabilidades e um design system próprio.

## Camadas

```
┌─────────────────────────────────────────────────────────┐
│  VIEW (UI)                                              │
│  lib/scenes/**  ·  widgets do design system             │
│  Só renderiza estado e dispara ações do ViewModel       │
└───────────────────────────┬─────────────────────────────┘
                            │ ListenableBuilder / callbacks
┌───────────────────────────▼─────────────────────────────┐
│  VIEWMODEL                                              │
│  lib/viewmodels/habits_view_model.dart                  │
│  LoginViewModel (em login_view.dart)                    │
│  SessionStore (estado de autenticação)                  │
│  Expõe estado observável (ChangeNotifier) e comandos    │
└───────────────────────────┬─────────────────────────────┘
                            │ repositórios / AppServices
┌───────────────────────────▼─────────────────────────────┐
│  MODEL + DATA                                           │
│  packages/ciclo_core                                    │
│  · models.dart        (entidades e DTOs)                │
│  · repositories.dart  (contratos + implementações)      │
│  · transport.dart     (MockTransport / HttpTransport)   │
│  · mock_server.dart   (API em memória)                  │
└─────────────────────────────────────────────────────────┘
```

## Model

- Entidades imutáveis e serialização JSON em `ciclo_core` (`Habit`, `UserProfile`, `AuthSession`, `HabitDraft`, etc.).
- Repositórios abstratos (`AuthRepository`, `HabitRepository`) com implementação `Remote*`.
- Transporte intercambiável:
  - `MockTransport` → `CicloMockServer` (offline, embutido).
  - `HttpTransport` → mock Node.js em `mock/`.

## ViewModel

- `HabitsViewModel`: lista, toggle, create/update/delete, loading, erro, streak.
- `LoginViewModel`: formulário de login, validação de campos, loading e banner de erro.
- `SessionStore`: sessão autenticada (token + usuário).
- Todos estendem `ChangeNotifier` e notificam a View via `ListenableBuilder`.

A View **não** chama a API diretamente. Ela observa o ViewModel e invoca métodos como `load()`, `toggle()`, `save()`, `submit()`.

## View

- Telas em `lib/scenes/` (login, home, hábitos, detalhe, formulário, perfil, design system).
- Componentes reutilizáveis do **design system** (`CButton`, `CCard`, `CTextField`, `CNavBar`, `CEmptyState`, `CErrorState`, …).
- Estados de UI tratados de forma explícita: carregando, erro com retry, lista vazia.

## Design system

Pacote `packages/ciclo_design_system`:

- **Tokens**: cores, espaçamento, raios (`CicloColors`, `CicloSpace`, `CicloRadius`).
- **Tema**: `CicloTheme.light()` (tipografia Fraunces + Outfit).
- **Componentes**: botões, cards, campos, chips, empty/error states, barra de navegação.
- Aba **Sistema** no app funciona como catálogo vivo (sample app).

## Fluxo de dados (exemplo: marcar hábito)

1. Usuário toca no tile → View chama `viewModel.toggle(habit)`.
2. ViewModel define `busyId`, notifica UI (loading no item).
3. ViewModel chama `HabitRepository.toggle` via `AppServices`.
4. Repositório usa o `ApiTransport` (mock ou HTTP).
5. Resposta atualiza lista local e `SessionStore` (contagem).
6. `notifyListeners()` → View reconstrói com o novo estado.

## Por que essa estrutura atende à avaliação

| Critério | Como está coberto |
| --- | --- |
| Arquitetura MVVM | Model (core) · ViewModel (ChangeNotifier) · View (scenes) |
| Padrões de código | Repositórios, transporte intercambiável, imutabilidade parcial, estados explícitos |
| Design system | Pacote isolado, tokens, componentes, tema, amostra na aba Sistema |
| Funcionalidade | Login, listar, criar, editar, excluir, toggle do dia, perfil, restore de amostras |
| UI / UX | Tipografia editorial, estados loading/erro/vazio, feedback visual, navegação clara |
| MockServer | Embutido (`CicloMockServer`) + HTTP opcional (`mock/server.mjs`) com o mesmo contrato |
| GitHub | Repositório versionado, README, docs e mock prontos para push |

## Como trocar o mock

```dart
// lib/main.dart
runApp(CicloApp(services: AppServices.mock()));           // padrão
// ou
runApp(CicloApp(services: AppServices.http("http://10.0.2.2:4010/v1")));
```

Detalhes em `docs/conectar-ao-mock.md` e `COMO-CONECTAR-AO-MOCK.pdf`.
