**Block:** DRAM Vector Accumulator Test Vector Generator
(`dram_vacc_tvg`)
**Block Author**: Jason Manley, Arash Parsa
**Document Author**: Jason Manley

## Summary

Comprehensive TVG for the DRAM Vector Accumulator.

## Mask Parameters

| Parameter         | Variable | Description |
| ----------------- | -------- | ----------- |
| Number of Vectors | len      |             |
|  |

## Ports

| Port       | Dir | Data Type   | Description |
| ---------- | --- | ----------- | ----------- |
| tvg_sel   | in  | boolean     |             |
| sync_in   | in  | boolean     |             |
| data_in   | in  | ufix_32_0 |             |
| valid_in  | in  | boolean     |             |
| sync_out  | out | boolean     |             |
| data_out  | out | ufix_32_0 |             |
| valid_out | out | boolean     |             |
|  |

## Description

Comprehensive TVG for the DRAM Vector Accumulator.

[Category:Block Documentation](Category:Block_Documentation "wikilink")