Architecture described below is used at least on encoder processor.

* single instruction is usually (always?) 32-bit wide
* it is big endian
* it has 31 general purpose registers
* it can address offset of up to 65535 bytes around value in register
* slots similar to MIPS present, so on jump, instruction immediately after jump is executed simultaneously

# Registers

There are 31 general purpose registers. `r0` is fixed to zero, and causes a crash if any non-zero value is written to it.

# Encoding

## R Type instruction

| Opcode        | Destination  | Source | Base   | Offset  |
| ------------- | ------------ | ------ | ------ | ------- |
| 6 bits        | 5 bits       | 5 bits | 5 bits | 11 bits |

## I Type instruction

| Opcode        | Destination  | Source | Offset  |
| ------------- | ------------ | ------ | ------- |
| 6 bits        | 5 bits       | 5 bits | 16 bits |

## J Type instruction

| Opcode        | Offset  |
| ------------- | ------- |
| 6 bits        | 26 bits |

Jump address is computed by formula:
```
addr = offset * 4 + PC
```
where PC is program counter before execution of jump instruction

# Instruction Set

## Load Address (_la_)

```$rt = $rs + 0x00```

| Opcode        | Param  | Param | Offset |
| ------------- | ------ | ----- | ------ |
| `0b101010`    | rt     | rs    | `0x00` |

### Example

```la $1,$2+0x1234```
encodes to unpacked form:
```0x2a 0x01 0x02 0x1234```
and finally is packed into 32 bits:
```0xa8221234```

# Instruction List

| Opcode | Name | Description     | Type | Operation                  |
| ------ | ---- | --------------- | ---- | -------------------------- |
| 00     | jmp  | Jump            | J    | `$pc += imm * 4          ` |
| 01     | call | Call            | J    | `                        ` |
| 02     |      |                 |      | `                        ` |
| 03     | j?   | Jump if ?       | J    | `                        ` |
| 04     | jg   | Jump if greater | J    | `                        ` |
| 05     |      |                 |      | `                        ` |
| 06     | lh   | Load high       | I    | `$rt \|= imm             ` |
| 07     |      |                 |      | `                        ` |
| 08     |      |                 | I    | `                        ` |
| 09     |      |                 |      | `                        ` |
| 0a     |      |                 |      | `                        ` |
| 0b     |      |                 |      | `                        ` |
| 0c     |      |                 |      | `                        ` |
| 0d     |      |                 |      | `                        ` |
| 0e     |      |                 |      | `                        ` |
| 0f     |      |                 |      | `                        ` |
| 10     |      |                 |      | `                        ` |
| 11     | ret  | Return          |      | `                        ` |
| 12     |      |                 |      | `                        ` |
| 13     |      |                 |      | `                        ` |
| 14     |      |                 |      | `                        ` |
| 15     |      |                 |      | `                        ` |
| 16     |      |                 |      | `                        ` |
| 17     |      |                 |      | `                        ` |
| 18     |      |                 |      | `                        ` |
| 19     |      |                 |      | `                        ` |
| 1a     |      |                 |      | `                        ` |
| 1b     |      |                 |      | `                        ` |
| 1c     |      |                 |      | `                        ` |
| 1d     |      |                 |      | `                        ` |
| 1e     |      |                 |      | `                        ` |
| 1f     |      |                 |      | `                        ` |
| 20     |      |                 |      | `                        ` |
| 21     | lw   | Load Word       | R    | `$rt = *($rs + $rb + imm)` |
| 22     |      |                 |      | `                        ` |
| 23     |      |                 |      | `                        ` |
| 24     |      |                 |      | `                        ` |
| 25     |      |                 |      | `                        ` |
| 26     |      |                 |      | `                        ` |
| 27     | addi | Add immediate           | I    | `$rt = $rs + signextend(imm)          ` |
| 28     | addi | Add immediate           | I    | `$rt = $rs + signextend(imm)          ` |
| 29     | andi | Bitwise AND immediate   | I    | `$rt = $rs & imm        ` |
| 2a     | ori  | Bitwise OR immediate    | I    | `$rt = $rs \| imm         ` |
| 2b     | xori | Bitwise XOR immediate   | I    | `$rt = $rs ^ imm        ` |
| 2c     | multi | Signed multiply immediate  | I    | `$rt = $rs * imm` |
| 2d     | multi | Signed multiply immediate  | I    | `$rt = $rs * imm` |
| 2e     | slli  | Shift left logical immediate  | I     | `$rt = $rs << imm[5:0]` |
| 2f     | cmp  | Compare         | R/I  | `                        ` |
| 30     |      |                 |      | `                        ` |
| 31     |      |                 | R/I  | `                        ` |
| 32     |      |                 |      | `                        ` |
| 33     |      |                 |      | `                        ` |
| 34     |      |                 |      | `                        ` |
| 35     | sw   | Store Word      | R    | `*($rt + $rs + imm) = $rb` |
| 36     |      |                 | R    | `                        ` |
| 37     |      |                 |      | `                        ` |
| 38     |      |                 | R    | `                        ` |
| 39     |      |                 | R    | `                        ` |
| 3a     |      |                 |      | `                        ` |
| 3b     |      |                 |      | `                        ` |
| 3c     |      |                 |      | `                        ` |
| 3d     |      |                 |      | `                        ` |
| 3e     |      |                 |      | `                        ` |
| 3f     |      |                 |      | `                        ` |

# References
* [binutils-gdb-lkv373a/opcodes/lkv373a-dis.c:213](https://github.com/v3l0c1r4pt0r/binutils-gdb-lkv373a/blob/lkv373a/opcodes/lkv373a-dis.c#L213)