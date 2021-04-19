Basic file input and output, with more customized support for JSON file reading and writing through Nlohmann's JSON library for game and engine data.

```c++

std::ifstream configFile(FileName);
nlohmann::json jsonReader;

configFile >> jsonReader;
configFile.close();

WindowName = Utility::MakeWStr(jsonReader["Config"]["GameName"].get<std::string>());
Width =jsonReader["Config"]["WindowWidth"].get<int>();
Height = jsonReader["Config"]["WindowHeight"].get<int>();
VSync = jsonReader["Config"]["VSync"].get<bool>();
UltraWide = jsonReader["Config"]["UltraWide"].get<bool>();

```

[Return](https://github.com/azgame/Odeum/wiki)