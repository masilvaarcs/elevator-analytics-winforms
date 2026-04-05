# Elevator Analytics - WinForms

Aplicação desktop em **C# WinForms** (.NET 4.7.2) para análise estatística de uso de elevadores, implementando a interface `IElevadorService`.

## Funcionalidades

- Andar menos utilizado
- Elevador mais/menos frequentado com período de fluxo
- Período de maior utilização do conjunto
- Percentual de uso por elevador (A-F)
- Leitura de dados de arquivo JSON

## Stack

- C# / .NET Framework 4.7.2
- WinForms
- Newtonsoft.Json
- LINQ

## Como executar

Abra `DesafioApisulMarcos.sln` no Visual Studio e execute (F5).

## Estrutura

```
├── Elevadores.cs              # Implementação IElevadorService (LINQ)
├── ElevadorModel.cs           # Modelo de dados
├── Entradas.cs                # Leitura do JSON
├── DataService.cs             # Serviço de dados externos
├── FrmTelaEstatisticas.cs     # Interface WinForms
├── dados/input.json           # Dados de entrada
└── README.md
```

## Autor

**Marcos Silva** — [LinkedIn](https://www.linkedin.com/in/marcosprogramador/)

## 📸 Evidências

<p align="center">
  <img src="docs/evidencia-card.svg" alt="Evidência do projeto" width="840">
</p>

