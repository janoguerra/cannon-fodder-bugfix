================================================================================
  CANNON FODDER (ATARI JAGUAR) — BUGFIX PATCH v1.0  [BPS1 PATCH RELEASE]
  Release Date : 2026-12-06
  Target System: Atari Jaguar (1993 Stock Hardware / MiSTer FPGA / Emulators)
================================================================================

  [ENGLISH]  (Version en Espanol mas abajo / Spanish section below)

--------------------------------------------------------------------------------
1. OVERVIEW
--------------------------------------------------------------------------------
Cannon Fodder (Atari Jaguar) — Bugfix Patch v1.0 fixes five long-standing
bugs in The Dome Software Developments / Sensible Software / Virgin Interactive's
1995 Atari Jaguar release while keeping 100% original gameplay, graphics, audio,
cartridge size (2 MiB), and Stock 1993 Jaguar hardware compatibility:

  - Fixes the infamous Promotion ("HEROES IN VICTORY") and Memorial
    ("LOST IN SERVICE") crash & graphic corruption for soldiers of Rank 9-15.
  - Eliminates unconditional full-chip 93C46 EEPROM rewrites on Boot Hill.
  - Makes 93C46 EEPROM writes atomic (interrupt-masked) and diff-only,
    protecting the untouched save slot on power loss and reducing wear >90%.
  - Saves and restores mRecruit_NextID so loading a campaign no longer clones
    JOOLS, JOPS, STOO, etc. (100% compatible with existing 1995 retail saves).
  - Fixes ghost empty squad slots (sprite = 0 instead of -1) after Load.
  - Re-signed with Atari SDK jagcrypt -u (Universal Header, 2 MiB flat ROM).

No copyrighted game ROM is included in this package. You must supply your own
legal dump of the original 1995 retail cartridge (Cannon Fodder (World).j64).

--------------------------------------------------------------------------------
2. HOW TO APPLY THE PATCH
--------------------------------------------------------------------------------
Option A — 1-Click Offline Browser Patcher (Easiest, no software to install):
  1. Open "index.html" in any modern browser (or use the GitHub Pages patcher).
     Everything runs 100% locally and offline; your ROM never leaves your PC.
  2. Click or drag your original 2 MB "Cannon Fodder (World).j64" ROM onto
     the drop zone. Byte-swapped (.jag) and headered dumps (64/128/512/8192 B)
     are detected and normalized automatically.
  3. Click "Patch & Download" to generate and cryptographically verify
     "Cannon Fodder (Bugfix v1.0).j64" (2 MB).

Option B — Standalone BPS Patcher (Flips / RomPatcher.js / Soft-Patching):
  1. Apply "cannon_fodder_bugfix.bps" (923 bytes / 0.90 KiB) with:
     - Floating IPS (Flips) on Windows / macOS / Linux
     - RomPatcher.js (online or offline)
     - MiSTer / emulator BPS soft-patching (if supported)
  2. Input ROM : Cannon Fodder (World).j64 (2,097,152 B, CRC32 BDA405C6)
  3. Output ROM: Cannon Fodder (Bugfix v1.0).j64 (2,097,152 B, CRC32 17711074)

--------------------------------------------------------------------------------
3. TECHNICAL DETAILS OF THE 5 FIXES
--------------------------------------------------------------------------------
1) Promotion & Memorial Screen Crash (Service_Show, Ranks 9-15):
   - Root cause: Service_Show (DRAM 0x05F168) RNC1-unpacks the 30,248-byte
     rank-badge sprite bank to DRAM 0x0E51B0..0x0EC7D8 (Ranks 9-15 occupy
     0x0EC1A0..0x0EC7D8) and then unpacks the 64,048-byte background to
     DRAM 0x0EC1B0..0x0FBBE0, overwriting the last 1,576 bytes of the badges.
     Rank 9 draws corrupt vertical lines (1x319); Ranks 10-15 trigger 68000
     Address Error (Vector 3) in SpriteDraw (0x057B2C) or corrupt Blitter
     transfers that permanently freeze the game (first reachable at Mission 5).
   - Fix: Relocates all 4 background-buffer pointers (0x000EC1B0 at DRAM
     0x040210, 0x05F39C, 0x05F426, 0x05F79C) to 0x000EC800 (0x0EC800..0x0FC230),
     leaving 40 B headroom after the rank bank and 8,064 B before 0x0FE1B0.

2) Unconditional Boot Hill EEPROM Rewrite (DRAM 0x02257A):
   - Root cause: Boot Hill save-check routine (0x02253C) unconditionally called
     EEPROM write-all (0x0224EA) even when both save slots passed checksum
     (256 word writes on blank EEPROM, 64 word writes on every Boot Hill visit).
   - Fix: Replaces jsr %pc@(0x0224EA) at DRAM 0x02257A with nop; nop. Valid
     Boot Hill revisits perform 0 EEPROM writes.

3) Atomic, Interrupt-Masked, Diff-Only EEPROM Writer (patch_eeprom_write_all):
   - Root cause: Unlike Read (0x022514, SR=$2700), Write (0x0224EA) ran with
     interrupts enabled (IPL=1), never cleared stale error flag 0x0E4AF2, and
     blindly rewrote all 64 words (both slots) whenever saving 1 slot.
   - Fix: Hooks DRAM 0x0224EA to clear 0x0E4AF2, mask SR=$2700 per word, read
     the existing EEPROM word first (0x021FFE), and skip writing unchanged words.
     Single-slot saves drop from 64 writes to ~13 (0 on duplicate saves) and
     never disturb the other save slot.

4) Recruit Roster Persistence — "Jools Clone" Bug (patch_save_hook / load_hook):
   - Root cause: Save (0x0220AA) never saved mRecruit_NextID (0x1905C6), and
     Load (0x02223E) zeroed RAM, resetting it to 0 so dead/active veterans
     (JOOLS, JOPS, STOO...) were recruited again as clones.
   - Fix: Saves magic "CF" (0x4346) in unused slot word 0x0E5000 and
     mRecruit_NextID in unused word 0x0E5004, zeroes unused padding
     0x0E502C..0x0E503B, and uses the original retail checksum (0x022580).
     Existing 1995 retail saves load cleanly: without magic "CF", load_hook
     reconstructs min(360, max(Home_dead + alive, max_active_id + 1)).

5) Ghost Empty Squad Slots on Load (patch_load_hook):
   - Root cause: Retail Load left empty squad entries (recruitID < 0) with
     sprite = 0 instead of -1.
   - Fix: Sets sprite (%a0@(4)) = -1 for every empty squad slot after Load.

Payload placement: 224 bytes at DRAM 0x061176 (ROM 0x1F1176..0x1F1255),
replacing unused Amiga floppy-format joke strings.

--------------------------------------------------------------------------------
4. VERIFICATION & COMPATIBILITY STATUS
--------------------------------------------------------------------------------
- Verified in JagLab (--stock --strict --bios boot.rom):
    * 5/5 terrains (Jungle, Desert, Ice, Moor, Interior) pass both LOST IN
      SERVICE (KIA Ranks 10 & 15) and HEROES IN VICTORY (Ranks 9, 10, 12,
      14 -> 15) with 0 68000 exceptions, 0 strict HWBugs.pdf errata hits, and
      0 audio underruns (retail hits Vector 3 Address Error at 0x057B2C and
      freezes on MISSION 10).
    * 7/7 automated EEPROM & save/load checks pass: blank Boot Hill init
      (256 -> 26 writes), valid revisit (64 -> 0 writes), single-slot save
      (64 -> 13 writes, slot 1 untouched, IPL=7), duplicate save (0 writes),
      mRecruit_NextID preserved (next recruit ID 15 instead of cloning JOOLS),
      legacy 1995 retail save load, and post-load Desert Service_Show.
- Pending real-hardware confirmation:
    * This build has NOT YET been tested by the author on a physical DE10-Nano
      MiSTer FPGA (with retail Jaguar boot.rom RSA check and physical 93C46
      EEPROM) or on an original 1993 Atari Jaguar console / GameDrive /
      Skunkboard. Hardware & community test reports are very welcome.

--------------------------------------------------------------------------------
5. CHECKSUMS
--------------------------------------------------------------------------------
  Input ROM (user-supplied, NOT included):
    Cannon Fodder (World).j64
    Size   : 2,097,152 bytes
    CRC32  : 0xBDA405C6
    SHA-256: b052e81ce9ff1baba78d6628007db787d383c43309b57415e73d192d0ecc82f6

  Output ROM (generated after patching):
    Cannon Fodder (Bugfix v1.0).j64
    Size   : 2,097,152 bytes
    CRC32  : 0x17711074
    SHA-256: b990d7a210a9921bce15210d8118ae5714f9bc1ee061b0e58da2d77c3fa64115

  Release Files:
    cannon_fodder_bugfix.bps (923 B / 0.90 KiB)
      CRC32  : 0x2144DF1C
      SHA-256: f03d558bcda0190346e677faf4b843d785ef3de36480b2fe72cab82b88361ff6
    index.html (49,667 B / 48.50 KiB)
      SHA-256: 3feaddaaea22ca2a74945b05f7885640bcc207c41b931ba93588bb891827d062

--------------------------------------------------------------------------------
6. LEGAL NOTICE
--------------------------------------------------------------------------------
This release distributes ONLY original differential BPS1 patch instructions and
clean-room 68000 bugfix code. No copyrighted ROM data, graphics, audio, or
assets from Sensible Software, The Dome Software Developments, Virgin
Interactive, or Atari are included. You must supply your own legal dump of
Cannon Fodder (Atari Jaguar, 1995).


================================================================================
  [ESPANOL]  CANNON FODDER (ATARI JAGUAR) — PARCHE DE CORRECCION v1.0
================================================================================

--------------------------------------------------------------------------------
1. RESUMEN
--------------------------------------------------------------------------------
Este parche corrige cinco bugs del lanzamiento original de Cannon Fodder para
Atari Jaguar (1995), manteniendo 100% intactos la jugabilidad, los graficos, el
audio, el tamano del cartucho (2 MiB) y la compatibilidad estricta con silicio
Atari Jaguar Stock 1993:

  1. Corrige el cuelgue y corrupcion grafica en las pantallas de caidos
     ("LOST IN SERVICE") y ascensos ("HEROES IN VICTORY") con soldados de
     Rango 9 a 15 (causado por un solapamiento de 1.576 bytes al descomprimir
     el fondo sobre el banco de insignias en DRAM 0x0EC1B0 -> reubicado a
     0x0EC800).
  2. Elimina la reescritura completa incondicional de la EEPROM 93C46 al entrar
     a Boot Hill (de 64 palabras escritas por visita a 0 cuando los slots son
     validos).
  3. Convierte la escritura de EEPROM en atomica (interrupciones enmascaradas
     con SR=$2700 por palabra) y diferencial (lee antes y solo escribe palabras
     modificadas: baja de 64 a ~13 escrituras al guardar 1 slot y protege el
     otro slot frente a cortes de energia).
  4. Guarda y restaura mRecruit_NextID (0x1905C6) para eliminar el bug de
     clonacion de JOOLS/JOPS/STOO al cargar partida, manteniendo compatibilidad
     total con partidas guardadas de 1995.
  5. Corrige el estado de huecos vacios del escuadron al cargar partida
     (sprite = -1 en lugar de 0).

No se distribuye ninguna ROM comercial. Debes aportar tu propio volcado legal
de Cannon Fodder (World).j64 (2.097.152 bytes, CRC32 0xBDA405C6).

--------------------------------------------------------------------------------
2. COMO APLICAR EL PARCHE
--------------------------------------------------------------------------------
Opcion A — Parcheador Offline en Navegador (1 clic, sin instalar nada):
  1. Abre "index.html" en cualquier navegador moderno (o usa la pagina de
     GitHub Pages). Todo se ejecuta 100% en local y sin conexion.
  2. Arrastra o selecciona tu ROM original "Cannon Fodder (World).j64" (2 MB).
     Volcados .jag byte-swapped o con cabecera se normalizan automaticamente.
  3. Pulsa "Parchear y Descargar" para generar y verificar criptograficamente
     "Cannon Fodder (Bugfix v1.0).j64" (2 MB, CRC32 0x17711074).

Opcion B — Parcheador BPS tradicional (Flips / RomPatcher.js):
  1. Aplica "cannon_fodder_bugfix.bps" (923 B) sobre tu ROM original.

--------------------------------------------------------------------------------
3. ESTADO DE VERIFICACION
--------------------------------------------------------------------------------
- Verificado en JagLab (--stock --strict --bios boot.rom):
    * 5/5 terrenos (Jungla, Desierto, Hielo, Paramo, Interior) completan
      LOST IN SERVICE y HEROES IN VICTORY con Rangos 9-15 sin excepciones
      68000, sin alertas HWBugs.pdf y con 0 cortes de audio.
    * 7/7 pruebas automatizadas de EEPROM y carga/guardado aprobadas.
- Pendiente de confirmacion en hardware real:
    * Esta version aun no ha sido probada por el autor en MiSTer FPGA DE10-Nano
      (con boot.rom retail y EEPROM 93C46 fisica) ni en consola Atari Jaguar
      de 1993 / GameDrive / Skunkboard. Reportes de pruebas son bienvenidos.
================================================================================
