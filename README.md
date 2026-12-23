# Glyph S3 motor monitor

Compiled ESP32-S3 application recovered from a Glyph S3 board. The serial log reports motor status, temperature and vibration, and labels some displayed readings as simulated.

| Image detail | Value |
| --- | --- |
| File | `GlyphS3-app-0x10000.bin` |
| Size | 960,016 bytes |
| Original application offset | `0x10000` |
| Original flash capacity | 4 MiB |

The embedded application SHA-256 digest passed verification. To check the entire downloaded file, compare its SHA-256 with the value below.

```
d8b752b28e0f047ead7d499881b67e146835fa2aac2f502119c2ab0b20e0873a
```

This application requires a compatible bootloader and partition layout. It excludes the bootloader, partition table, separate settings partitions and Arduino source code. Treat the binary as sensitive because configuration values can be compiled into the program.
