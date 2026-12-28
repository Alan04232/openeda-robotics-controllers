# MCP23017/I2C GPIO Extender - KiCad Library Record

## Summary
This project generates complete KiCad library files for Microchip's MCP23017 16 I/O Expander with I2C interface. Two packages are supported: SOIC-8 and SSOP-8.

## Components Generated
1. **MCP23017-SOIC-8** - 1x3mm-8SO (SOIC-8 Wide) footprint compatible
2. **MCP23017-SSOP-8** - 4.9mm x 4.9mm SSOP-8 footprint

## Generated Files
See the `generated/` subdirectory for:
- KiCad symbol and footprint files (.kicad_sym, .kicad_mod)
- JSON component schema with full datasheet validation
- SPICE model (if available from Microchip)

## Reference Datasheet
[Microchip MCP23017 Datasheet](https://ww1.microchip.com/downloads/en/DeviceDoc/MCP23017-Data-Sheet-DS00006248.pdf)

---

The component record follows the BoltzPCB EDA workflow with:
- Electrical characteristics documented from datasheet
- Pin mappings verified and numbered per Microchip datasheet
- Package dimensions measured from manufacturer drawings
- Footprint geometry validated against land pattern requirements
