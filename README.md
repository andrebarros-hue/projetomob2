# Ciclo

Aplicativo Flutter de hábitos para Android, com interface em português, arquitetura **MVVM**, design system próprio e funcionamento offline por meio de um **MockServer embutido**.

> Credenciais de demonstração: `lia@ciclo.app` / `123456`

---

## Avaliação (checklist do professor)

| Aspecto | Status |
| --- | --- |
| Arquitetura MVVM | Model (`ciclo_core`) · ViewModel (`HabitsViewModel`, `LoginViewModel`, `SessionStore`) · View (`lib/scenes`) |
| Padrões de código | Repositórios, transporte intercambiável, ChangeNotifier, estados loading/erro/vazio |
| Design system | Pacote `ciclo_design_system` com tokens, tema e componentes; amostra na aba **Sistema** |
| Funcionalidade | Login, painel do dia, lista, detalhe, criar/editar/excluir, toggle, perfil, restore |
| UI / UX | Tipografia Fraunces + Outfit, cores editoriais, feedback visual, navegação clara |
| MockServer | Embutido em memória + servidor HTTP Node.js em `mock/` (mesmo contrato) |
| GitHub | Projeto versionado, documentação e mock incluídos |

Documentação de arquitetura detalhada: [`docs/architecture.md`](docs/architecture.md)

---

## Execução rápida no Android Studio

1. Instale o Flutter SDK e os plugins **Flutter** e **Dart** no Android Studio.
2. Abra a pasta do projeto (a que contém `pubspec.yaml`).
3. Execute `flutter pub get` no terminal.
4. Inicie um emulador Android ou conecte um aparelho com Depuração USB.
5. Selecione o dispositivo e pressione **Run**.
6. Entre com `lia@ciclo.app` e `123456`.

O app já começa conectado ao **mock embutido**. Não é necessário iniciar Node.js para a primeira execução.

---

## Estrutura principal

```
lib/
  app/                  # serviços, sessão, navegação, helpers
  viewmodels/           # HabitsViewModel (MVVM)
  scenes/               # Views (login, home, hábitos, perfil, design system)
packages/
  ciclo_core/           # Modelos, repositórios, transporte, MockServer embutido
  ciclo_design_system/  # Tokens, tema e componentes visuais
mock/                   # MockServer HTTP opcional (Node.js)
docs/                   # API, design system, arquitetura, guia de conexão
```

| Caminho | Responsabilidade |
| --- | --- |
| `lib/viewmodels/` | ViewModels (estado + comandos) |
| `lib/scenes/` | Telas (Views) |
| `packages/ciclo_core/` | Models, repositories, transport, mock embutido |
| `packages/ciclo_design_system/` | Tema, tokens e componentes |
| `mock/` | Mock HTTP opcional em Node.js |
| `docs/api.md` | Contrato de requests, responses e erros |
| `docs/architecture.md` | Explicação da arquitetura MVVM |
| `docs/design-system.md` | Tokens, tipografia e componentes |
| `docs/conectar-ao-mock.md` | Guia textual da integração |
| `COMO-CONECTAR-AO-MOCK.pdf` | Guia completo para apresentação |

---

## Alternar entre mock embutido e mock HTTP

O padrão está em `lib/main.dart`:

```dart
runApp(CicloApp(services: AppServices.mock()));
```

Para usar o servidor HTTP local no emulador Android:

```dart
runApp(CicloApp(services: AppServices.http("http://10.0.2.2:4010/v1")));
```

O Android já possui `INTERNET` e `usesCleartextTraffic` configurados para o mock local.

### Iniciar o mock HTTP (opcional)

Com Node.js 18 ou superior, na raiz do projeto:

```bash
node mock/server.mjs
curl http://localhost:4010/v1/health
```

Validar o contrato:

```bash
node --test mock/logic.test.mjs
```

---

## Funcionalidades

- **Login** com validação de campos e erros da API
- **Hoje**: hábitos do dia, progresso e atalhos
- **Hábitos**: busca, filtros, toggle, detalhe, criação e edição
- **Perfil**: dados do usuário, modo do transporte, restore de amostras
- **Sistema**: catálogo vivo do design system
- Estados de **carregamento**, **erro com retry** e **lista vazia** em todas as listas

---

## Testes

```bash
flutter test
node --test mock/logic.test.mjs
```

---

## Publicar no GitHub

```bash
git init   # se ainda não for repositório
git add .
git commit -m "feat: app Ciclo completo com MVVM, design system e MockServer"
git branch -M main
git remote add origin https://github.com/SEU_USUARIO/ciclo.git
git push -u origin main
```

Inclua a pasta `mock/` no repositório (já está versionada). O MockServer embutido fica em `packages/ciclo_core/lib/src/mock_server.dart`.
