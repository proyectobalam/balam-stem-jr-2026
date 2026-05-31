# Balam STEM JR

Bienvenido a **STEM JR** del **Proyecto BALAM XII — Encuentro Nacional
de Robótica de Guatemala**.

Aquí vas a encontrar todos los programas y guías para tu robot con
**micro:bit**. Esta categoría usa **MicroBlocks** (programación con
bloques de colores) y la app **OctoStudio** para controlar el carrito
desde tu celular.

> Si estás empezando, abre primero la guía
> **[EMPIEZA-AQUI.md](EMPIEZA-AQUI.md)**. Te lleva paso a paso.

---

## ¿Qué necesitas?

- Una **micro:bit** (la tarjeta pequeñita con las luces).
- Un **cable USB** para conectarla a la computadora.
- Una **computadora** con un navegador (Chrome o Edge funcionan bien)
  para entrar a [microblocks.fun](https://microblocks.fun).
- Un **celular o tablet** con la app **OctoStudio** instalada
  *(solo si vas a manejar el carrito desde el teléfono)*.

---

## ¿Cómo descargo los archivos?

Hay **dos formas** de descargar las cosas de este repositorio. Si
nunca has usado GitHub, no te preocupes: no necesitas crear cuenta
ni instalar nada.

### Opción 1 — Descargar un solo archivo

1. Haz clic en el archivo que quieres (por ejemplo
   `programas/microblocks/libreria-jr1.ubl`).
2. Verás un botón que dice **Download raw file** (una flechita
   apuntando hacia abajo). Haz clic ahí.
3. El archivo se guardará en la carpeta **Descargas** de tu
   computadora.

### Opción 2 — Descargar TODO el repositorio

1. Regresa a la página principal del repo.
2. Busca el botón verde que dice **`< > Code`** (arriba a la derecha).
3. Haz clic y luego elige **Download ZIP**.
4. Se descargará un archivo `.zip`. Haz doble clic para descomprimirlo
   y listo, tienes todos los archivos en una carpeta.

---

## ¿Cómo empiezo?

1. Conecta tu **micro:bit** a la computadora con el cable USB.
2. Si es la primera vez, **carga el firmware de reseteo**:
   - Descarga `programas/hex/microbit-restablecer-firmware.hex`.
   - Arrástralo a la micro:bit (aparece como una memoria USB llamada
     **MICROBIT**). Esto borra el programa viejo para que la
     micro:bit pueda conectarse a microblocks.fun sin problemas.
3. Abre [microblocks.fun](https://microblocks.fun) en tu navegador.
4. Haz clic en el ícono de **USB** (arriba a la izquierda) y elige tu
   micro:bit. Cuando se conecte, el ícono se pone verde.
5. Carga la librería **LibreríaJR1**:
   - En el panel de la izquierda, haz clic en **`+ Add Library`**.
   - Selecciona el archivo `programas/microblocks/libreria-jr1.ubl`
     que descargaste.
   - Verás aparecer los bloques de movimiento del carrito (Adelante,
     Atrás, Derecha, etc.).

---

## Verifica tus motores

Antes de competir tienes que estar seguro de que tu carrito se mueve
para el lado correcto. Sigue la guía
**[verifica-motores-elige-libreria.md](guias/verifica-motores-elige-libreria.md)**
(también está el PDF original en la misma carpeta).

Resumen rapidito:

1. Entra a **microblocks.fun** y conecta tu micro:bit.
2. Agrega la librería **LibreríaJR1** con `+ Add Library`.
3. Busca el bloque **`testing`** y conéctalo a:
   `when button A pressed → wait 500 millisecs → testing`.
4. Desconecta el cable, pon el carrito en el suelo y presiona el
   botón **A** de la micro:bit.
5. Mira hacia dónde va:
   - **Hacia adelante**: ¡todo bien! Sigues con **LibreríaJR1**.
   - **Hacia atrás**: tus motores están al revés. Cambia a
     **LibreríaJR2**.

---

## ¿Qué es cada archivo?

| Archivo | ¿Para qué sirve? |
|---|---|
| [`programas/microblocks/libreria-jr1.ubl`](programas/microblocks/libreria-jr1.ubl) | Librería **base**: contiene todos los bloques para manejar el vehículo. **Es la que se usa por defecto.** Se elige según la posición de los motores. |
| [`programas/microblocks/libreria-jr2.ubp`](programas/microblocks/libreria-jr2.ubp) | Librería **secundaria**: mismos bloques para programar el carrito, **se usa cuando los motores están invertidos**. Se elige según la posición de los motores. (Ver nota abajo.) |
| [`programas/octostudio/conectar-app-octostudio.ubp`](programas/octostudio/conectar-app-octostudio.ubp) | Programa en bloques ya creado para **conectar el control del vehículo a la app OctoStudio**. |
| [`programas/octostudio/control-balam-jr.octostudio`](programas/octostudio/control-balam-jr.octostudio) | Instalador del **control del vehículo** para la app OctoStudio. |
| [`programas/hex/microbit-restablecer-firmware.hex`](programas/hex/microbit-restablecer-firmware.hex) | Firmware que **borra el programa cargado** en la micro:bit para que puedas conectarla a microblocks.fun. |
| [`guias/verifica-motores-elige-libreria.pdf`](guias/verifica-motores-elige-libreria.pdf) | Guía original (PDF) para escoger la librería correcta. |
| [`guias/verifica-motores-elige-libreria.md`](guias/verifica-motores-elige-libreria.md) | La misma guía, en formato markdown (se ve directo en GitHub). |

> **Nota sobre LibreríaJR2:** este archivo está guardado como
> proyecto de MicroBlocks (`.ubp`), no como librería (`.ubl`). Eso
> significa que **no se carga con `+ Add Library`**; se abre
> directamente con el botón **Open** de MicroBlocks (carpetita arriba
> a la izquierda), eligiendo *"Open from computer"* y seleccionando
> `libreria-jr2.ubp`. Adentro encontrarás los mismos bloques que en
> JR1 listos para usar.

---

## Videos del curso

Encuentra el índice completo del curso de la **Fase Aprende** para
STEM JR en **[videos/README.md](videos/README.md)**: son 6 videos
cortitos que te explican toda la electrónica del robot.

---

## Ayuda y problemas comunes

| Problema | Qué hacer |
|---|---|
| microblocks.fun no detecta mi micro:bit. | Asegúrate de usar **Chrome** o **Edge** (Safari y Firefox no soportan WebUSB). Revisa el cable USB. Si sigue sin verla, vuelve a flashear `microbit-restablecer-firmware.hex`. |
| Aparece **"Couldn't read from board"**. | Desconecta y reconecta el cable USB; vuelve a hacer clic en el ícono de USB de microblocks.fun. |
| El bloque `testing` no aparece. | Revisa que hayas cargado la librería **LibreríaJR1** con `+ Add Library`. |
| El carrito va al revés. | ¡Es normal! Sigue la guía **Verifica tus motores** para cambiar a LibreríaJR2. |
| OctoStudio no encuentra la micro:bit. | Verifica que el Bluetooth del celular esté encendido y que tengas cargado `conectar-app-octostudio.ubp` en la micro:bit. |

¿Algo no está aquí? Pregúntale a tu mentor o al staff de BALAM.

---

**Proyecto BALAM XII** — Universidad Galileo + Grupo Intelecto
Gran Final: **18 y 19 de junio de 2026**, Guatemala.
