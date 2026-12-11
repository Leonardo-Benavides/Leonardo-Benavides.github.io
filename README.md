# Web Flasher Directo — `bh1415_controller_c5` (ESP32-C5)

Instalador web vía Web Serial API ([ESP Web Tools](https://esphome.github.io/esp-web-tools/)) para flashear el firmware **`bh1415_controller_c5`** directamente al **ESP32-C5** por su controlador nativo **USB Serial/JTAG** (`GPIO13` / `GPIO14`), sin puente UART externo.

---

## Conexión USB Directa (Cable USB Cortado)

| Cable USB-A | Señal | Pin ESP32-C5 | Notas |
|---|---|---|---|
| **Blanco** | `USB D-` | `GPIO13` | Directo (o resistencia `22 Ω` en serie) |
| **Verde** | `USB D+` | `GPIO14` | Directo (o resistencia `22 Ω` en serie) |
| **Negro** | `GND` | `GND` | Obligatorio |
| **Rojo** | `+5V` | Entrada regulador `3.3V` | **Nunca conectar `+5V` directo a `3V3`**; dejar sin conectar si la placa tiene su propia fuente `3.3V` |

* **Auto-reset / Reflasheo sin botones:** el controlador USB Serial/JTAG (`VID 0x303a / PID 0x1001`) entra automáticamente en modo descarga sin cablear `EN` ni `GPIO28`, siempre que el firmware mantenga `CONFIG_USJ_ENABLE_USB_SERIAL_JTAG=y`, no entre en sleep y no reasigne `GPIO13`/`GPIO14`.
* **Consola serial:** la consola primaria del firmware está configurada en USB Serial/JTAG (`115200 baud`), por lo que el Monitor Serial Web de `index.html` muestra los logs directamente por el mismo cable USB.

---

## Distribución del Firmware (3 binarios, preserva NVS)

El manifiesto [`manifest.json`](manifest.json) flashea las 3 partes por separado para **no sobrescribir la partición `nvs` (`0x9000`)** donde se almacenan frecuencia, duty y credenciales Wi-Fi:

| Archivo | Offset Hex | Offset Decimal | Función |
|---|---|---|---|
| `firmware/bootloader.bin` | `0x2000` | `8192` | Bootloader de segunda etapa (ESP32-C5) |
| `firmware/partition-table.bin` | `0x8000` | `32768` | Tabla de particiones (`nvs`, `phy_init`, `factory`) |
| `firmware/bh1415_controller.bin` | `0x20000` | `131072` | Aplicación principal `bh1415_controller_c5` |

---

## Actualización de Releases

Después de recompilar con `idf.py build` en `bh1415_controller_c5`:

```bash
./release.sh
```

*(En Windows: `.\release.bat` o `.\release.ps1`.)*
El script copia los 3 binarios desde `build/` hacia `./firmware/`, incrementa la versión en `manifest.json` e `index.html`, crea el commit/tag y publica en la rama `bh1415_controller_c5_web`.
