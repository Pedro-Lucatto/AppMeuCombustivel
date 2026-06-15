# AppMeuCombustivel

App feito em .NET MAUI pra calcular qual combustível compensa mais na hora de abastecer: etanol ou gasolina.

A lógica é a regra clássica dos 70% — se o preço do etanol estiver acima de 70% do valor da gasolina, a gasolina compensa mais. Caso contrário, o etanol é a melhor escolha.

## Funcionalidade

- Entrada do preço do etanol e da gasolina
- Cálculo automático baseado na proporção de 70%
- Exibição do resultado na tela

## Estrutura do projeto

AppMeuCombustivel/
├── AppMeuCombustivel.slnx
├── README.md
├── .gitignore
├── .gitattributes
└── AppMeuCombustivel/
    ├── App.xaml                    # Configuração inicial dos recursos visuais
    ├── App.xaml.cs                 # Criação da janela principal
    ├── AppShell.xaml               # Estrutura de navegação (Shell)
    ├── AppShell.xaml.cs
    ├── MainPage.xaml               # Interface com inputs e botão
    ├── MainPage.xaml.cs            # Lógica de cálculo dos combustíveis
    ├── MauiProgram.cs              # Ponto de entrada do MAUI
    ├── AppMeuCombustivel.csproj
    ├── Platforms/
    │   ├── Android/
    │   ├── iOS/
    │   ├── MacCatalyst/
    │   └── Windows/
    └── Resources/
        ├── AppIcon/
        ├── Fonts/
        ├── Images/
        ├── Raw/
        ├── Splash/
        └── Styles/

## Tecnologias

- .NET 10
- .NET MAUI
- C# / XAML

## Como executar

```bash
dotnet build
dotnet run --project AppMeuCombustivel
Requer o .NET SDK 10 com a workload MAUI instalada:
dotnet workload install maui
Plataformas alvo
- Android (API 21+)
- iOS 15.0+
- Mac Catalyst 15.0+
- Windows 10 (build 17763+)

---
