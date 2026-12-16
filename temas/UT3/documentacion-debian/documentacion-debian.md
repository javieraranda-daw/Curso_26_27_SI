# Instalación de Debian 13: con y sin entorno gráfico



---

## Instalación 1: Debian con entorno gráfico

### 1. Menú de arranque

Al encender la máquina aparece el menú del instalador de Debian 13. Desde aquí se empieza la instalación.

![Menú de arranque del instalador](imagenes/instalacion-1/01-menu-arranque.png)

### 2. Elegir el idioma

Se elige el idioma que se usará durante la instalación y también en el sistema. En este caso se escogió Español.

![Selección de idioma](imagenes/instalacion-1/02-idioma.png)

### 3. Poner nombre a la máquina

Se escribe el nombre con el que se reconocerá este ordenador en la red. Aquí puse "debianJavi".

![Nombre de la máquina](imagenes/instalacion-1/03-nombre-maquina.png)

### 4. Crear las contraseñas

Se crea la contraseña del superusuario (root), que es la cuenta que puede hacer cualquier cambio en el sistema. Al escribirla no se ven las letras, solo asteriscos, pero despues me di cuenta que se deja vacia entonces lo borre

![Contraseña del superusuario](imagenes/instalacion-1/04-usuarios-contrasenas.png)

### 5. Preparar el disco (particionado)

Se divide el disco en partes para guardar el sistema. El instalador muestra un resumen: una parte grande para los archivos del sistema y otra pequeña de apoyo (intercambio).

![Resumen del particionado](imagenes/instalacion-1/05-particionado.png)

### 6. Elegir qué programas instalar

Aquí se marca "Entorno de escritorio Debian" y "GNOME". Gracias a esto, el ordenador tendrá ventanas, menús e iconos al arrancar.

![Selección de programas con GNOME](imagenes/instalacion-1/06-seleccion-programas.png)

### 7. Instalar el programa de arranque (GRUB)

GRUB es el programa que enciende el sistema cuando arranca el ordenador. Se instala en el disco principal (/dev/sda) para que Debian pueda iniciarse.

![Instalación de GRUB](imagenes/instalacion-1/07-grub.png)

---

## Instalación 2: Debian sin entorno gráfico

### 1. Configurar la red

El instalador encuentra varias conexiones de red y pide elegir la principal. Se escoge una de la lista para que el ordenador tenga internet durante la instalación.

![Elegir la conexión de red](imagenes/instalacion-2/01-red.png)

### 2. Crear la contraseña del usuario

Se crea una contraseña para el usuario normal, el que se usará en el día a día. Hay que escribirla dos veces para comprobar que está bien.

![Contraseña del usuario](imagenes/instalacion-2/02-usuarios-contrasenas.png)

### 3. Elegir cómo preparar el disco

Esta vez no se deja que el instalador decida solo. Se elige la opción "Manual" para crear las partes del disco una por una.

![Método de particionado manual](imagenes/instalacion-2/03-metodo-particionado.png)

### 4. Crear la parte de arranque

Se crea una pequeña parte del disco que sirve para arrancar el ordenador. Se indica que se usará en la ruta /boot/efi.

![Partición de arranque](imagenes/instalacion-2/04-particion-arranque.png)

### 5. Comprobar el resultado del disco

Se revisa que el disco quede con tres partes: la de arranque, una de intercambio y una grande para el sistema. Si todo está bien, se guardan los cambios.

![Resumen de las particiones](imagenes/instalacion-2/05-resumen-particiones.png)

### 6. Elegir qué programas instalar

Aquí no se marca ningún escritorio. Solo se dejan el servidor web, el servidor SSH (para conectarse desde otro ordenador) y las utilidades básicas del sistema.

![Selección de programas sin escritorio](imagenes/instalacion-2/06-seleccion-programas.png)

### 7. Primer arranque

Al terminar y reiniciar, solo aparece una pantalla negra con la palabra "login". Es normal: no hay ventanas, así que se escribe el usuario y la contraseña para entrar.

![Pantalla de inicio de sesión en modo texto](imagenes/instalacion-2/07-primer-arranque.png)

---


