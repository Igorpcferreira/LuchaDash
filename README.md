# LuchaDash

Protótipo de jogo desenvolvido na **Unity 6**.

![Unity](https://img.shields.io/badge/Unity-000000?style=flat-square&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)

---

## Sobre

Projeto de jogo criado para explorar a engine Unity: montagem de cenas, scripting de comportamento em C# e captura de entrada do jogador através do **Input System** (o sistema de input moderno da Unity, baseado em *action maps* em vez de polling direto de teclas).

## Ambiente

- **Unity 6000.2.3f1** (Unity 6)
- Pacote **Input System** — configuração em `Assets/InputSystem_Actions.inputactions`

## Estrutura

```
Assets/
├── Scenes/                        # Cenas do jogo
├── Scripts/                       # Lógica em C#
├── Settings/                      # Configurações de render e projeto
└── InputSystem_Actions.inputactions
ProjectSettings/                   # Configurações da Unity
Packages/                          # Manifesto de dependências
```

## Como abrir

1. Instale a **Unity 6000.2.3f1** pelo Unity Hub (versões diferentes podem migrar assets automaticamente).
2. No Unity Hub, escolha **Add** e selecione a pasta raiz deste repositório.
3. Abra o projeto e carregue uma cena de `Assets/Scenes`.

> As pastas `Library/`, `Temp/`, `Obj/` e `Build/` não são versionadas — a Unity as regenera na primeira abertura, o que pode levar alguns minutos.

---

<sub>Desenvolvido por **Igor de Castro** · [igordecastro.com.br](https://www.igordecastro.com.br)</sub>
