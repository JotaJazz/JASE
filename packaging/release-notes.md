# JASE 2.2.2

**Jimmy's All Seeing Eye** is a game server browser in the spirit of the classic All-Seeing Eye. It queries the master servers, lists servers with name, map, players and ping, and launches the game already connected with a double click.

## What's new in 2.2.2

- **Call of Duty: United Offensive from Steam joins servers.** Same as Call of Duty in 2.2.1: with the game folder in a Steam library, JASE asks Steam to start it (`steam.exe -applaunch 2640 +connect …`). Steam opens singleplayer (`CoDUOSP.exe`), so this needs [CoD 1.5x](https://github.com/JotaJazz/CoD-1.5x/releases) 2052 or later, which switches to `CoDUOMP.exe` with the same arguments.

## What's new in 2.2.1

- **Call of Duty from Steam joins servers.** Steam's `CoDMP.exe` closed with "Failed to find Steam." when JASE opened it. With the game folder in a Steam library, JASE now asks Steam to start it (`steam.exe -applaunch 2620 +connect …`). Steam always opens singleplayer from there, so this needs [CoD 1.5x](https://github.com/JotaJazz/CoD-1.5x/releases) 2049 or later, which switches to multiplayer with the same arguments; without it, Steam opens singleplayer.

## What's new in 2.2.0

**Server list**
- Two new columns, as in the old ASE: **Flux** (how much the ping varies, in ms) and **PL** (packet loss, in %). They come from the last 20 queries to each server in this session, so they sharpen with every refresh.

**Server card**
- *Players by hour* moves to its own block on the right of the card: rounded bars, the hours 0/6/12/18, the current hour highlighted and the peak hour on top.
- A new map block: on how many servers of the loaded list the map runs, how many play on it, its rank and the most played maps.

The table columns go back to their default widths once, because there are two more.

## Supported games

- Call of Duty 2
- Call of Duty
- Call of Duty: United Offensive
- Call of Duty 4: Modern Warfare
- Quake III Arena
- Return to Castle Wolfenstein
- Wolfenstein: Enemy Territory
- Star Wars Jedi Knight II: Jedi Outcast
- Star Wars Jedi Knight: Jedi Academy
- Soldier of Fortune II
- Urban Terror
- OpenArena
- Xonotic
- Warsow
- Warfork
- Tremulous
- Smokin' Guns
- Unreal Tournament
- Tactical Ops
- Medal of Honor: Allied Assault
- Medal of Honor: Spearhead
- Medal of Honor: Breakthrough
- Counter-Strike 1.6
- Left 4 Dead
- Left 4 Dead 2
- Counter-Strike: Source
- Team Fortress 2
- Half-Life Deathmatch
- Day of Defeat
- Team Fortress Classic
- Garry's Mod
- Battlefield 1942
- Quake II
- D-Day: Normandy
- Unreal Tournament 2004
- Zandronum (Doom)

## Steam games

The Steam-listed games (L4D, L4D2, CS: Source, TF2, HL DM, DoD, TFC, Garry's Mod) need a free Steam Web API key (https://steamcommunity.com/dev/apikey), pasted in *Tools → Settings → General*. It is stored in the Windows Credential Manager.

## Downloads

- **`JASE-2.2.2-setup.exe` — installer (recommended).** Adds a Start menu shortcut (desktop shortcut optional) and an uninstaller in *Settings → Apps*. It installs just for you without admin rights, or for all users if you choose. Installed over 2.2.1, 2.2.0, 2.1.0, 2.0.0 or 1.3.0, it replaces it in the same folder.
- **`JASE-2.2.2-win64.zip` — portable.** No install: unzip it anywhere and open `JASE.exe`.
- **`JASE-2.2.2-x86_64.AppImage` — Linux (experimental).** Make it executable (`chmod +x`) and run it. It browses servers, joins Steam games and opens the other games with Wine (configurable in *Settings → General*; experimental). Settings are stored in `~/.config/jimmys-ase`.

Either way, your settings are stored in `%APPDATA%\JimmysASE` (nothing is written next to the exe), and uninstalling keeps them.

Neither the installer nor the exe is code-signed, so Windows SmartScreen may warn you the first time. Click **More info → Run anyway**.

## Reporting problems

Please open an issue at https://github.com/JotaJazz/JASE/issues and include the game, what you did and what happened.

## Credits and licenses

- IP to Country Lite by DB-IP, CC BY 4.0.
- Flags: flag-icons by Panayiotis Lipiridis, MIT.
- Built with Iced and other open-source Rust libraries (listed in `THIRD-PARTY.txt`).
- JASE is MIT licensed. The full texts (including third-party notices in `THIRD-PARTY.txt`) are in the `licenses` folder (inside the zip, or in the install folder).

<!-- ES -->

# JASE 2.2.2

**Jimmy's All Seeing Eye** es un navegador de servidores de juego al estilo del clásico All-Seeing Eye. Consulta los servidores maestros, lista los servidores con nombre, mapa, jugadores y ping, y lanza el juego ya conectado con doble clic.

## Novedades de la 2.2.2

- **Call of Duty: United Offensive de Steam se une a los servidores.** Igual que Call of Duty en la 2.2.1: con la carpeta del juego en una biblioteca de Steam, JASE le pide a Steam que lo abra (`steam.exe -applaunch 2640 +connect …`). Steam abre el modo un jugador (`CoDUOSP.exe`), así que hace falta [CoD 1.5x](https://github.com/JotaJazz/CoD-1.5x/releases) 2052 o posterior, que pasa a `CoDUOMP.exe` con los mismos argumentos.

## Novedades de la 2.2.1

- **Call of Duty de Steam se une a los servidores.** El `CoDMP.exe` de Steam se cerraba con «Failed to find Steam.» al abrirlo JASE. Con la carpeta del juego en una biblioteca de Steam, JASE ahora le pide a Steam que lo abra (`steam.exe -applaunch 2620 +connect …`). Desde ahí Steam siempre abre el modo un jugador, así que hace falta [CoD 1.5x](https://github.com/JotaJazz/CoD-1.5x/releases) 2049 o posterior, que pasa al multijugador con los mismos argumentos; sin él, Steam abre el modo un jugador.

## Novedades de la 2.2.0

**Lista de servidores**
- Dos columnas nuevas, como en el viejo ASE: **Flux** (cuánto varía el ping, en ms) y **PL** (paquetes perdidos, en %). Salen de las últimas 20 consultas a cada servidor en la sesión, así que se afinan con cada refresco.

**Ficha del servidor**
- *Jugadores por hora* pasa a un bloque propio a la derecha de la ficha: barras redondeadas, las horas 0/6/12/18, la hora actual resaltada y la hora pico arriba.
- Un bloque nuevo del mapa: en cuántos servidores de la lista cargada está, cuántos juegan en él, su puesto y los mapas más jugados.

Las columnas de la tabla vuelven una vez a su ancho de fábrica, porque hay dos más.

## Juegos soportados

- Call of Duty 2
- Call of Duty
- Call of Duty: United Offensive
- Call of Duty 4: Modern Warfare
- Quake III Arena
- Return to Castle Wolfenstein
- Wolfenstein: Enemy Territory
- Star Wars Jedi Knight II: Jedi Outcast
- Star Wars Jedi Knight: Jedi Academy
- Soldier of Fortune II
- Urban Terror
- OpenArena
- Xonotic
- Warsow
- Warfork
- Tremulous
- Smokin' Guns
- Unreal Tournament
- Tactical Ops
- Medal of Honor: Allied Assault
- Medal of Honor: Spearhead
- Medal of Honor: Breakthrough
- Counter-Strike 1.6
- Left 4 Dead
- Left 4 Dead 2
- Counter-Strike: Source
- Team Fortress 2
- Half-Life Deathmatch
- Day of Defeat
- Team Fortress Classic
- Garry's Mod
- Battlefield 1942
- Quake II
- D-Day: Normandy
- Unreal Tournament 2004
- Zandronum (Doom)

## Juegos de Steam

Los juegos listados por Steam (L4D, L4D2, CS: Source, TF2, HL DM, DoD, TFC, Garry's Mod) necesitan una clave gratuita de la API web de Steam (https://steamcommunity.com/dev/apikey), que se pega en *Herramientas → Ajustes → General*. Se guarda en el Administrador de credenciales de Windows.

## Descargas

- **`JASE-2.2.2-setup.exe`: instalador (recomendado).** Crea un acceso directo en el menú Inicio (el del escritorio es opcional) y un desinstalador en *Configuración → Aplicaciones*. Se instala solo para ti sin permisos de administrador, o para todos los usuarios si lo eliges. Instalado sobre la 2.2.1, la 2.2.0, la 2.1.0, la 2.0.0 o la 1.3.0, la reemplaza en la misma carpeta.
- **`JASE-2.2.2-win64.zip`: portátil.** Sin instalación: descomprímelo donde quieras y abre `JASE.exe`.
- **`JASE-2.2.2-x86_64.AppImage`: Linux (experimental).** Hazlo ejecutable (`chmod +x`) y ábrelo. Sirve para buscar servidores, unirse a juegos de Steam y abrir los demás juegos con Wine (configurable en *Ajustes → General*; experimental). La configuración se guarda en `~/.config/jimmys-ase`.

En ambos casos la configuración se guarda en `%APPDATA%\JimmysASE` (no se escribe nada junto al exe) y desinstalar no la borra.

Ni el instalador ni el exe están firmados, así que Windows SmartScreen puede mostrar un aviso la primera vez. Pulsa **Más información → Ejecutar de todas formas**.

## Cómo reportar problemas

Abre un issue en https://github.com/JotaJazz/JASE/issues e indica el juego, qué hiciste y qué pasó.

## Créditos y licencias

- IP to Country Lite de DB-IP, CC BY 4.0.
- Banderas: flag-icons de Panayiotis Lipiridis, MIT.
- Hecho con Iced y otras bibliotecas libres de Rust (listadas en `THIRD-PARTY.txt`).
- JASE es MIT. Los textos completos (con los avisos de terceros en `THIRD-PARTY.txt`) están en la carpeta `licenses` (dentro del zip o en la carpeta de instalación).
