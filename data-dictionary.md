| Column | Data Type | Format/Units | Notes |
| ------ | --------- | ------ | ----- |
| `station` | `string` | 3-letter FAA code | ASOS station identifier (MOB, PNS, ECP, TLH, GNV, JAX) |
| `valid` | `datetime` | UTC/Z (`YY:MM:DD HH:MM:SS`) | Time of observation in the UTC/Z time zone |
| `tmpf` | `float64` | Degrees Fahrenheit | Ambient air temperature at ~1.5m AGL |
