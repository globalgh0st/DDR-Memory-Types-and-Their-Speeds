# DDR Memory Types and Their Speeds

## DDR (Double Data Rate) SDRAM

| Standard | Speed (MT/s) | Module Name | Voltage | Peak Bandwidth |
|----------|--------------|-------------|---------|----------------|
| DDR-200  | 200          | PC-1600     | 2.5V    | 1.6 GB/s       |
| DDR-266  | 266          | PC-2100     | 2.5V    | 2.1 GB/s       |
| DDR-333  | 333          | PC-2700     | 2.5V    | 2.7 GB/s       |
| DDR-400  | 400          | PC-3200     | 2.5V    | 3.2 GB/s       |

## DDR2 SDRAM

| Standard   | Speed (MT/s) | Module Name | Voltage | Peak Bandwidth |
|------------|--------------|-------------|---------|----------------|
| DDR2-400   | 400          | PC2-3200    | 1.8V    | 3.2 GB/s       |
| DDR2-533   | 533          | PC2-4200    | 1.8V    | 4.2 GB/s       |
| DDR2-667   | 667          | PC2-5300    | 1.8V    | 5.3 GB/s       |
| DDR2-800   | 800          | PC2-6400    | 1.8V    | 6.4 GB/s       |
| DDR2-1066  | 1066         | PC2-8500    | 1.8V    | 8.5 GB/s       |

## DDR3 SDRAM

| Standard   | Speed (MT/s) | Module Name | Voltage | Peak Bandwidth |
|------------|--------------|-------------|---------|----------------|
| DDR3-800   | 800          | PC3-6400    | 1.5V    | 6.4 GB/s       |
| DDR3-1066  | 1066         | PC3-8500    | 1.5V    | 8.5 GB/s       |
| DDR3-1333  | 1333         | PC3-10600   | 1.5V    | 10.6 GB/s      |
| DDR3-1600  | 1600         | PC3-12800   | 1.5V    | 12.8 GB/s      |
| DDR3-1866  | 1866         | PC3-14900   | 1.5V    | 14.9 GB/s      |
| DDR3-2133  | 2133         | PC3-17000   | 1.5V    | 17.0 GB/s      |

## DDR3L SDRAM (Low Voltage)

| Standard    | Speed (MT/s) | Module Name  | Voltage | Peak Bandwidth |
|-------------|--------------|--------------|---------|----------------|
| DDR3L-1333  | 1333         | PC3L-10600   | 1.35V   | 10.6 GB/s      |
| DDR3L-1600  | 1600         | PC3L-12800   | 1.35V   | 12.8 GB/s      |

## DDR4 SDRAM

| Standard   | Speed (MT/s) | Module Name | Voltage | Peak Bandwidth |
|------------|--------------|-------------|---------|----------------|
| DDR4-2133  | 2133         | PC4-17000   | 1.2V    | 17.0 GB/s      |
| DDR4-2400  | 2400         | PC4-19200   | 1.2V    | 19.2 GB/s      |
| DDR4-2666  | 2666         | PC4-21300   | 1.2V    | 21.3 GB/s      |
| DDR4-2933  | 2933         | PC4-23400   | 1.2V    | 23.4 GB/s      |
| DDR4-3200  | 3200         | PC4-25600   | 1.2V    | 25.6 GB/s      |
| DDR4-3600  | 3600         | PC4-28800   | 1.2V    | 28.8 GB/s      |
| DDR4-4800  | 4800         | PC4-38400   | 1.2V    | 38.4 GB/s      |

## DDR5 SDRAM

| Standard   | Speed (MT/s) | Module Name | Voltage | Peak Bandwidth |
|------------|--------------|-------------|---------|----------------|
| DDR5-4800  | 4800         | PC5-38400   | 1.1V    | 38.4 GB/s      |
| DDR5-5200  | 5200         | PC5-41600   | 1.1V    | 41.6 GB/s      |
| DDR5-5600  | 5600         | PC5-44800   | 1.1V    | 44.8 GB/s      |
| DDR5-6000  | 6000         | PC5-48000   | 1.1V    | 48.0 GB/s      |
| DDR5-6400  | 6400         | PC5-51200   | 1.1V    | 51.2 GB/s      |
| DDR5-7200  | 7200         | PC5-57600   | 1.1V    | 57.6 GB/s      |
| DDR5-8000  | 8000         | PC5-64000   | 1.1V    | 64.0 GB/s      |

---

## Naming Convention

The module name (e.g., `PC3-12800`) represents the **theoretical peak bandwidth in MB/s**.

### Formula

```
Bandwidth (MB/s) = Transfer Rate (MT/s) × 8 bytes
```

**Example:** DDR3-1600 → 1600 × 8 = 12,800 MB/s → **PC3-12800**

### Generation Prefixes

| Prefix | Generation |
|--------|------------|
| PC     | DDR        |
| PC2    | DDR2       |
| PC3    | DDR3       |
| PC4    | DDR4       |
| PC5    | DDR5       |

> **Note:** The "L" suffix (e.g., DDR3L, PC3L) indicates **low-voltage** variants.
