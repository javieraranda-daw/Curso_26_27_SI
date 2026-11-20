# SI · UT2 — Ficha de taller: montaje y revisión de un ordenador

## 1. Orden de trabajo

**Fecha:** 16/11/2026  **Puesto:** no especificado  **Equipo / etiqueta:** no especificado

**Integrantes del grupo (2 o 3):**

1. Nombre y apellidos: Saúl Ovalles
2. Nombre y apellidos: Javier Aranda
3. Nombre y apellidos (si procede): —

> **Equipo A:** ordenador de prácticas utilizado para el montaje o la revisión. Puede estar averiado; no se exige que arranque.
>
> **Equipo B:** vuestro propio ordenador funcional. Se utiliza a partir del apartado 9 para analizar el arranque y el hardware desde Linux.

## 2. Recepción e inspección visual · Equipo A

**Trabajo previsto:**

- [x] Desmontaje y montaje
- [ ] Revisión / diagnóstico
- [ ] Otro: —

**Estado al recibirlo:**

- [x] Completo
- [ ] Faltan piezas
- [ ] Sucio
- [ ] Daños visibles

**Síntomas conocidos, piezas ausentes o daños observados:**

No vimos daños ni piezas que faltaran. Es un ordenador de sobremesa compacto con la bandeja del disco que se levanta con una palanca.

![Estado inicial del equipo de prácticas en el puesto de taller](img/WhatsApp%20Image%202026-11-20%20at%2018.37.54.jpeg)

## 3. Seguridad y preparación · Equipo A

- [x] Equipo desconectado de la corriente y de los periféricos.
- [x] Botón de encendido pulsado tras desconectar.
- [x] Superficie despejada y piezas organizadas.
- [x] Estado inicial y conexiones fotografiados.

**Herramientas utilizadas:** Destornillador de estrella

![Destornillador de estrella con tornillo junto a la parte trasera del equipo](img/WhatsApp%20Image%202026-11-20%20at%2018.37.54%20(1).jpeg)

**No abráis la fuente ni forcéis piezas.** Ante daños o baterías, avisad al profesor.

## 4. Componentes identificados · Equipo A

Anotad lo que podáis verificar. Si no se distingue, escribid «no identificado».

| Componente | Marca / modelo | Dato observado |
|---|---|---|
| Placa base | Gigabyte GA-B85M-DS3H (rev. 3.0) | Micro-ATX, LGA1150, DDR3, UEFI DualBIOS |
| Procesador | Intel Celeron G1840 | 2,80 GHz, socket LGA1150 |
| RAM | Crucial CT25664BA160B | 1 módulo de 2 GB DDR3, 240 pines |
| Almacenamiento | Western Digital WD5000AAKX (WD Blue) | Disco duro 500 GB, SATA, 16 MB caché |
| Fuente | Modelo IP-S300EF7-2 H (marca no identif.) | 300 W |
| Disipador / ventilador | Intel E97379-001 (de serie) | Ventilador 12 V 0,17 A, en CPU_FAN |
| Tarjetas / otros | Tarjeta wifi PCIe x1 (marca no identif.) | 300 Mbps, 2 conectores de antena |

![Detalle del procesador Intel Celeron G1840 en el socket LGA1150](img/WhatsApp%20Image%202026-11-20%20at%2018.38.00.jpeg)

![Módulo de memoria RAM Crucial DDR3 de 2 GB y etiqueta de la fuente de alimentación](img/WhatsApp%20Image%202026-11-20%20at%2018.37.58.jpeg)

## 5. Conexiones y observaciones · Equipo A

Identificad y marcad las conexiones presentes y comprobadas:

- [x] Alimentación de la placa
- [x] Alimentación de la CPU
- [x] Ventilador de la CPU
- [x] Datos de almacenamiento
- [x] Alimentación del disco
- [x] Panel frontal

**¿Hay algún cable suelto, conector dañado o conexión que no sepáis identificar?**

No vimos conectores dañados ni cables sueltos. Lo que más nos costó fue saber dónde iba cada cable del panel frontal y volver a dejarlos igual que estaban.

**Fotografías de referencia (nombre de archivo o ubicación):**

Carpeta `UT2/img` del repositorio: `01-apertura`, `02-estado-inicial`, `03-sin-bandeja-discos`, `04-desconexion-cables`, `05-cpu-sin-disipador`, `06-piezas-desmontadas`, `07-modulo-ram`, `08-placa-montada-ram-y-tarjeta`, `09-montaje-final` (`.jpg`).

![Cableado de alimentación y panel frontal durante el proceso de desconexión](img/WhatsApp%20Image%202026-11-20%20at%2018.37.56%20(2).jpeg)

No retiréis la CPU ni el disipador sin indicación del profesor. Si se retira el disipador, consultad sobre limpieza y pasta térmica antes de volver a instalarlo.

## 6. Registro del trabajo · Equipo A

Registrad únicamente lo que hayáis hecho; marcad **N/P** si no procede.

| Operación | Hecho | N/P | Foto / observaciones |
|---|:---:|:---:|---|
| Apertura y fotos iniciales | ☑ | ☐ | Fotos 01 y 02 (`img/WhatsApp Image 2026-11-20 at 18.37.55.jpeg`) |
| Desconexión y organización de cables | ☑ | ☐ | Foto 04 (`img/WhatsApp Image 2026-11-20 at 18.37.56 (2).jpeg`) |
| Desmontaje / montaje de memoria | ☑ | ☐ | Fotos 07 y 08 (`img/WhatsApp Image 2026-11-20 at 18.37.58.jpeg`) |
| Revisión / montaje de almacenamiento | ☑ | ☐ | Foto 03 (`img/WhatsApp Image 2026-11-20 at 18.37.56 (1).jpeg`) |
| CPU y disipador, si se autoriza | ☑ | ☐ | Foto 05 (`img/WhatsApp Image 2026-11-20 at 18.38.00.jpeg`) |
| Tarjetas de expansión | ☑ | ☐ | Fotos 06 y 08 (`img/WhatsApp Image 2026-11-20 at 18.38.00 (1).jpeg`) |
| Reconexión y orden de cables | ☑ | ☐ | Foto 09 (`img/WhatsApp Image 2026-11-20 at 18.37.55 (1).jpeg`) |
| Cierre y limpieza del puesto | ☑ | ☐ | Puesto recogido y piezas organizadas |

![Vista general del despiece completo y piezas organizadas sobre la mesa](img/WhatsApp%20Image%202026-11-20%20at%2018.38.00%20(1).jpeg)

![Placa base con el módulo de RAM y el disipador Intel instalados](img/WhatsApp%20Image%202026-11-20%20at%2018.37.58%20(2).jpeg)

## 7. Incidencia o reparación · Equipo A

**Problema encontrado / hipótesis** (si no hay, indicadlo):

No hubo ningún problema, todo encajó bien y no faltaba ninguna pieza.

**Acción realizada y resultado observado:**

Desmontamos y volvimos a montar todo el equipo (bandeja del disco, cables, RAM, tarjeta wifi, disipador y placa). Al final todas las piezas quedaron sujetas y conectadas igual que al principio.

## 8. Comprobación final · Equipo A

- [x] Piezas sujetas.
- [x] RAM encajada.
- [x] Cables revisados.
- [x] Sin tornillos sueltos.
- [x] Ventilador de CPU conectado.
- [x] Puesto recogido.

**¿Encendido autorizado?** [ ] Sí  [x] No

**Resultado / motivo:** No lo encendimos en el taller. La práctica era desmontarlo y volver a montarlo.

![Equipo completamente remontado y cableado ordenado](img/WhatsApp%20Image%202026-11-20%20at%2018.37.55%20(1).jpeg)

Una observación no demuestra por sí sola la causa de una avería.

---

## 9. Identificación y arranque · Equipo B

Utilizad vuestro propio ordenador funcional para los siguientes apartados.

**Equipo:** [x] Portátil  [ ] Sobremesa  [ ] Otro: —

**Linux:** [ ] Instalado directamente  [x] Máquina virtual

**Sistema operativo y versión:** Ubuntu 26.04.1 LTS (en WSL)

**Si es virtual: sistema anfitrión y programa de virtualización:** Windows 11 como anfitrión, WSL 2

**¿Arranca con normalidad? ¿Qué observáis desde el encendido hasta el inicio?**

Sí, arranca normal. Al encender sale el logo de HP, luego carga Windows y llega a la pantalla de inicio de sesión sin errores. Después abro Ubuntu desde WSL y también inicia bien.

**¿Qué es el POST y en qué se diferencia de la UEFI y del sistema operativo?**

El POST es la prueba que hace el ordenador al encenderse para ver que el hardware básico (RAM, CPU, teclado...) funciona. La UEFI es el firmware de la placa que hace ese POST y luego busca el disco para arrancar. El sistema operativo (Windows/Linux) es lo que se carga después.

**¿Habéis accedido a la UEFI o consultado información de ella? ¿Qué dato habéis visto?**

No, nunca he entrado en la UEFI. En los HP se entra pulsando F10 al encender, pero no lo he probado ni he cambiado nada.

No cambiéis ajustes de UEFI sin indicación del profesor. Si no podéis acceder, indicadlo.

## 10. Linux: procesador · `lscpu`

Ejecutad `lscpu`. Adjuntad la salida revisada o indicad si el comando falla.

**Modelo / CPU presentada a Linux:** AMD Ryzen AI 7 350 w/ Radeon 860M

**Arquitectura:** x86_64  **CPU lógicas visibles:** 16 (8 núcleos x 2 hilos)

**¿Qué diferencia hay entre núcleo e hilo? ¿Qué podéis concluir de la salida?**

Un núcleo es una parte física del procesador que ejecuta instrucciones, y un hilo es cada tarea que puede llevar un núcleo a la vez. En mi salida pone 8 núcleos por socket y 2 hilos por núcleo, por eso Linux ve 16 CPU. También sale Hypervisor vendor: Microsoft, o sea que es una VM (WSL).

## 11. Linux: memoria · `free -h`

Adjuntad las salidas de los comandos. Si alguno falla o no está disponible, anotadlo. Antes de entregarlas, ocultad usuarios, nombres de equipo, números de serie y UUID. En una máquina virtual pueden mostrarse recursos virtuales, no el hardware físico completo.

**Memoria total:** 15 Gi  **Memoria disponible:** 14 Gi (libre: 13 Gi)

**¿Qué significa «disponible» y por qué puede diferir de «libre»?**

«Libre» es la RAM que no se usa para nada (13 Gi) y «disponible» es la que se puede usar para abrir programas nuevos, contando la caché (buff/cache) que Linux suelta si hace falta. Por eso la disponible (14 Gi) sale más alta. Los 15 Gi son la memoria que Windows le da a WSL, no tiene por qué ser toda la del portátil.

## 12. Linux: almacenamiento · `lsblk`

**Disco identificado:** `sdd`, 1 TB (es el disco virtual de WSL, no el SSD real del portátil)

**Partición y punto de montaje, si aparecen:** No salen particiones, `sdd` está montado en `/`

**Explicad la diferencia entre disco, partición y punto de montaje:**

El disco es el dispositivo físico donde se guardan los datos. Una partición es una parte en la que se divide el disco. El punto de montaje es la carpeta de Linux desde la que se accede a esa partición (por ejemplo `/`).

## 13. Linux: dispositivos · `lspci` y `lsusb`

**Dispositivo 1 y función:** `3D controller: Microsoft Basic Render Driver` → gráfica virtual que da Windows

**Dispositivo 2 y función:** `Virtio 1.0 file system (Red Hat)` → para compartir archivos con Windows

**¿Por qué podría no aparecer un componente físico o mostrarse de otra forma en una máquina virtual?**

Porque en una máquina virtual como WSL, Linux no ve el hardware real, ve lo que le da Windows. A mí `lspci` solo saca dispositivos virtuales (Microsoft y Virtio), `lsusb` no muestra nada y el disco sale como `sdd` de 1 TB, que es un disco virtual.

## 14. Duda técnica y uso crítico de IA

Podéis usar una IA de Internet. No compartáis datos personales ni información privada del centro. Sin acceso a IA, resolved la duda con una fuente técnica.

**Herramienta utilizada y fecha:** Claude (IA), 20/11/2026

**Pregunta planteada:**

¿Qué diferencia hay entre la memoria libre y la memoria disponible que sale en `free -h`?

**Respuesta resumida y afirmación concreta que decidisteis comprobar:**

Me dijo que «libre» es la RAM que no se está usando para nada y que «disponible» es la que se puede usar para programas nuevos, contando también la caché que Linux libera si hace falta. Decidí comprobar si en mi equipo la disponible sale más alta que la libre.

**Fuente técnica o prueba utilizada y resultado:** confirmada / corregida / no verificada.

Lo comprobé con el manual (`man free`) y con mi salida de `free -h`: libre 13 Gi y disponible 14 Gi, la disponible es mayor. Resultado: **confirmada**.

## 15. Valoración y entrega

**¿Qué paso fue más difícil y cómo lo resolvisteis?**

Lo más difícil fue volver a montarlo todo y que quedara igual que antes, y los cables, conectarlos con cuidado para no dañar ningún contacto. Lo resolvimos yendo despacio y mirando bien dónde iba cada cosa.

**¿Qué relación existe entre el montaje y la información de Linux? Recordad que son equipos distintos.**

En el taller vimos las piezas físicas (placa, RAM, disco, CPU) de un equipo del instituto, y con los comandos de Linux vemos esas mismas piezas en mi portátil pero desde el sistema, aunque como uso WSL algunos datos salen virtualizados.

**¿Qué haríais de otra manera en un próximo montaje?**

Comprobar mejor que cada conector queda bien encajado hasta el fondo antes de cerrar, pero sin forzarlo.

Antes de entregar:

- [x] Ficha completa.
- [x] Fotos identificadas.
- [x] Salidas de Linux revisadas.
