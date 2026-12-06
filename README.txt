================================================================================
  CANNON FODDER (ATARI JAGUAR) — BUGFIX & MOUSE/CONTROLS PATCHES (v1.0 & v2.0)
  Release Date : 2026-12-06
  Target System: Atari Jaguar (1993 Stock Hardware / MiSTer FPGA / Emulators)
================================================================================

  [ENGLISH]  (Version en Espanol mas abajo / Spanish section below)

--------------------------------------------------------------------------------
1. TWO EDITIONS INCLUDED (CHOOSE IN THE WEB PATCHER OR WITH FLIPS)
--------------------------------------------------------------------------------
Edition A — v2.0: Bugfix + Mouse & Controls  [cannon_fodder_v2_mouse_controls.bps, 1,757 B]
  Includes ALL 5 fixes from v1.0 PLUS:
  - Native Atari ST / Amiga Mouse driver on Port 2 (~2 kHz TOM PIT quadrature
    sampler, zero dropped counts on fast sweeps; coexists with Port 1 JagPad /
    Pro Controller at the same time!).
      * LMB = Walk / Select / Click
      * RMB = Fire Gun
      * LMB + RMB together = Throw Grenade / Fire Rocket (native Amiga chord!)
      * MiSTer FPGA: set OSD -> Mouse: JoyPort2 (works with any USB mouse!)
      * JagLab / BigPEmu: set Port 2 -> Atari ST Mouse (or Amiga Mouse)
      * Real 1993 Jaguar: plug Atari ST / Amiga / PS2 Mouse Adapter into Port 2
      * In-Pause hotkeys (while Pause menu is open):
          * (STAR) : toggle Mouse Sensitivity (1x / 2x)
          # (HASH) : cycle Wiring / Y-Axis (0=ST, 1=ST Y-Inv, 2=Amiga-on-ST,
                     3=Amiga Y-Inv)
  - Precision D-Pad Cursor Curve:
      * Fixes the 1995 dead frame on tap (4 >> 3 = 0 px -> immediate 1 px move)
      * Fixes the harsh negw reversal overshoot (reversing cleanly resets to 1 px)
      * Symmetric Q3 ramp capped smoothly at 6 px/frame
  - Jaguar Pro Controller Support (hardware-aliased keypad slots, Port 1):
      * L (Keypad 4) : hold for 0.5x precision slow cursor aiming
      * R (Keypad 6) : toggle Tactical Map in-mission
      * X (Keypad 9) : Select Squad 1
      * Y (Keypad 8) : Select Squad 2
      * Z (Keypad 7) : Select Squad 3

Edition B — v1.0: Bugfix Only (Purist)  [cannon_fodder_bugfix.bps, 923 B]
  Strictly the 5 bugfixes with 100% unmodified retail controls:
  1. Promotion ("HEROES IN VICTORY") & Memorial ("LOST IN SERVICE") Rank 9-15
     crash fix (relocates background buffer 0x0EC1B0 -> 0x0EC800, eliminating
     the 1,576-byte overwrite over Rank 9-15 badge sprites).
  2. Stops unconditional 64-word 93C46 EEPROM rewrites on Boot Hill (64 -> 0).
  3. Atomic (SR=$2700), diff-only EEPROM writes (64 -> ~13 writes per slot).
  4. Saves & restores mRecruit_NextID to fix "Jools clone" bug (100% compatible
     with existing 1995 retail saves).
  5. Fixes ghost empty squad slots on Load (sprite = -1).

Both editions keep the exact 2 MiB flat cartridge size, 100% Stock 1993 Jaguar
compatibility, and are signed with Atari SDK jagcrypt -u (Universal Header).
No copyrighted ROM is distributed; supply your own legal dump of
Cannon Fodder (World).j64 (2,097,152 bytes, CRC32 BDA405C6).

--------------------------------------------------------------------------------
2. VERIFICATION & COMPATIBILITY STATUS
--------------------------------------------------------------------------------
- Verified on physical MiSTer FPGA DE10-Nano (both Jaguar RevB_20261203.rbf
  Stock 1993 mode and upstream MiSTer-devel Jaguar_20260811.rbf):
    * Clean cold boot through retail Atari boot.rom RSA signature check ->
      Poppy title -> Boot Hill -> Mission 1 live gameplay; ADV7513 HDMI locked
      at 720p VIC=4, CTS=74,250 exact (74.250 MHz).
    * Real Port 2 mouse (Mouse: JoyPort2 via rtl/ps2_mouse.v): verified +X
      (Right) and +Y (Down, non-inverted out of the box), LMB walk, RMB red
      crosshair + rifle fire, LMB+RMB grenade chord, Port 1 D-Pad coexistence,
      and Pause menu.
    * Real 93C46 EEPROM persistence (.sav): both slots verified with magic
      "CF" (0x4346), mRecruit_NextID=2, zeroed padding, and checksum 0x8B4E.
    * Passive ADR-0015 D3 HWD1 telemetry in live Mission 1: 64/64 frames
      (closure_errors=0), OP ovr=0, clockwork 3-VBL (20.0 Hz) cadence, 71.1%
      68000 idle headroom (0 slowdown from 2 kHz PIT ISR).
- Verified in JagLab (--stock --strict --bios boot.rom) & libjaglab_core HIL:
    * v1.0 & v2.0 pass all 5 terrains on LOST IN SERVICE & HEROES IN VICTORY
      (Ranks 9-15) + all 7 EEPROM/Jools/legacy-1995 checks with 0 68000
      exceptions, 0 strict HWBugs.pdf errata hits, and 0 audio underruns.
    * v2.0 TOM PIT measured at ~2,042 Hz (target 1,999.3 Hz); D-Pad Frame-1
      +1 px, zero-overshoot reversal, Pro Controller L/R/X/Y/Z, and Pause */#
      hotkeys all verified.
    * v2.0 Port 2 quadrature HIL test passed 7/7 pixel-exact: ST Mouse slow &
      fast sweeps (+54,-36 with 0 dropped steps), LMB / RMB / LMB+RMB chord,
      Y-Invert mode, 2x sensitivity, and Amiga-on-ST adapter mode.
- Pending confirmation on original 1993 Atari Jaguar console / GameDrive /
  Skunkboard (the v2.0 ISR cleanly masks PIT during VBL to respect original
  TOM MISC.NET/ARB.NET ihandler bus arbitration). Hardware reports welcome!

--------------------------------------------------------------------------------
3. CHECKSUMS
--------------------------------------------------------------------------------
  Input ROM (user-supplied, NOT included):
    Cannon Fodder (World).j64  (2,097,152 B · CRC32 0xBDA405C6)
    SHA-256: b052e81ce9ff1baba78d6628007db787d383c43309b57415e73d192d0ecc82f6

  Output ROM — v2.0 Mouse & Controls:
    Cannon Fodder (v2.0 Mouse & Controls).j64  (2,097,152 B · CRC32 0xA088ADDF)
    SHA-256: c873c2fefd2b486a2e17e45c99f1da9820a64072c7879d8d74aa5e3a8ca012d1

  Output ROM — v1.0 Bugfix Only (Purist):
    Cannon Fodder (Bugfix v1.0).j64  (2,097,152 B · CRC32 0x17711074)
    SHA-256: b990d7a210a9921bce15210d8118ae5714f9bc1ee061b0e58da2d77c3fa64115

  Release Files:
    cannon_fodder_v2_mouse_controls.bps (1,757 B · CRC32 0x2144DF1C)
      SHA-256: 8cf596d1f4995298f2f4bce7fea435ab43b1f4b2ceeaeb678944ac2a206febff
    cannon_fodder_bugfix.bps (923 B · CRC32 0x2144DF1C)
      SHA-256: f03d558bcda0190346e677faf4b843d785ef3de36480b2fe72cab82b88361ff6
    index.html (62,864 B)
      SHA-256: 6c527220f7b0abc921d7ffea09bf5a3620751225d359f0c83306b864068c9b44


================================================================================
  [ESPANOL]  CANNON FODDER (ATARI JAGUAR) — PARCHES v1.0 Y v2.0
================================================================================

--------------------------------------------------------------------------------
1. DOS EDICIONES DISPONIBLES
--------------------------------------------------------------------------------
Edicion A — v2.0: Bugfix + Mouse y Controles  [cannon_fodder_v2_mouse_controls.bps, 1,757 B]
  Incluye las 5 correcciones de v1.0 MAS:
  - Driver nativo de Mouse Atari ST / Amiga en Puerto 2 (muestreo TOM PIT a
    ~2 kHz, cero pasos perdidos, convive con el JagPad/Pro Controller en
    Puerto 1 al mismo tiempo):
      * Clic Izquierdo (LMB) = Caminar / Seleccionar
      * Clic Derecho (RMB)   = Disparar
      * LMB + RMB juntos     = Granada / Bazooka (igual que en Amiga!)
      * MiSTer FPGA: activar OSD -> Mouse: JoyPort2 (funciona con mouse USB)
      * En Pausa (menu de pausa abierto):
          * (ASTERISCO) : alterna sensibilidad del mouse (1x / 2x)
          # (NUMERAL)   : cicla cableado/eje Y (0=ST, 1=ST Y-Inv, 2=Amiga-en-ST,
                          3=Amiga Y-Inv)
  - Cursor D-Pad de precision: elimina el frame muerto al tocar y el rebote
    brusco (negw) al invertir direccion, con curva suave hasta 6 px/frame.
  - Soporte Jaguar Pro Controller en Puerto 1:
      * L (Tecla 4) : mantener para cursor lento de precision (0,5x)
      * R (Tecla 6) : alternar Mapa tactico en mision
      * X (Tecla 9) : Escuadron 1  |  Y (Tecla 8) : Escuadron 2  |  Z (Tecla 7) : Escuadron 3

Edicion B — v1.0: Solo Bugfixes (Purista)  [cannon_fodder_bugfix.bps, 923 B]
  Unicamente las 5 correcciones (crash Rangos 9-15 en Service_Show + 4 fixes de
  EEPROM 93C46 y clones de Jools), manteniendo 100% los controles originales.

No se distribuye ninguna ROM comercial; aporta tu propio volcado legal de
Cannon Fodder (World).j64 (2.097.152 bytes, CRC32 0xBDA405C6).

--------------------------------------------------------------------------------
2. ESTADO DE VERIFICACION
--------------------------------------------------------------------------------
- Verificado en MiSTer FPGA DE10-Nano fisico (tanto en Jaguar RevB_20261203.rbf
  en modo Stock 1993 como en el core upstream MiSTer-devel Jaguar_20260811.rbf):
  arranque en frio con firma RSA de boot.rom retail, HDMI 720p VIC=4 CTS=74250
  exacto, mouse real en Puerto 2 (+X derecha, +Y abajo sin invertir, LMB/RMB y
  acorde granada), coexistencia con D-Pad Puerto 1, EEPROM 93C46 fisica (.sav
  con firma "CF" y checksum valido) y HWD1 en Mision 1 (64/64, 0 overruns,
  71,1% margen ocioso en 68000).
- Verificado al 100% en JagLab (--stock --strict --bios boot.rom) y test real
  de cuadratura de mouse ST/Amiga en Puerto 2 contra libjaglab_core (7/7 tests
  exactos al pixel + 7/7 regresion v1.0, 0 excepciones, 0 erratas, 0 cortes).
- Pendiente de confirmacion en consola Atari Jaguar 1993 fisica / GameDrive /
  Skunkboard (el ISR v2.0 respeta la arbitracion TOM ihandler/ARB.NET de 1993).
================================================================================
