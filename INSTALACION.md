# MaciASL 1.6.5 en castellano

[Descargar el ZIP de idioma](https://github.com/kaoskinkae/MaciASL-es/releases/download/es-1.6.5-r1/MaciASL-1.6.5-es-standalone.zip) · [Aplicación original de Acidanthera](https://github.com/acidanthera/MaciASL/releases/tag/1.6.5)

1. Cierra MaciASL. En Finder, selecciona la aplicación y pulsa ⌘D para crear una copia de prueba. Conserva el original.
2. Descomprime el ZIP. Obtendrás la carpeta `es.lproj` con cinco archivos de texto.
3. Haz clic derecho en la copia de MaciASL y selecciona **Mostrar contenido del paquete**. Abre `Contents/Resources`.
4. Si ya hay una carpeta `es.lproj`, guarda una copia fuera de la aplicación. Sustitúyela por la del ZIP. Comprueba que ves `Contents/Resources/es.lproj/MainMenu.strings` sin carpetas intermedias.
5. Con el español como idioma preferido, abre la copia. Revisa **Archivo**, **Preferencias** e **Ir a la línea**.

**Importante.** Modificar la aplicación puede invalidar su firma. Si macOS impide abrirla, vuelve al original sin desactivar las protecciones. Una actualización puede reemplazar el idioma.

El botón **Cancel** de **Ir a la línea** queda en inglés para que funcione en la versión 1.6.5. La [propuesta enviada a Acidanthera](https://github.com/acidanthera/MaciASL/pull/21) incluye el ajuste de código para poder mostrar **Cancelar**.

Para sugerir una mejora, indica la ventana, el texto actual y el texto propuesto. Evita adjuntar identificadores o datos personales.
