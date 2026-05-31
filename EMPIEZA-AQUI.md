# Empieza aquí — STEM JR

Esta es la guía rápida para preparar tu robot **STEM JR** desde cero.
Sigue los pasos en orden. Cualquier duda, pídele ayuda a tu mentor.

> **Antes de empezar**, descarga todo el repositorio:
> botón verde **`< > Code`** → **Download ZIP** y descomprime.

---

## Paso 1 — Restablece tu micro:bit

Antes de poder usar microblocks.fun, hay que borrar el programa que
trae cargado tu micro:bit.

1. Conecta la micro:bit a la computadora con el cable USB.
2. Espera unos segundos: aparecerá como una memoria USB llamada
   **MICROBIT**.
3. Abre la carpeta `programas/hex/` y **arrastra** el archivo
   `microbit-restablecer-firmware.hex` adentro de la unidad MICROBIT.
4. La luz amarilla de la micro:bit parpadea unos segundos. Cuando
   pare, ya está lista.

---

## Paso 2 — Entra a microblocks.fun y conéctate

1. Abre [https://microblocks.fun](https://microblocks.fun) en
   **Chrome** o **Edge** (Safari y Firefox no funcionan para esto).
2. Haz clic en **"Run MicroBlocks"** para entrar al editor.
3. Arriba a la izquierda hay un ícono de **USB**. Haz clic.
4. Aparece una ventanita: selecciona tu **micro:bit** y presiona
   **Connect**.
5. El ícono se pone verde. ¡Ya estás conectado!

---

## Paso 3 — Carga la librería LibreríaJR1

LibreríaJR1 contiene todos los bloques para mover tu carrito.

1. En el panel izquierdo busca **`+ Add Library`** (al fondo).
2. Elige **"Add from file"**.
3. Busca y abre `programas/microblocks/libreria-jr1.ubl`.
4. Verás aparecer una nueva sección con bloques de colores:
   Adelante, Atrás, Derecha, Giro 90 izquierda, testing, etc.

---

## Paso 4 — Verifica que los motores estén bien

1. Del panel izquierdo, arrastra al área blanca el bloque
   **`when button A pressed`** (botón A).
2. Debajo, conecta **`wait 500 millisecs`**.
3. Debajo, conecta el bloque **`testing`** de LibreríaJR1.
4. Desconecta el cable USB.
5. Pon el carrito **en el suelo** y presiona el botón **A** de la
   micro:bit.
6. Observa:
   - Si el carrito arranca **hacia adelante**, ¡perfecto! Sigues con
     LibreríaJR1.
   - Si arranca **hacia atrás**, tus motores están al revés. Ve al
     **Paso 4b**.

### Paso 4b — Si los motores están al revés

1. Vuelve a microblocks.fun.
2. Haz clic en el ícono de **carpeta** (Open) arriba a la izquierda.
3. Elige **"Open from computer"**.
4. Selecciona `programas/microblocks/libreria-jr2.ubp`.
5. Se abrirá un proyecto con los mismos bloques de JR1, pero con los
   nombres ya cambiados para que coincidan con tu carrito.
6. Vuelve a hacer la prueba del Paso 4.

> La guía completa con dibujos está en
> [`guias/verifica-motores-elige-libreria.pdf`](guias/verifica-motores-elige-libreria.pdf)
> o en la versión markdown
> [`guias/verifica-motores-elige-libreria.md`](guias/verifica-motores-elige-libreria.md).

---

## Paso 5 — Maneja el carrito desde tu celular (OctoStudio)

Solo si quieres controlar el carrito con tu teléfono.

1. Instala la app **OctoStudio** en tu celular o tablet (App Store
   o Google Play).
2. Abre el archivo `programas/octostudio/control-balam-jr.octostudio`
   desde tu celular. La app lo instala automáticamente como un
   proyecto nuevo.
3. En la computadora, en microblocks.fun, abre
   `programas/octostudio/conectar-app-octostudio.ubp` con el botón
   **Open**.
4. Carga ese programa a la micro:bit (botón de "play" en el editor).
5. Activa el **Bluetooth** del celular.
6. Abre el proyecto **Control Balam JR** en OctoStudio y empieza a
   manejar.

---

## ¡Ya estás listo!

Si algo no funciona, revisa la sección **Ayuda y problemas comunes**
del [README.md](README.md) principal. Mucho éxito en BALAM.
