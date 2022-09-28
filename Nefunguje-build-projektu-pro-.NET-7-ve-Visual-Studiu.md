Pokud máte problémy s buildem projektu pro .NET 7 ve Visual Studiu zkontrolujte:
- Máte nainstalováno .NET 7 SDK
  - Ověříte tak, že (ideálně ve složce, kde máte projekt) spustíte příkazy:
  - `dotnet --list-sdks` - ukáže seznam SDKs, které máte nainstalovány
  - `dotnet --version` - ukáže verzi .NET, která se defaultně použije
- Zkontrolujte ve Visual Studiu, že máte zaškrtnuto nastavení **Use previews of the .NET SDK**, je to na cestě Tools/Options/Environment/Preview Features
- Zkontrolujte, že máte aktuální verzi Visual Studia - pro .NET 7 je potřeba nejméně verze 17.2 (verzi najdete ve Visual Studio v sekci Help/About Microsoft Visual Studio)

Pokud potřebujete využívat různé verze .NET SDK na jednom systému, tak můžete specifickou verzi nastavit pro složku pomocí souboru [global.json](https://learn.microsoft.com/en-us/dotnet/core/tools/global-json), který vložíte do složky, pro kterou chcete nastavit verzi (platí i pro podsložky).