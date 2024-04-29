```
0x0000 to 0x0FFF: BIOS (4K)
0x1000 to 0x2FFF: Single Buffer VRAM (4 BPP, 2 pixels per byte)
0x3000 to 0x3010: Audio Data (1 Byte Per Voice * 16 Voices = 16 Bytes)
0x3011: Player 1 controller state
0x3011: Player 2 controller state
0x3012 to 0x3022: Palette Info
0x3022 to 0xFFFF: Working RAM
```