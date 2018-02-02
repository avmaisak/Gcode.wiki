Зависимости для сборки:

- Mono (для выполнения тестов)
- DotNet v.2.0.2 и выше
- Git

Команды сборки

```bash

#prepare
mkdir projects
cd projects
git clone https://github.com/rus-bit/Gcode.git
cd Gcode

#for build libs only
dotnet build misc/vs/Gcode.sln

#for build TestSuite (after libs has been built)
nuget restore misc/vs/GcodeTest.sln
msbuild misc/vs/GcodeTest.sln
```