# En el escenario con SliDesk: vista del ponente, temporizadores y público conectado

*Serie SliDesk, episodio 5 de 6. Anterior: [Git y CI](04-git-y-ci.md). Siguiente: [migrar y adoptar en equipo](06-migrar-y-adoptar-en-equipo.md).*

Una herramienta de diapositivas se juzga el día D, delante de una sala, cuando quedan cinco minutos y diez diapositivas. Esto es lo que SliDesk ofrece en ese momento.

## La vista del ponente, en tu móvil

```sh
slidesk mi-charla -n
```

El terminal muestra la dirección de la vista del ponente y un código QR. Escanéalo con un móvil conectado a la misma red: tendrás en la mano la diapositiva actual, la siguiente, tus notas y el cronómetro, y controlarás la charla desde ahí.

El enlace contiene un token que da el control de la charla. No proyectes ese código QR: es solo para ti.

## Temporizadores que te avisan

Hay dos anotaciones que se colocan en la diapositiva, fuera de las notas:

```markdown
## Demo

//@ [] 02:00

//@ < 15:00

/*
Abrir el terminal antes de hablar.
*/
```

- `//@ [] 02:00` concede dos minutos a esta diapositiva. Pasado ese tiempo, el temporizador se pone rojo.
- `//@ < 15:00` es un punto de control: si llegas después de quince minutos, el reloj se pone rojo.

Con tres o cuatro puntos de control, sabes a mitad de charla si tienes que acelerar, en vez de descubrirlo al final.

## El público sigue desde su pantalla

Mientras presentas, la charla se sirve en directo. Cualquiera que abra su dirección sigue tus diapositivas en su propio dispositivo.

Desde el fondo de la sala se puede hacer zoom. Los enlaces funcionan, y el código se copia en lugar de fotografiarse. Cada cual puede volver atrás para ver de nuevo una diapositiva, y tu siguiente cambio le trae de vuelta contigo. Nadie más que tú puede hacer avanzar la charla.

**En la sala**, basta con estar en la misma red y abrir la dirección que muestra el terminal. Algunas redes wifi de conferencias impiden que los dispositivos se comuniquen entre sí: pruébalo antes.

**A distancia**, o si la red no se presta a ello, aloja la charla en slidesk.link durante 72 horas:

```sh
slidesk link login
slidesk link host mi-charla
```

El comando da una dirección para compartir con el público y dos que debes guardarte: la de presentar y la de la vista del ponente.

## Un código QR para la sala

Para compartir la dirección pública, muéstrala en tu primera diapositiva:

```sh
slidesk plugin install @gouz/qrcode
```

```markdown
## Sigue la charla

<div class="sd-qrcode" data-url="https://tu-direccion-publica" style="width: 300px"></div>
```

## Teclas útiles

| Tecla | Efecto |
| --- | --- |
| `→`, `Espacio`, `Av Pág` | diapositiva siguiente |
| `←`, `Re Pág` | diapositiva anterior |
| `b` | pantalla en negro, para recuperar la atención |
| `o` | vista general, para encontrar una diapositiva durante las preguntas |
| `f` | pantalla completa |

## Y desde un terminal

```sh
slidesk mi-charla -t
telnet localhost 2323
```

Tus diapositivas en modo texto, en un terminal. ¿Es imprescindible? No. ¿Triunfa en un meetup? Sí.

## La lista antes de subir

1. Ensayar una vez con el wifi apagado.
2. Probar la vista del ponente en el móvil, con la red de la sala.
3. Llevar un PDF en una memoria USB: `slidesk export mi-charla`.

Último episodio: [recuperar tus presentaciones y convencer a tu equipo](06-migrar-y-adoptar-en-equipo.md).
