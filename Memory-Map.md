```
0x0000 to 0x0FFF: BIOS (4K)\n
0x1000 to 0x17FF: Single Buffer VRAM (4 BPP, 2 pixels per byte)\n
0x1800 to 0x18FF: Reserved\n
0x1900 to 0x1930: Audio Data (4 Bits Per Voice * 4 Voices = 0x30 bytes)\n
0x1931: Player 1 controller state\n
0x1932: Player 2 controller state\n
0x1933 to 0x19A3: Palette Info\n
0x19A4 to 0x1A20: Reserved 120 bytes\n
0x1A21 to 0x3FFF: Working RAM\n
```