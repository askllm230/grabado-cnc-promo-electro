# Grabado CNC "PROMO ELECTRO 2026"

Programa en código G para grabar con fresadora CNC el texto "PROMO ELECTRO 2026" y un engranaje. Lo hice para la materia CNC y CAD-CAM de la E.E.T. N°22 "Tte. Benjamín Matienzo" de Presidencia Roque Sáenz Peña (Chaco), donde terminé la orientación electromecánica en 2026.

Lo escribí a mano, coordenada por coordenada. Primero lo probé en el simulador WinUnisoft y después lo corrí en la fresadora de la escuela, una ZXK-25 con control GSK 928MA, grabando sobre una tabla de madera. Funcionó igual que en la simulación.

![Simulación en WinUnisoft](simulacion_winunisoft.png)

## Archivos

- `promo_electro_2026.nc`: el programa completo (216 líneas).
- `simulacion_winunisoft.png`: captura del resultado en el simulador.

## Datos del programa

| Parámetro | Valor |
|---|---|
| Herramienta | T1.1 |
| Avance | F400 mm/min |
| Velocidad del husillo | S800 rev/min |
| Profundidad de grabado | Z-3 mm |
| Altura de seguridad | Z10 mm |
| Coordenadas | Absolutas (G90) |
| Tiempo simulado | 8 min 10 s |
| Colisiones en la simulación | 0 |

El engranaje está arriba a la derecha, entre X376 y X474 y entre Y11 e Y109. El texto va abajo, con Y negativo, en dos renglones. Cada trazo baja con G1 a Z-3, recorre la letra y sube con G0 a Z10 antes de ir a la siguiente. Al final la herramienta se aleja a X0 Y150, para el husillo con M5 y termina con M30.

## Cómo usarlo

En WinUnisoft se abre el archivo como programa de fresado y se corre la simulación. En la ZXK-25 con GSK 928MA corrió tal cual está. En otra máquina hay que revisar el cero pieza, la herramienta y si el control acepta el formato con números de bloque N.

Antes de mecanizar conviene simularlo primero y probar con la herramienta en el aire.

## Autor

Erwin Ostapcuk, técnico electromecánico.
