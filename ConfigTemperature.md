# Configuring temperature

Always is important configuring your CPU temperatures. You can use temperatures provided by the manufacturer and use this values in the configuration dialog.

Always you can use the `sensors` command to see the maximum temperatures detected for your CPU:
```
$ sensors
coretemp-isa-0000
Adapter: ISA adapter
Physical id 0:  +61.0°C  (high = +87.0°C, crit = +105.0°C)
Core 0:         +60.0°C  (high = +87.0°C, crit = +105.0°C)
Core 1:         +61.0°C  (high = +87.0°C, crit = +105.0°C)
Core 2:         +56.0°C  (high = +87.0°C, crit = +105.0°C)
Core 3:         +57.0°C  (high = +87.0°C, crit = +105.0°C)
```
You can use `high` and `crit` values.
