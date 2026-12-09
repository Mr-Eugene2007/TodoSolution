# Todo.Core

Библиотека классов на .NET 10.0 для управления списком задач с поддержкой сериализации и загрузки данных в формате JSON.

## Подключение пакета из GitHub Packages

### 1. Через CLI (.NET)
Добавьте источник пакетов GitHub Packages и установите библиотеку в целевой проект:

```bash
dotnet nuget add source "[https://nuget.pkg.github.com/Mr-Eugene2007/index.json](https://nuget.pkg.github.com/Mr-Eugene2007/index.json)" --name "github" --username <ВАШ_GITHUB_ЛОГИН> --password <ВАШ_GITHUB_TOKEN>
dotnet add package Todo.Core --version 0.1.0