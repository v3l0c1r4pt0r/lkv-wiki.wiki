Architecture described below is used at least on encoder processor.

* single instruction is usually (always?) 32-bit wide
* it is big endian
* it has 32 general purpose registers
* it can address offset of up to 65535 bytes around value in register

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