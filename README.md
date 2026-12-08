# Hard Edge Co-op (2 players) — v0.9.23 BETA

> **Download:** see [Releases](../../releases). The game is **not** included: you need your own *Hard Edge* (Europe) disc image.
>
> **Note:** this repository contains the finished mod only (Windows build). Its source code was lost and is not available.


**English** · [Español](#español)

---

## ENGLISH

### What is this?
A two-player co-op mod for the PC recompilation of *Hard Edge* (PlayStation, Europe, SLES-01539). Each player runs the game on their own PC and both games stay in sync over the network: one player is the **Host** (plays Alex), the other is the **Client** (plays Michelle, and later Rachel or Burns). You play the whole story together, in the same rooms or split up when the story splits the team.

This is a **beta**. Most of the game has been tested, but not everything (see Known issues). Please report problems with your logs (see Troubleshooting).

### Features

- Shared story progress: doors, keys, switches, power, puzzles and unlocked characters reach both games.
- Shared enemies and bosses: same positions, health and deaths in both games. Bosses attack whichever player is closest.
- Your partner is drawn by the game's own engine, so they look right from any camera angle, including their attack effects (muzzle flashes, knife trails) and shadow.
- You hear your partner's voice, shots and blows when you are in the same room.
- Story questions are answered by the host only. The emergency stairs split is automatic (Michelle takes the stairs, Alex the lift); whoever is not in the scene is moved to the right place.
- Ballroom fight after the Professor scene: the host fights as Alex and the client joins the same fight as Burns.
- Final bomb scene: the host handles the bomb and the client sees exactly what the host does.
- When one player saves, the save is copied to the other player's memory card.
- Automatic reconnection if one game is restarted.
- Safety checks: both PCs must use the same mod version and the same disc image, or nothing is shared and a warning is shown.
- Only important on-screen notices (connection, partner badly hurt or down, saves, unlocked characters...).

### Requirements

- Two Windows PCs (or one PC to try it, see below).
- Your own copy of *Hard Edge* (Europe) (En,Fr,De), as a .cue/.bin disc image. **The game is NOT included.** Both players must use the same image (the launcher shows "Disc verified" when it is the right one).
- Both PCs on the same network (LAN), or connected over the internet (see "Playing over the internet").

### Installation

1. Extract the archive into a folder of your choice (for example *C:\Games\HardEdgeCoop*). Do it on both PCs.
2. Run **HardEdge_Coop.exe**. In the launcher, click **Browse For Disc** and select your Hard Edge .cue file. You should see **Disc verified**.

### Setting up co-op
Use the included .bat files (they write the co-op settings for you).

#### On the host PC (Alex)

1. Double-click **Play as Host (Alex).bat**. A black window shows your IP address(es) (for example 192.168.1.20). Tell it to your partner. The game launcher opens too.
2. In the launcher press **PLAY**.
3. The first time, Windows Firewall may ask for permission: click **Allow** (private networks).

#### On the client PC (Michelle)

1. Double-click **Join the Host (Michelle).bat**. Type the host's IP address in the black window and press Enter. The game launcher opens.
2. In the launcher press **PLAY**.

#### Important

- In the launcher, **Mods > Co-op LAN** must be ticked and **This PC is** must stay on *Use coop.ini* (the default). The other settings on that page are not used.
- To play alone, use **Play Solo.bat**.

When the games connect you will see "Co-op: partner connected" (host) / "Co-op: connected to the host" (client), and the client's game shows **MICHELLE** in the top left corner.

### Starting a game

- **New game:** both players start a new game. The mod switches each player to the right character by itself.
- **Continue:** both players load the **same save slot** (same Data number). If the saves are different, the mod warns you: "your save and your partner's are different".

### Characters

- The host never plays Michelle and the client never plays Alex.
- Rachel and Burns can be used by either player once the story unlocks them (Select menu). When one player unlocks a character, it is unlocked for the other one too.

### Playing over the internet
The mod connects directly between the two PCs (UDP, port 7790). Over the internet you can either:

- Use a virtual LAN program on both PCs (ZeroTier, Tailscale, Radmin VPN...) and the client types the host's address from that program in Join the Host (Michelle).bat, or
- Forward UDP port 7790 on the host's router to the host PC, and the client types the host's public IP in Join the Host (Michelle).bat.

Note: the mod has mainly been tested on a local network.

### Trying it on one PC
Run **Test on this PC (2 windows).bat** . It opens two game windows (host and client) that connect to each other, using their own copies of the memory cards, so your real saves are not touched.

### Known issues (beta)

- Not fully tested yet: the end of the ballroom fight (after the Professor scene), the final bomb scene, the second half of the story and the endings, and what happens when one player gets a Game Over.
- Rachel and Burns cannot enter room 97 (the game would crash); the mod keeps them out and shows a notice. Use Michelle there.
- When you enter a room your partner already cleared, you may briefly see the enemies' death animation.
- While one player watches a boss introduction, the boss may stand still on that player's screen for a moment; it syncs again when the introduction ends.
- Your partner's first attack sound can be missed the very first time (the sound has to arrive over the network first).

### Troubleshooting

- **They don't connect:** make sure both of you started the game with the .bat files, that the client typed the right host IP, that "This PC is" is on "Use coop.ini", that the firewall allows the game, and that both PCs are on the same network.
- **The client plays Alex:** the co-op did not start on that PC. Close it and start again with Join the Host (Michelle).bat.
- **"DIFFERENT mod version":** both PCs must use the same HardEdge_Coop.exe and the same mods folder.
- **"DIFFERENT disc image":** both players must use the same Hard Edge (Europe) image.
- **Reporting a bug:** after playing, send the file **coop_log.txt** from the game folder of **both** PCs, plus a short description of what happened and where (room, character).

### Advanced: coop.ini
The .bat files write *coop.ini* next to the exe. You can also edit it by hand:
```
role=host            (or role=client)
peer=192.168.1.20    (client only: the host's IP)
port=7790
enemigos=1           (shared enemies, 1 = on)
voces_otra_sala=0    (hear the partner from other rooms, 1 = on)
```

### Credits and license

- Built on the psxrecomp runtime (PolyForm Noncommercial License 1.0.0). Free to share; it may not be sold or used commercially.
- Uses OpenBIOS (its license is included in the bios folder). No Sony BIOS is included.
- Hard Edge is the property of its respective owners. This mod is a fan project, not affiliated with them. You need your own copy of the game.

---

## ESPAÑOL

### ¿Qué es?
Un mod cooperativo para dos jugadores de la versión recompilada para PC de *Hard Edge* (PlayStation, Europa, SLES-01539). Cada jugador ejecuta el juego en su propio PC y los dos juegos se mantienen sincronizados por red: uno es el **Host** (juega con Alex) y el otro el **Cliente** (juega con Michelle y, más adelante, con Rachel o Burns). Jugáis toda la historia juntos, en las mismas salas o separados cuando la historia separa al equipo.

Es una versión **beta**. Casi todo el juego está probado, pero no todo (ver Problemas conocidos). Si encontráis fallos, mandad los registros (ver Solución de problemas).

### Características

- Progreso de la historia compartido: puertas, llaves, interruptores, energía, puzles y personajes desbloqueados llegan a los dos juegos.
- Enemigos y jefes compartidos: misma posición, vida y muertes en los dos juegos. Los jefes atacan al jugador que tienen más cerca.
- A tu compañero lo dibuja el propio motor del juego, así que se ve bien desde cualquier cámara, con sus efectos de ataque (destellos del arma, estela del cuchillo) y su sombra.
- Oyes la voz, los disparos y los golpes de tu compañero cuando estáis en la misma sala.
- Las preguntas de las escenas las responde solo el host. La separación de la escalera de emergencia es automática (Michelle por la escalera, Alex por el ascensor); quien no está en la escena aparece en su sitio.
- Pelea en el salón de baile tras la escena del Profesor: el host pelea con Alex y el cliente entra en la misma pelea con Burns.
- Escena final de la bomba: la maneja el host y el cliente ve exactamente lo que hace.
- Cuando un jugador guarda, la partida se copia también en la tarjeta de memoria del otro.
- Reconexión automática si uno de los dos reinicia el juego.
- Comprobaciones de seguridad: los dos PCs deben usar la misma versión del mod y la misma imagen del disco; si no, no se comparte nada y sale un aviso.
- Solo avisos importantes en pantalla (conexión, compañero muy herido o caído, partidas guardadas, personajes desbloqueados...).

### Requisitos

- Dos PCs con Windows (o uno solo para probarlo, ver más abajo).
- Tu propia copia de *Hard Edge* (Europe) (En,Fr,De) como imagen .cue/.bin. **El juego NO está incluido.** Los dos jugadores deben usar la misma imagen (el lanzador muestra "Disc verified" cuando es la correcta).
- Los dos PCs en la misma red (LAN), o conectados por internet (ver "Jugar por internet").

### Instalación

1. Extrae el archivo en una carpeta (por ejemplo *C:\Juegos\HardEdgeCoop*). Hazlo en los dos PCs.
2. Abre **HardEdge_Coop.exe**. En el lanzador, pulsa **Browse For Disc** y elige el archivo .cue de Hard Edge. Debe aparecer **Disc verified**.

### Configurar el co-op
Usa los archivos .bat incluidos (escriben la configuración del co-op por ti).

#### En el PC del host (Alex)

1. Abre **Play as Host (Alex).bat**. Una ventana negra muestra tu IP (por ejemplo 192.168.1.20). Pásasela a tu compañero. También se abre el lanzador del juego.
2. En el lanzador pulsa **PLAY**.
3. La primera vez, el Firewall de Windows puede pedir permiso: pulsa **Permitir** (redes privadas).

#### En el PC del cliente (Michelle)

1. Abre **Join the Host (Michelle).bat**. Escribe la IP del host en la ventana negra y pulsa Enter. Se abre el lanzador del juego.
2. En el lanzador pulsa **PLAY**.

#### Importante

- En el lanzador, **Mods > Co-op LAN** debe estar marcado y **This PC is** debe quedar en *Use coop.ini* (lo que trae por defecto). El resto de ajustes de esa página no se usan.
- Para jugar solo, usa **Play Solo.bat**.

Cuando se conecten verás "Co-op: partner connected" (host) / "Co-op: connected to the host" (cliente), y en el juego del cliente pondrá **MICHELLE** arriba a la izquierda.

### Empezar a jugar

- **Partida nueva:** los dos empiezan partida nueva. El mod pone a cada jugador su personaje solo.
- **Continuar:** los dos cargan la **misma partida** (el mismo número de Data). Si las partidas son distintas, el mod avisa: "your save and your partner's are different".

### Personajes

- El host nunca juega con Michelle y el cliente nunca juega con Alex.
- Rachel y Burns los puede usar cualquiera de los dos cuando la historia los desbloquea (menú Select). Si uno desbloquea un personaje, se desbloquea también para el otro.

### Jugar por internet
El mod conecta directamente los dos PCs (UDP, puerto 7790). Por internet podéis:

- Usar un programa de red virtual en los dos PCs (ZeroTier, Tailscale, Radmin VPN...) y que el cliente escriba en Join the Host (Michelle).bat la IP del host que da ese programa, o
- Abrir el puerto UDP 7790 en el router del host hacia su PC, y que el cliente escriba en Join the Host (Michelle).bat la IP pública del host.

Nota: el mod se ha probado sobre todo en red local.

### Probarlo en un solo PC
Abre **Test on this PC (2 windows).bat**. Se abren dos ventanas del juego (host y cliente) que se conectan entre sí, cada una con su propia copia de las tarjetas de memoria, así que tus partidas no se tocan.

### Problemas conocidos (beta)

- Aún sin probar del todo: el final de la pelea del salón de baile (tras la escena del Profesor), la escena final de la bomba, la segunda mitad de la historia y los finales, y qué pasa cuando un jugador llega a Game Over.
- Rachel y Burns no pueden entrar en la sala 97 (el juego se cerraría); el mod no les deja y muestra un aviso. Usad a Michelle allí.
- Al entrar en una sala que tu compañero ya limpió, puede verse un momento la animación de muerte de los enemigos.
- Mientras un jugador ve la presentación de un jefe, el jefe puede quedarse quieto un momento en su pantalla; se sincroniza al terminar la presentación.
- El primer sonido de ataque de tu compañero puede no oírse la primera vez (el sonido tiene que llegar antes por la red).

### Solución de problemas

- **No se conectan:** comprobad que los dos abristeis el juego con los .bat, que el cliente escribió bien la IP del host, que "This PC is" está en "Use coop.ini", que el firewall permite el juego y que los dos PCs están en la misma red.
- **El cliente juega con Alex:** el co-op no arrancó en ese PC. Ciérralo y vuelve a abrirlo con Join the Host (Michelle).bat.
- **"DIFFERENT mod version":** los dos PCs deben usar el mismo HardEdge_Coop.exe y la misma carpeta mods.
- **"DIFFERENT disc image":** los dos deben usar la misma imagen de Hard Edge (Europe).
- **Avisar de un fallo:** después de jugar, manda el archivo **coop_log.txt** de la carpeta del juego de **los dos** PCs, con una descripción breve de qué pasó y dónde (sala, personaje).

### Avanzado: coop.ini
Los .bat escriben *coop.ini* junto al exe. También puedes editarlo a mano:
```
role=host            (o role=client)
peer=192.168.1.20    (solo el cliente: la IP del host)
port=7790
enemigos=1           (enemigos compartidos, 1 = activado)
voces_otra_sala=0    (oír al compañero desde otras salas, 1 = activado)
```

### Créditos y licencia

- Hecho sobre el motor psxrecomp (PolyForm Noncommercial License 1.0.0). Se puede compartir gratis; no se puede vender ni usar con fines comerciales.
- Usa OpenBIOS (su licencia está en la carpeta bios). No incluye ninguna BIOS de Sony.
- Hard Edge pertenece a sus respectivos dueños. Este mod es un proyecto de fans, sin relación con ellos. Necesitas tu propia copia del juego.

