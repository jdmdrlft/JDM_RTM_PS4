# JDM - RTM 2.0.0

Editor de **GTA V 1.57 para PS4** que se ejecuta en Windows. Permite consultar garajes, personalizar vehículos, editar nombres y comparar estadísticas de un personaje.

Desarrollado por **jdm_drlft** a partir de [Arise - RTM](https://github.com/Amethxst/Arise-RTM-GTAV-PS4) de **yAmethxst**. Consulta los [cambios de la versión 2.0.0](CHANGELOG.md).

## Instalación

1. Prepara un PC con Windows y .NET Framework 4.8.1. La PS4 debe tener GoldHEN y ps4debug disponibles en la misma red.
2. Descarga el paquete completo desde **Releases**. Extrae toda la carpeta en una ubicación con permisos de escritura.
3. Ejecuta `JDM - RTM.exe` junto a `jdm_backend.dll`. Conserva `profile.ini`, `offsets.ini` y las carpetas de recursos.
4. Introduce la IP de tu consola, conecta y selecciona el personaje activo. **MP0** corresponde al primero y **MP1** al segundo.
5. Abre **Garage Editor → Refresh garages**. Comprueba el modelo, la matrícula y la plaza antes de aplicar cambios.

Para actualizar una instalación existente, cierra la aplicación, guarda una copia de tu carpeta y extrae el ZIP de actualización sobre ella. Sustituye el ejecutable y la DLL juntos.

## Matrícula del Centro de Operaciones Móvil

En **Garage Editor → Bunker** encontrarás cuatro plazas.

| Plaza | Contenido |
| --- | --- |
| 01 · MOC Garage | Vehículo personal guardado dentro del MOC |
| 02 · Anti-Aircraft Trailer | Remolque antiaéreo |
| 03 · MOC Cab | Cabina Hauler Custom o Phantom Custom |
| 04 · MOC Trailer | Remolque del centro de operaciones |

Selecciona **04 · MOC Trailer → Edit trailer**. Para cambiar el diseño de la placa, elige **Plate style**. Si solo quieres cambiar el diseño, deja la casilla de texto desmarcada.

El juego copia el texto de la cabina al remolque al engancharlos. Para cambiarlo en ambos, marca **Change plate text on cab AND trailer** y escribe de 1 a 8 caracteres. Se admiten letras A–Z, números y espacios. Por ejemplo, `JDM 2026`.

Pulsa **Apply trailer**, revisa el resumen y confirma. Si quieres solicitar el guardado, activa **Save after write** antes de aplicar. Devuelve el MOC al almacenamiento, vuelve a solicitarlo y comprueba la matrícula. Si la casilla está deshabilitada, verifica que la cabina figure en la plaza 03 y vuelve a cargar los garajes.

## Otras funciones

- **Garage Editor** permite exportar vehículos e importar un JSON en la plaza seleccionada. La importación sustituye el vehículo existente. Si el archivo contiene varios, puedes elegir uno.
- **Vehicle** permite modificar pinturas, ruedas, claxon, matrícula y otras opciones compatibles con el modelo.
- **Names** incluye vehículos de Arena War y campos de hasta 62 bytes. Algunos caracteres ocupan varios bytes.
- **Debug** permite guardar dos capturas de estadísticas del mismo personaje y comparar sus diferencias.
- También incluye editores de atuendos, tatuajes, golpes y estadísticas.

## Compatibilidad y copias

La presencia de un vehículo en el catálogo no garantiza que la versión instalada del juego lo admita. Si una plaza aparece sin verificar, comprueba los datos del personaje antes de continuar. Conserva las copias de `garage_backups` y verifica los cambios después de reiniciar la sesión. La lectura inmediata no garantiza que el juego conserve los datos.

Esta compilación se ha comprobado con pruebas simuladas. Queda pendiente la validación en consola. Al comunicar un fallo, incluye la versión, la pestaña y los pasos para reproducirlo. Oculta la IP y cualquier dato personal de las capturas.

## Créditos y licencias

El paquete completo incluye `CREDITS.txt`, `LICENSE`, `LICENSE-NamesRTM` y los avisos de licencia y código fuente de ps4debug-NG. Conserva estos archivos al redistribuirlo. Proyecto independiente, sin afiliación con Rockstar Games.
