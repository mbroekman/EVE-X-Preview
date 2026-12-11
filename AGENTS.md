# EVE-X-Preview - AI Agent Guidelines

Dit project maakt integraal onderdeel uit van de Workbench 001 workspace en erft alle bindende richtlijnen van het centrale hoofd-instructiedocument:
👉 **[Centrale AGENTS.md](file:///g:/My%20Drive/Workbench%20001/AGENTS.md)**

Lees tevens altijd eerst [.agent/memory.md](file:///g:/My%20Drive/Workbench%20001/.agent/memory.md) vóór analyse of modificatie (Regel 1 van AGENTS.md).

---

## 1. Project Context & Backlog Directory

- **Project:** `EVE-X-Preview` (Windows AutoHotkey v2.0 desktop tool voor EVE Online client thumbnails & hotkey window switching)
- **Repository:** `https://github.com/mbroekman/EVE-X-Preview`
- **Backlog Map:** `plugins/EVE-X-Preview/backlog/`
- **Directory Context (CRITICAL):** Alle `backlog` CLI commando's en MCP interacties **MOETEN** worden uitgevoerd met de werkmap ingesteld op `plugins/EVE-X-Preview` (bijv. `cd "plugins/EVE-X-Preview"`), zodat taken correct in de backlog van `EVE-X-Preview` worden geplaatst en beheerd.

---

## 2. Stack & Domeinregels (`EVE-X-Preview`)

- **Taal & Runtime:** AutoHotkey v2.0 (`#Requires AutoHotkey v2.0`). Entry point is `Main.ahk`, kernklassen staan in `src/` (`Main_Class.ahk`, `ThumbWindow.ahk`, `Settings_Gui.ahk`, `TrayMenu.ahk`, `Propertys.ahk`) en hulplibraries in `Lib/` (`DefaultJSON.ahk`, `json.ahk`, `LiveThumb.ahk`).
- **Compiler Directives:** `Ahk2Exe` directives en versienummering staan bovenin `Main.ahk` (`;@Ahk2Exe-Let U_version = ...`).
- **EVE Online EULA / ToS Strikte Naleving:**
  - `EVE-X-Preview` toont uitsluitend DWM live thumbnails en wisselt het actieve voorgrondvenster via klik of hotkey.
  - Voeg **nooit** input broadcasting, gesimuleerde toetsenbord-/muisinput naar EVE-clients, gedeeltelijke client-crops of geheugen-/clientmanipulatie toe.
- **Lokale Configuratie:** `EVE-X-Preview.json` wordt tijdens runtime lokaal aangemaakt voor gebruikersprofielen en hoort niet in versiebeheer (zie `Lib/DefaultJSON.ahk` voor standaardwaarden).

---

## 3. Bindende Centrale Regels (Inherited from Master AGENTS.md)

Alle relevante standaarden uit de centrale [AGENTS.md](file:///g:/My%20Drive/Workbench%20001/AGENTS.md) zijn hier onverkort van toepassing:

- **Taakbeheer via Backlog.md (Engels):** Eerst taak registreren en op `In Progress` zetten in `backlog-md` vóór het schrijven of wijzigen van code. Alle backlog-taken moeten in het Engels worden opgesteld.
- **Releasebeleid:** Verhoog nooit autonoom versienummers en maak geen tags of GitHub releases aan zonder expliciete opdracht van de gebruiker.
- **Pre-Commit & Memory:** Werk documentatie (`README.MD` / `CHANGELOG.md` indien aanwezig) bij vóór taakafronding, synchroniseer `.agent/memory.md` bij besluiten/afronding en draai `scripts/workspace-sync.ps1` vanuit de workspace root.
