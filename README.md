# 🔴 CRIMSON PROJECT HUB

Ecossistema de aplicações web leves, responsivas e *mobile-first* desenvolvidas em HTML, CSS e JavaScript puro, otimizadas para rodar 100% localmente no navegador sem precisar instalar nada.

## 🌐 Acesse os Módulos Online

- 🕹️ **[CRIMSON EMU — Emulador Web Multi-Consoles](./index.html)**
- 
- 🎧 **[CRIMSON SOUND — Player & Sintetizador Web Audio](./sounds/)** : https://DEATHMALTIGI.github.io/Crimson-Project-Hub-/sounds/
- 
- 🧱 **[CRIMSON ENGINE 2.5D — Criador de Jogos](./engine/)** : https://DEATHMALTIGI.github.io/Crimson-Project-Hub-/engine/
- 

- 🎥 **[CRIMSON THEATRE - Midia player de videos](./theatre/)** : https://DEATHMALTIGI.github.io/Crimson-Project-Hub-/theatre/

 🎹 **[CRIMSON BEATMAKER - Criador procedural de músicas sem IA](./Beatmaker/)** : https://DEATHMALTIGI.github.io/Crimson-Project-Hub-/Beatmaker/
---

## 📂 Estrutura do Repositório

- `index.html` — Emulador web multi-consoles conectado à CDN do EmulatorJS com núcleos leves para dispositivos móveis.
- `sounds/` — Player de áudio offline com armazenamento via `IndexedDB`, visualizador de espectro em `<canvas>` e sintetizador via `Web Audio API`.
- `engine/` — Game engine Top-Down 2.5D com editor de mapas em grid `12x12`, terminal JS ao vivo e exportação de jogos independentes em `.html`.

---

## 🧩 Formato `.crimson` & Criação de Fases

A **CRIMSON ENGINE 2.5D** utiliza cartuchos próprios com extensão **`.crimson`** e também suporta a importação de mapas numéricos externos (**`.txt`** e **`.csv`**).

Qualquer pessoa pode criar uma fase editando uma grade `12x12` com os IDs oficiais abaixo:

| ID | Objeto | Função no Jogo |
| :---: | :--- | :--- |
| `0` | Chão / Vazio | Caminho livre para movimentação |
| `1` | Bloco | Parede sólida (com extrusão 2.5D) |
| `2` | Pilar | Obstáculo sólido alto |
| `3` | Lava | Armadilha que tira 1 vida ao pisar |
| `4` | Gema | Item coletável para vencer a fase |
| `5` | Inimigo | Tira 1 vida ao encostar |
| `6` | NPC | Exibe caixa de diálogo ao interagir |
| `7` | Início | Ponto de spawn do jogador |

---

## ⚙️ Como Funciona

- **Execução 100% Local:** Todos os arquivos, ROMs, músicas ou projetos carregados são processados diretamente na memória do navegador do usuário e nunca são enviados para nenhum servidor.
- **Foco Mobile-First:** Interface adaptada para telas touch no Android, com altura dinâmica (`100dvh`), bloqueio de gestos acidentais e controles virtuais táteis.

---

## ⚖️ Aviso Legal & Licença

Este repositório contém apenas o código-fonte das interfaces web e utiliza motores de código aberto (como o **EmulatorJS**). **Nenhuma ROM, BIOS, arquivo de áudio ou mídia protegida por direitos autorais está hospedada neste repositório.** Utilize apenas backups legais dos seus próprios arquivos ou títulos *homebrew* gratuitos.

*Source-Available — Todos os direitos reservados (`DEATHMALTIGI`).*
