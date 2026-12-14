# Schnusky Posh Themes

**SchnuskySoft — Independent Software Lab**

[Español](#español) · [English](#english)

---

## Español

Temas propios para [Oh My Posh](https://ohmyposh.dev): cuatro para la terminal y dos para la barra de estado (*statusline*) de Claude Code. Probados con Oh My Posh 33.4.2 en PowerShell 7.

### Temas de terminal

Los cuatro muestran shell, usuario, carpeta, rama de git y tiempo del último comando a la izquierda; a la derecha, Node, Python o AWS cuando aplican, el sistema, la batería y la hora. Abajo, la línea donde escribes.

**friday-2.0**: fondo oscuro con acentos naranja, ámbar y cian.

![Tema friday-2.0: prompt oscuro con acentos naranja y cian, indicadores Claude y Antigravity, versión de Node, batería y hora](images/friday-2.0.png)

**friday**: la versión anterior de friday.

![Tema friday](images/friday.png)

**atomic-enhanced**: basado en *atomic* de Oh My Posh, con colores sólidos y orillas redondeadas.

![Tema atomic-enhanced: segmentos azul, naranja, amarillo y morado con indicadores de agentes a la derecha](images/atomic-enhanced.png)

**starwars**: paleta oscura, con más lenguajes a la derecha (Java, .NET, Go, Rust, Dart, Ruby, Julia, Angular, Nx, Azure Functions, Kubernetes…).

![Tema starwars](images/starwars.png)

**Indicadores de agentes** (friday-2.0, friday y atomic-enhanced): aparecen cuando la carpeta tiene la configuración de un agente.

| Indicador | Se muestra si existe |
|---|---|
| Claude | `.claude` |
| Kiro | `.kiro` |
| Antigravity | `.agent` o `.agents` |
| Grok | `.grok` |
| Copilot | `.copilot` o `.github/copilot-instructions.md` |
| Codex | `.codex` |

### Barra de estado de Claude Code

**claude**: carpeta y git a la izquierda; a la derecha, modelo, nivel de esfuerzo, uso del contexto (se pone amarillo al 70 % y rojo al 85 %) y batería.

![Statusline claude: carpeta y rama a la izquierda; modelo Opus 5.5, esfuerzo high, contexto al 46 % y batería a la derecha](images/claude.png)

**claude2**: una sola línea mínima con modelo, contexto y carpeta.

![Statusline claude2: modelo, barra de contexto y carpeta](images/claude2.png)

### Instalación

Necesitas una **Nerd Font** en tu terminal. Los íconos de Claude, Antigravity y los demás agentes vienen en [IAPatchedNerdFonts](https://github.com/hjmeneses/IAPatchedNerdFonts); con otra Nerd Font esos íconos salen vacíos.

**PowerShell** (en tu `$PROFILE`):

```powershell
oh-my-posh init pwsh --config https://raw.githubusercontent.com/hjmeneses/schnusky-posh-themes/master/friday-2.0.omp.json | Invoke-Expression
```

Cambia `friday-2.0` por el tema que quieras. También puedes bajar el `.omp.json` y pasar su ruta local en `--config`. Para bash, zsh o fish, cambia `pwsh` por tu shell, como en la [documentación de Oh My Posh](https://ohmyposh.dev/docs/installation/prompt).

**Claude Code**: baja `claude.omp.json` (o `claude2.omp.json`) y agrega en `~/.claude/settings.json`:

```json
"statusLine": {
  "type": "command",
  "command": "oh-my-posh claude --config ~/.config/ohmyposh/claude.omp.json"
}
```

**Para probar un tema** desde una terminal que ya usa Oh My Posh, abre una terminal nueva: la sesión activa guarda su configuración (`POSH_SESSION_ID`, `POSH_CONFIG`) y `oh-my-posh print --config` sigue mostrando el tema en uso.

### Licencia

MIT, igual que los temas de Oh My Posh en los que se basan; ver [LICENSE](LICENSE).

### Uso de IA

El README y las capturas se hicieron con ayuda de Claude (Anthropic). Las capturas son la salida real de Oh My Posh dibujada con CaskaydiaCove Nerd Font AI.

---

## English

My own [Oh My Posh](https://ohmyposh.dev) themes: four for the terminal and two for the Claude Code status line. Tested with Oh My Posh 33.4.2 on PowerShell 7.

### Terminal themes

All four show the shell, user, folder, git branch and last command's run time on the left; on the right, Node, Python or AWS when they apply, the OS, battery and time. Below, the line you type on.

- **friday-2.0**: dark background with orange, amber and cyan accents.
- **friday**: the previous version of friday.
- **atomic-enhanced**: based on Oh My Posh's *atomic*, with solid colors and rounded ends.
- **starwars**: dark palette, with more languages on the right (Java, .NET, Go, Rust, Dart, Ruby, Julia, Angular, Nx, Azure Functions, Kubernetes…).

See the screenshots in the Spanish section above.

**Agent badges** (friday-2.0, friday and atomic-enhanced) show up when the folder has an agent's configuration: Claude (`.claude`), Kiro (`.kiro`), Antigravity (`.agent` or `.agents`), Grok (`.grok`), Copilot (`.copilot` or `.github/copilot-instructions.md`) and Codex (`.codex`).

### Claude Code status line

- **claude**: folder and git on the left; on the right, model, effort level, context usage (turns yellow at 70 % and red at 85 %) and battery.
- **claude2**: one minimal line with model, context and folder.

### Installation

Your terminal needs a **Nerd Font**. The Claude, Antigravity and other agent icons come from [IAPatchedNerdFonts](https://github.com/hjmeneses/IAPatchedNerdFonts); with another Nerd Font those icons are blank.

**PowerShell** (in your `$PROFILE`):

```powershell
oh-my-posh init pwsh --config https://raw.githubusercontent.com/hjmeneses/schnusky-posh-themes/master/friday-2.0.omp.json | Invoke-Expression
```

Replace `friday-2.0` with the theme you want, or download the `.omp.json` and pass its local path to `--config`. For bash, zsh or fish, replace `pwsh` with your shell, as in the [Oh My Posh docs](https://ohmyposh.dev/docs/installation/prompt).

**Claude Code**: download `claude.omp.json` (or `claude2.omp.json`) and add to `~/.claude/settings.json`:

```json
"statusLine": {
  "type": "command",
  "command": "oh-my-posh claude --config ~/.config/ohmyposh/claude.omp.json"
}
```

**To try a theme** from a terminal already running Oh My Posh, open a new terminal: the active session keeps its configuration (`POSH_SESSION_ID`, `POSH_CONFIG`), so `oh-my-posh print --config` keeps showing the theme in use.

### License

MIT, like the Oh My Posh themes they are based on; see [LICENSE](LICENSE).

### AI use

The README and screenshots were made with help from Claude (Anthropic). The screenshots are Oh My Posh's real output drawn with CaskaydiaCove Nerd Font AI.
