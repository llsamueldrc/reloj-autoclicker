# RELOJ AutoClicker

Utilidad portátil para Windows que mueve el cursor dentro de un recuadro y se detiene con doble `Tab`. La tira flotante muestra la hora actual del computador en formato de 12 horas.

## Características

- Movimiento del cursor dentro de un recuadro delimitado.
- Detención con doble `Tab` (un solo `Tab` no lo detiene).
- Tira flotante con la hora actual en formato de 12 horas.
- Colores de estado: cian = activo, ámbar = pausado por actividad, gris = detenido.
- Versión instalable y versión portable.
- No se conecta a internet ni envía datos.

## Descarga

Descarga el archivo `RELOJ.zip` desde la sección [Releases](../../releases). Contiene:

- `RELOJ-Setup.exe` — instalador recomendado.
- `RELOJ.exe` — versión portable, sin instalación.
- `LEEME.txt` — instrucciones rápidas.

## Instalación recomendada

1. Ejecutar `RELOJ-Setup.exe`.
2. Si Windows muestra SmartScreen, pulsar **Más información** y luego **Ejecutar de todas formas**.
3. El instalador no necesita administrador. Instala la aplicación para el usuario actual y crea accesos en el Escritorio y en el menú Inicio.

## Uso portable

Ejecutar `RELOJ.exe` directamente. No requiere Python ni instalar dependencias. La configuración se guarda en `%APPDATA%\RELOJ\reloj_config.yml`.

## Uso

1. Pulsar **Iniciar** y arrastrar para seleccionar el recuadro.
2. El movimiento comienza automáticamente.
3. La tira flotante muestra la hora y el color del estado.
4. Doble `Tab` detiene el movimiento.
5. Hacer clic en la tira restaura la ventana.

## Desinstalación

Usar **Configuración > Aplicaciones > RELOJ** o el acceso **Desinstalar RELOJ** del menú Inicio. La configuración personal se conserva en `%APPDATA%\RELOJ`.

## Nota de seguridad

La aplicación no está firmada digitalmente; por eso SmartScreen puede advertir. No se conecta a internet y no envía datos.

## Autor

Samuel David Rodriguez Contreras

## Licencia

[MIT](LICENSE) © 2026 Samuel David Rodriguez Contreras
