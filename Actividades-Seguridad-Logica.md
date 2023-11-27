Actividad 2.- Configuración de Contraseñas Seguras en Windows y Linux Realiza en Windows Server y el Ubuntu Server la configuración básica para el establecimiento de las directivas de complejidad de las contraseñas que se van a utilizar.

Windows:

Iniciamos el administrador del servidor:

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/ade62a49-5afd-4f29-8922-bb0f40842cbb)

En directivas de seguridad local:

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/5dabaf86-ba63-4405-abd5-b2580f7f9888)

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/3bb83fb7-a01e-4fae-a0cf-8acd60c0f6a0)

En Directivas de cuenta:

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/aab03b82-fb34-4b37-863f-9ee3fa2db038)

En directiva de contraseñas:

Habilitamos los requisitos de complejidad

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/78e433ef-383b-47f8-80b3-8d60507c95e3)

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/eeafc7fc-4e4f-4dd6-8562-2e291a2fb7e4)

A parte podemos aplicar otras directivas como longitud mínima, vigencia máxima y mínima, exigir historial de contraseñas y/o almacenar contraseñas con cifrado reversible.

Ubuntu Server:

Actualizamos y upgradeamos e instalamos el paquete libpam-cracklib:

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/259f371a-33ad-42cf-9fe8-3263fcc74bc5)

Nos movemos al directorio /etc/pam.d 

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/5a5da91a-d8ed-4013-ae9c-a5d91a456e95)

Vamos a editar el archivo common-password

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/90c44d29-8172-45a7-a516-b34e37b436be)

La línea password requisite es que la que debemos cambiar para establecer las directivas de complejidad en Ubuntu server.

Reiniciamos el servicio

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/d4caf1ef-3dbc-4058-a4be-dfaafc8e84ae)

Actividad 3- Ataques contra contraseñas en Sistemas Windows – FICHERO SAM - El objetivo de la práctica es obtener las contraseñas de los usuarios del siguiente fichero hash y que puedes descargar dentro de los recursos de la unidad.

Nos descargamos de la pagina oficial el software rainbowcrack-1.8-win64.

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/fa112c0e-c63e-4846-900c-c27b82e3a684)

Generamos las tablas rainbow:

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/f10b87cb-6a51-405d-9117-3deafe2d76ef)

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/2e179cf6-17a9-44ff-aede-ef52e0c9f284)


Actividad 5.- Ataques contra contraseñas en Sistemas Linux Utiliza BackTrack y John The Ripper para descrubir las contraseñas encriptadas de un equipo Ubuntu.

Ejecutamos el comando jhon para crackear las contraseñas del fichero /etc/shadows donde están las contraseñas de los usuarios

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/f8b95bff-25d7-4d00-92cb-8d0a5c0f28cf)

Actividad 6.- Realiza un listado de Congeladores este tipo de herramientas y analiza la instalación y configuración de 2 congeladores

Los congeladores (también conocidos como "herramientas de congelación") son utilidades que ayudan a revertir cambios en un sistema a un estado previamente guardado, eliminando cualquier modificación hecha después de ese punto en el tiempo. Esto puede ser útil para mantener la integridad de un sistema o para probar software en un entorno aislado.

-	DEEP FREEZE
-	SHADOW DEFENDER
-	REBOOT RESTORE RX
-	TOOLWIZ TIME FREEZE
-	SMARTSHIELD

DEEP FREEZE

Seleccionamos las unidades que deseamos congelar. 

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/84d80cff-b886-470d-8a22-e978e13ba7c6)

Tenemos esta opción para almacenar programas, guardar archivos o realizar cambios permanentes. Pero no lo vamos a usar.

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/f6a3c65d-2261-4c64-9c11-395e4e7314a8)

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/45ad6bd1-c83a-4081-a371-2bc0cdd1500a)

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/0b6b4f5a-9790-4f59-a378-40d23f45b54d)

Nos pedirá contraseña.

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/88fed973-cd66-46fe-9246-a1914138fa66)

Mediante la combincacion de botones control + shift + alt + f6 se abre el panel de control de de Deep Freeze

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/20e1a88b-c95c-48b5-b1ae-cb980573509c)

Creamos un fichero estando la maquina congelada:

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/040966c3-7d6c-4d35-9e24-b2c9841b1b0d)

Observamos como ya vuelve al estado anterior de congelacion

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/26abc97f-a2d6-4389-aa14-2d671c030b0b)

Shadow defender

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/4a86c5a3-24f9-4b4e-8e5c-9a867bce8fa4)

Seleccionamos el volumen a congelar, podemos hacerlo directamente o mediante un evento en el apartado Schedule.

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/2f93f027-ed1c-4b9f-8bc6-24a111e7f7dd)

Entramos en shadow mode y arriba nos saldrá que estamos en ese modo.

Creamos un fichero de prueba y comprobamos al reiniciar.

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/171e02c9-0f8b-4f2b-87d4-78d7346120d7)

Observamos como vuelve al estado anterior del shadow mode.

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/693c115c-a448-4ac6-9b44-6e3d7e9e8539)

Actividad 7: GRUB. 

a) Protege con contraseña el GRUB, para que no se pueda ejecutar secuencia de comandos, como root, en el arranque. 

b) Protege contraseña el arranque de los sistemas operativos.
Modifcamos el fichero /etc/default/grub

Y añadimos la contraseña:

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/d3e97090-e8d2-447b-959a-b0c08c51fe4a)

Actualizamos el fichero de configuración de grub

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/857a0cea-bfe3-4e73-a153-1e532fd6d398)

Generamos una contraseña mediante el comando grub-mkpasswd-pbkdf2 y la redireccionamos al fichero /etc/grub.d/40_custom:

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/dae7703b-6d12-4053-9d8c-2a83dfb1c2d0)

Al arrancar el sistema operativo nos pedirá una contraseña y un superusuario para poder continuar:

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/055b6a5a-65b1-43f3-bfa4-f536086b4db9)

![image](https://github.com/javierponcegarcia/SEG/assets/117440378/2402a4d9-8669-4849-a311-bf44a353dca7)
