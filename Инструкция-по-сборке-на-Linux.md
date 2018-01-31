Зависимости для сборки:

- Mono
- DotNet v.2.0.2 и выше

Команды сборки

```bash
   mkdir projects
   cd projects
   git clone https://github.com/rus-bit/Gcode.git
   cd Gcode
   nuget restore misc/vs/Gcode.sln
   msbuild misc/vs/Gcode.sln
```