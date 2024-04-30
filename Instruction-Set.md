```
# Means Immediate Value
$ Means Address Value
Neither Of The Above Means Implied (No Operand)
Implied instructions require their operand to be 0x00 (hex 0)

Instruction Format is 3 bytes, first is opcode and second and third are operands (big endian)

    0x00 | NOP: Do Nothing
    0x01 | LDA #: Load accumulator with a value.
    0x02 | LDY #: Load Y register with a value.
    0x03 | LDX #: Load X register with a value.
    0x04 | STA $: Store accumulator value into memory.
    0x05 | STY $: Store Y register value into memory.
    0x06 | STX $: Store X register value into memory.
    0x07 | ADD $: Add value from memory to accumulator.
    0x08 | SUB $: Subtract value from memory from accumulator.
    0x09 | AND $: Bitwise AND operation with accumulator and memory value.
    0x0A | ORA $: Bitwise OR operation with accumulator and memory value.
    0x0B | EOR $: Bitwise XOR operation with accumulator and memory value.
    0x0C | CMP $: Compare accumulator with memory value.
    0x0D | CPX #: Compare X register with immediate value.
    0X0E | CPY #: Compare Y register with immediate value.
    0x0F | BEQ $: Branch if equal (jump if equal flag is set).
    0x10 | BNE $: Branch if not equal (jump is equal flag is not set).
    0x11 | BPS $: Branch if positive (jump if sign flag is not set).
    0x12 | BMI $: Branch if minus (jump if sign flag is set).
    0x13 | JMP $: Unconditional jump to a memory address.
    0x14 | RES: RESERVED.
    0x15 | INT #: Software interrupt to call BIOS functions.
    0x16 | LDA $: Load accumulator with memory value.
    0x17 | LDX $: Load X register with memory value.
    0x18 | LDY $: Load Y register with memory value.
    0x19 | RES: RESERVED.
    0x1A | SOX $: Stores Accumulator To An Address With X As An Offset.
    0x1B | SOY $: Stores To An Address With Y As An Offset.
    0x1C | INX #: Increments X By Some Value.
    0x1D | DEX #: Decrements X By Some Value.
    0x1E | INY #: Increments Y By Some Value.
    0x1F | DEY #: Decrements Y By Some Value.
    0x20 | SXY $: Stores Accumulator With X and Y As Offsets.

Notes about BPS and BMI: BPS and BMI *do not* jump if a number is positive or negative (see below);
  the CMP instruction will set the sign flag if the number is less than the value you are comparing to

*JUMPS DO NOT SAVE PROGRAM COUNTER.*
```