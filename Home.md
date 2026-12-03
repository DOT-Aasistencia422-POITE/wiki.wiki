# Wiki de comandos

Comandos que vamos usando, explicados paso a paso para quien recién empieza con redes y consola. Se amplía a medida que aparecen comandos nuevos.

## Páginas

- **[[Comandos Ubuntu]]** — comandos de la terminal (bash): identificar equipos, usuarios y permisos, red, discos, archivos, programas, problemas de descarga (repositorios y proxy), todo lo de Fénix y los símbolos difíciles del teclado.
- **[[Comandos Windows]]** — comandos del Símbolo del sistema (`cmd`) y equivalencias con Ubuntu.

## ¿Con cuál empiezo?

| Situación | Ir a |
|---|---|
| Estoy en una computadora de la sala (Ubuntu) | [[Comandos Ubuntu]] |
| Estoy en mi laptop con Windows | [[Comandos Windows]] |
| No sé qué significa una palabra (IP, MAC, puerto…) | Glosario, más abajo |
| `apt` no descarga o el instalador falla | [[Comandos Ubuntu]], sección «Si algo no descarga» |
| Me dice «no está en el archivo sudoers» | [[Comandos Ubuntu]], sección «Usuarios y permisos» |

---

## Glosario de redes

| Término | Explicación sencilla |
|---|---|
| **IP** | «Dirección» de un equipo en la red. Ej.: `192.168.5.11`. |
| **Máscara / `/26`** | Dice cuántos equipos caben en la red. `/26` = hasta 62 equipos (`.1` a `.62`). |
| **MAC** | Número de serie de la placa de red; no cambia. Se usa para identificar cada máquina y para encenderla por red. |
| **Router** | Aparato que conecta la red de la sala con otras redes e internet. En la sala: `192.168.5.1`. |
| **Switch** | Aparato al que se enchufan los cables de red de las máquinas. |
| **DHCP** | El router reparte las IP automáticamente. Por eso una IP puede cambiar; se evita *reservándola* para un equipo. |
| **Cable (ethernet) / wifi** | Dos formas de conectarse. Para Fénix y para encender por red conviene el cable. |
| **Wake-on-LAN** | Encender un equipo apagado enviándole una señal por la red. Hay que activarlo en el BIOS. |
| **Puerto** | «Puerta» numerada de un equipo. La consola de Fénix usa la `7480`. |
| **Firewall** | Filtro que bloquea o permite conexiones. |
| **overlayroot** | Programa de Ubuntu que protege el disco: los cambios se guardan en una capa temporal y desaparecen al reiniciar. |
| **Agente / consola (Fénix)** | El agente es el programa que corre en cada equipo; la consola es el panel web desde el que se controlan todos. |
| **Proxy** | Intermediario por el que algunas redes hacen salir el tráfico a internet. Si el navegador navega pero la terminal no, suele haber uno. |
| **Repositorio / espejo** | Sitio desde el que `apt` descarga programas. Si el configurado no responde, `apt update` da `Err:`. |
| **Capa temporal** | Espacio donde se acumulan los cambios de un equipo protegido hasta que reinicia. |