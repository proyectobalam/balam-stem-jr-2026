# Verifica tus motores y elige la librería correcta

*Reto STEM JR — Proyecto BALAM*

Vamos a comprobar que tus motores funcionen correctamente. Usaremos
el bloque **`Test`** (`testing`) para hacer una verificación completa.

> Esta es la versión en texto de la guía. La versión original con
> imágenes está en
> [`verifica-motores-elige-libreria.pdf`](verifica-motores-elige-libreria.pdf).

---

## ¿Para qué sirve el bloque Test?

El bloque **Test** realiza una verificación completa de los motores y
hace que el carrito **se mueva hacia adelante al inicio**. Esa
información es la que vamos a usar para decidir cuál librería elegir.

---

## Paso 1 — Entra a microblocks.fun

Conecta la micro:bit de tu vehículo a
[microblocks.fun](https://microblocks.fun) usando el cable USB.

Recuerda usar **Chrome** o **Edge** (Safari y Firefox no funcionan).
Cuando el ícono de USB se ponga verde, ya estás conectado.

---

## Paso 2 — Abre la librería "LibreríaJR1"

En el panel de la izquierda, haz clic en **`+ Add Library`** y
selecciona el archivo `libreria-jr1.ubl`. Aparecerá una nueva
categoría de bloques con todas las funciones del carrito.

---

## Paso 3 — Busca el bloque "Test"

Dentro de los bloques de LibreríaJR1 vas a encontrar uno llamado
**`testing`**. Arrástralo al área de programación y conéctalo de la
siguiente manera:

```
when button (A) pressed
wait (500) millisecs
testing
```

(Es decir: empieza con el evento "cuando se presione el botón A",
agrega una pequeña espera de medio segundo y luego ejecuta `testing`.)

---

## Paso 4 — Ejecuta el programa y observa

1. **Desconecta** la micro:bit del cable USB.
2. Colócala en el suelo, montada en el carrito.
3. Da clic en el botón **A** de la micro:bit.

Mira qué hace el carrito al inicio del movimiento:

### Si el carrito va HACIA ADELANTE al inicio

¡Todo bien! Sigue usando **LibreríaJR1**.

### Si el carrito va HACIA ATRÁS al inicio

Tus motores están invertidos. **Cambia a LibreríaJR2**:

1. En microblocks.fun, haz clic en el ícono de carpeta (Open) arriba
   a la izquierda.
2. Elige **"Open from computer"**.
3. Selecciona `libreria-jr2.ubp`.
4. Vuelve a hacer la prueba: ahora el carrito debería ir hacia
   adelante al presionar A.

> Si después de cambiar a LibreríaJR2 el carrito sigue sin moverse
> bien, avísale a tu mentor o al staff de BALAM.
