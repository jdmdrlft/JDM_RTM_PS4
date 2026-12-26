# Historial de cambios

## 2.0.0 — 26 de diciembre de 2026

### Centro de Operaciones Móvil

- El búnker muestra por separado el garaje personal, el remolque antiaéreo, la cabina y el remolque del MOC.
- **Edit trailer** permite elegir el estilo de la matrícula del remolque, incluidas las opciones predeterminadas. El texto se comparte con la cabina y requiere marcar una casilla específica para modificarlo.
- El editor valida la matrícula antes de aplicarla y admite hasta ocho letras, números o espacios. Guarda el texto anterior en la copia de la operación.
- Se pueden editar los colores, el acabado perlado, la decoración y las torretas instaladas.
- Se corrigió la asignación del vehículo personal a la plaza 01 y la validación de la lectura del remolque al iniciar una conexión.

### Vehículos y garajes

- **Import JSON** junto a **Edit car** permite sustituir únicamente el coche seleccionado y elegir un vehículo de un archivo con varias entradas.
- Se revisaron el guardado de colores RGB y la comprobación de los cambios en vehículos guardados.
- Se ampliaron el catálogo, las imágenes y las opciones de modificación. Se añadieron nombres de claxon de Halloween y otras variantes.
- El registro identifica vehículos guardados que no se han podido asociar a un garaje.

### Nombres y estadísticas

- **Names** incorpora vehículos de Arena War y campos de hasta 62 bytes.
- **Debug** permite comparar capturas de estadísticas e incluye los ajustes del remolque.
- Se actualizó la lista de estadísticas de **Main → Unlock All**.

### Limitaciones conocidas

- El búnker vuelve a copiar el texto de la matrícula de la cabina al enganchar el remolque. Solo el diseño se configura de forma independiente.
- La compatibilidad de los vehículos y sus modificaciones depende de la versión del juego. La persistencia de los cambios en PS4 queda pendiente de verificación.
