# Adquisición de ECG con AD8232 y Arduino UNO

Prototipo educativo de un electrocardiógrafo de una derivación, desarrollado por el **Grupo 11** en el curso *Electrónica para Ingeniería Biomédica* (Universidad del Desarrollo).

**Integrantes:** Juan Pablo Monsalve · Benjamin Ulloa

> **Aviso:** este es un prototipo educativo y **no es un dispositivo médico**. No debe usarse para diagnóstico. Para probarlo con una persona, el computador debe funcionar solo con batería (sin cargador conectado).

## Estado y versión presentada

- **Versión presentada:** `v1.0` 2026-12-01
- Parte I (problema y requerimientos): completa.
- Parte II (esquemático, PCB y archivos de fabricación): completa.
- Parte III (integración, pruebas y defensa): en curso

## Qué hace

El módulo AD8232 amplifica y filtra la señal captada por 3 electrodos de superficie. El Arduino UNO la digitaliza con su ADC de 10 bits, la filtra digitalmente (quita la deriva de la línea base y suaviza el ruido) y calcula la frecuencia cardíaca detectando el pico R. Una pantalla OLED I2C de 1,3" (128×64, controlador SH1106) muestra el trazo, los BPM y los avisos. La señal filtrada también se envía al computador por USB (serie, 115200 baudios) para verla en el Serial Plotter. Si un electrodo se desconecta, la pantalla muestra la alerta "ELECTRODO SUELTO".

## Arquitectura

```
Electrodos (RA, LA, RL) -> AD8232 -> Arduino UNO -> USB -> Computador (Serial Plotter)
                                          |
                                       OLED I2C
```

El diagrama de bloques completo está en `docs/`. 

## Conexiones

| AD8232 | Arduino UNO |
|---|---|
| 3.3V | 3V3 |
| GND | GND |
| OUTPUT | A0 |
| LO- | D11 |
| LO+ | D10 |
| SDN | sin conectar |

| OLED I2C | Arduino UNO |
|---|---|
| SDA | A4 |
| SCL | A5 |
| VCC y GND |  3V3 y GND |

En el prototipo, la PCB (shield) se monta sobre el Arduino. El AD8232 y la pantalla se unen con cables dupont.

## Cómo compilar y cargar el firmware

1. Abrir `firmware/ecg_ad8232/ecg_ad8232.ino` en el Arduino IDE.
2. Instalar desde el Gestor de bibliotecas: **Adafruit GFX Library** y **Adafruit SH110X**.
3. Seleccionar la placa **Arduino Uno** y el puerto correcto.
4. Cargar el sketch.

## Primera prueba

1. Con los electrodos puestos, abrir **Herramientas → Serial Plotter** a **115200 baudios**.
2. Debe verse un trazo con picos periódicos (complejos QRS), y en la pantalla el trazo y los BPM.
3. Al despegar un electrodo, la pantalla muestra "ELECTRODO SUELTO" y espera contacto.

## Pruebas realizadas

| Prueba | Criterio de aceptación | Resultado |
|---|---|---|
| Detección de electrodo desconectado | Alerta en pantalla al despegar y trazo normal al volver | Completado |
| Frecuencia de muestreo | 500 muestras por segundo o más (Parte I) | Completado |

**Limitaciones.** El grupo contó solo con 3 electrodos. La señal de ECG se observó con ellos, pero no se repitió con otras personas ni se comparó la frecuencia cardíaca con un equipo de referencia. El código espera 8 ms por vuelta y redibuja la pantalla en cada muestra, por lo que la tasa de muestreo queda bajo los 500 por segundo de la Parte I. Se priorizó ver el trazo y los BPM en la pantalla.

La evidencia (capturas y registros) está en `docs/`. `[PENDIENTE: enlazar archivos]`

## Estructura del repositorio

```
README.md
LICENSE
docs/            datasheets, bitacora.md, informes, evidencia
electronica/
  kicad/         proyecto KiCad (esquemático y PCB)
  libraries/     símbolos y footprints propios
  outputs/       Gerber, drill, BOM, STEP, PDF e imágenes
  caja/          modelos STL de la caja impresa en 3D
firmware/        código del Arduino
software/        herramientas del lado del computador
```

## Fabricación de la PCB

- 2 capas, ruteo por la cara inferior (B.Cu), 122,55 × 84,55 mm, 1,6 mm de espesor.
- Pistas y separaciones de 0,8 mm (regla de la fresadora CNC).
- 4 agujeros de montaje de 3,2 mm.

## Caja

Caja impresa en 3D, de dos piezas (`electronica/caja/`): base y tapa con ventana para la pantalla. Ver `docs/` para las fotos. `[PENDIENTE]`

## Licencia

MIT. Ver `LICENSE`.
