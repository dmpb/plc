# PLC

Programa de escritorio para llevar la administración de una congregación: personas, grupos, informes, reuniones, territorios y formularios. Funciona sin internet y guarda los datos **cifrados, solo en su equipo**.

**[Descargar la última versión](https://github.com/dmpb/plc/releases/latest)** para Mac o Windows.

![Pantalla de inicio con los asuntos pendientes y la próxima reunión](capturas/inicio.png)

> Las imágenes usan personas y teléfonos inventados.
>
> Este es un proyecto independiente. No es un producto oficial de ninguna organización ni está respaldado por ninguna.

## Contenido

- [Qué puede hacer](#qué-puede-hacer)
- [Qué equipo necesita](#qué-equipo-necesita)
- [Instalar](#instalar)
- [Primeros pasos](#primeros-pasos)
- [Importar personas desde Excel](#importar-personas-desde-excel)
- [Descargar el mapa de territorios](#descargar-el-mapa-de-territorios)
- [Trabajar con otros hermanos](#trabajar-con-otros-hermanos)
- [Actualizar](#actualizar)
- [Respaldos](#respaldos)
- [Privacidad y seguridad](#privacidad-y-seguridad)
- [Preguntas frecuentes](#preguntas-frecuentes)

## Qué puede hacer

| Sección | Para qué sirve |
|---|---|
| **Inicio** | Lo que falta hacer, ordenado por fecha límite, y la próxima reunión |
| **Personas** | Fichas, filtros, asignaciones que puede atender cada uno, disponibilidad y mudanzas |
| **Grupos y Responsabilidades** | Grupos de predicación, encargados y listas para imprimir |
| **Servicio del campo** | Informes del mes, asistencia, cierre y totales |
| **Territorios** | Trazos sobre un mapa real, asignaciones, avisos, tarjeta S-12, registro S-13 y plano general |
| **Predicación** | Salidas de cada semana, predicación pública, visitas a los grupos y campañas |
| **Vida y Ministerio** | Programa semanal a partir de la Guía en EPUB o escrito a mano, con avisos de choques |
| **Discursos** | Bosquejos, oradores, programa del fin de semana y discursos en otras congregaciones |
| **Sonido y Limpieza** | Turnos y avisos si alguien tiene dos tareas a la vez |
| **Calendario** | Visitas, asambleas y Conmemoración, que ajustan las reuniones de esa semana |
| **Formularios** | Rellena S-21, S-1, S-88 y S-89, y prepara el programa S-140 |

El programa propone primero a quien lleva más tiempo sin participar, pero **nunca asigna por su cuenta**.

Los formularios oficiales y la Guía no vienen incluidos: cada usuario elige sus propios archivos.

<details>
<summary>Ver más pantallas</summary>

**Personas**

![Lista de personas con filtros por estado, grupo y otros datos](capturas/personas.png)

**Vida y Ministerio**

![Programa de una semana de Vida y Ministerio con las partes asignadas](capturas/vida-y-ministerio.png)

**Territorios**

![Mapa con tres territorios de ejemplo y la ficha de uno](capturas/territorios.png)

</details>

## Qué equipo necesita

| Sistema | Requisito | Archivo que debe descargar |
|---|---|---|
| **Mac** | Procesador Apple (M1 o posterior). No funciona con Intel | El que termina en `mac-arm64.dmg` |
| **Windows** | Windows 10 u 11 de 64 bits | El que termina en `win-x64.exe` |

No hay versión para iPad, iPhone ni Android.

## Instalar

Descargue el archivo de su sistema desde la [última versión](https://github.com/dmpb/plc/releases/latest). El archivo `ultima.json` lo usa el propio programa; no hace falta descargarlo.

**En Mac**

1. Abra el archivo `.dmg` y arrastre el programa a **Aplicaciones**.
2. Ábralo. Si Mac no lo permite, vaya a **Ajustes del Sistema, Privacidad y seguridad**, baje hasta el aviso del programa y pulse **Abrir igualmente**.

**En Windows**

1. Abra el archivo `.exe`.
2. Si Windows avisa que no reconoce el programa, pulse **Más información** y luego **Ejecutar de todas formas**.
3. Siga los pasos hasta terminar.

Esos avisos aparecen porque el programa no tiene una firma comercial. Instálelo solo si lo descargó de esta página o se lo dio el responsable de su congregación.

## Primeros pasos

1. **Una sola persona** pulsa **Crear copia principal**. Es la que decide cuando hay diferencias.
2. Elija una contraseña larga. El programa le dará un **código de recuperación**: imprímalo o cópielo en papel.
3. En **Ajustes, Congregación**, complete el nombre y los horarios de reunión.
4. Traiga a las personas desde Excel o agréguelas una por una.
5. En **Ajustes, Respaldo y conservación**, pulse **Copiar a una memoria USB**.

> **Importante:** sin la contraseña ni el código de recuperación, nadie puede abrir los datos. No hay otra forma de recuperarlos.

## Importar personas desde Excel

1. Vaya a **Traer datos, Traer personas** y pulse **Descargar plantilla de Excel**.
2. Llene una fila por persona. Cada asignación de Vida y Ministerio es una columna.
3. Elija el archivo, revise el resumen y pulse **Importar personas**.

| En la columna de una asignación | Resultado |
|---|---|
| `Sí` o `X` | Queda aprobado para esa asignación |
| `No` | Se le quita, si la tenía |
| Vacío | No cambia nada |

También puede usar su propio archivo: el programa reconoce los encabezados habituales y le deja indicar qué es cada columna.

Si una persona **ya existe**, el programa le pregunta y actualiza su ficha en lugar de duplicarla. Los datos del archivo reemplazan a los anteriores; las celdas vacías no borran nada.

## Descargar el mapa de territorios

El mapa no viene en el instalador. Se descarga una vez y después funciona sin internet.

1. Entre en **Territorios**.
2. Elija todo el Perú o solo su departamento, que pesa mucho menos.
3. Pulse el botón de descarga, que dice qué mapa eligió.

Por ahora solo hay mapas del Perú. Los territorios que trace se guardan cifrados en su equipo y no se envían a ningún sitio.

## Trabajar con otros hermanos

No hay cuentas ni servidor. El responsable entrega un archivo cifrado y decide qué cambios acepta.

1. El responsable agrega al hermano en **Colaboradores** y elige qué puede ver o editar.
2. Guarda su archivo ahí mismo, y le da la contraseña **por otro medio**.
3. El hermano instala el programa, pulsa **Abrir archivo recibido** y trabaja en su copia. Si ya había creado una copia principal, abre el archivo en **Colaboradores, Abrir archivo recibido** y pulsa **Usar este archivo**.
4. Al terminar, entra en **Colaborador**, pulsa **Devolver mis cambios** y envía ese archivo.
5. El responsable revisa cada diferencia y le prepara una versión nueva. El hermano la abre en **Colaborador**, con **Abrir una versión nueva**.

## Actualizar

1. En **Ajustes, General**, pulse **Buscar actualizaciones**.
2. Si hay una versión nueva, pulse **Descargar**.
3. Pulse **Actualizar y reiniciar**. El programa hace un respaldo, se cierra y vuelve a abrirse ya actualizado.

Hasta la versión 1.4.0, el botón se llama **Respaldar, cerrar e instalar** y abre el instalador: siga los pasos y, en Mac, elija **Reemplazar**. Lo mismo ocurre si el equipo no permite reemplazar el programa solo.

Los datos se guardan aparte del programa y se conservan. Quienes comparten datos deben actualizar **todos a la vez**: una versión anterior no abre los archivos de la nueva. Antes, el responsable debe revisar los cambios que le hayan devuelto.

Desde la versión 1.12.0 el programa se llama **PLC**. La primera vez que entre, guarda un respaldo y adapta los datos; después ya no se abren con una versión anterior.

El botón existe desde la versión 1.2.0. Si tiene una anterior, descargue la nueva desde esta página.

## Respaldos

- El programa guarda un respaldo en el equipo al cerrar y antes de importar.
- Ese respaldo no sirve si el equipo se daña. **Copie los datos a una memoria USB a menudo.**
- Para usar los datos en otro equipo, instale el programa, pulse **Elegir respaldo** y busque la copia.
- Cada respaldo se abre con la contraseña que usaba en esa fecha.

## Privacidad y seguridad

- **Datos cifrados.** La base usa AES-256 y la clave se protege con su contraseña mediante Argon2id.
- **Sin conexión.** El programa bloquea su propio acceso a internet. Las únicas excepciones son las actualizaciones y el mapa de territorios, y solo cuando usted pulsa el botón.
- **Nada se envía.** No hay estadísticas de uso ni informes de errores. Al buscar actualizaciones o descargar el mapa, GitHub ve la dirección de internet del equipo, como cualquier sitio que visite. Si descarga el mapa de un departamento, también ve cuál pidió.
- **Descargas comprobadas.** El programa compara cada actualización con la huella SHA-256 publicada y la descarta si no coincide.
- **Límite del cifrado.** Protege si alguien roba o copia el archivo. No protege si el equipo tiene un virus o si alguien lo usa con el programa abierto.

Aquí solo se publican los instaladores, los mapas y esta documentación. No hay datos de ninguna congregación.

## Preguntas frecuentes

<details>
<summary><strong>Olvidé la contraseña</strong></summary>

En la pantalla de entrada, pulse **Olvidé la contraseña** y use el código de recuperación. También abre los respaldos.
</details>

<details>
<summary><strong>Se dañó mi equipo</strong></summary>

Instale el programa en otro, pulse **Elegir respaldo** y busque la copia de la memoria USB.
</details>

<details>
<summary><strong>Me equivoqué al guardar o al importar</strong></summary>

Pulse **Deshacer** en el aviso que aparece abajo. Si ya no está, recupere un respaldo.
</details>

<details>
<summary><strong>Alguien no aparece para una asignación</strong></summary>

Revise en su ficha si está aprobado para esa parte y si cumple el requisito.
</details>

<details>
<summary><strong>No acepta el formulario que elegí</strong></summary>

Tiene que ser el PDF oficial en español, con casillas para rellenar.
</details>

<details>
<summary><strong>Dice que no se pudo conectar al buscar actualizaciones</strong></summary>

Compruebe que el equipo tenga internet. Si sigue igual, descargue la versión nueva desde esta página.
</details>
