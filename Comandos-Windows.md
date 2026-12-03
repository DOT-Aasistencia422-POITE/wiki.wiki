# Comandos de Windows

Comandos que se escriben en el **Símbolo del sistema** (`cmd`) o en **PowerShell**.

Para abrirlo: tecla Windows, escribir `cmd`, `Enter`.

Volver al inicio: [[Home]] · Ver también: [[Comandos Ubuntu]]

> En Windows no hay diferencia entre mayúsculas y minúsculas: `ipconfig` e `IPCONFIG` funcionan igual.

---

## Comandos que ya usamos

### `ipconfig`
- **Para qué sirve:** muestra la IP de la computadora con Windows.
- **Qué buscar:** la línea **Dirección IPv4** del adaptador que se está usando (*Ethernet* = cable, *Wi-Fi* = inalámbrica).
- **Para qué lo usamos:** comprobar si la laptop está en la misma red que la sala.
  - Si empieza con `192.168.5.`, está en la red de la sala.
  - Si empieza con `10.42.`, es la red de Ceibal y **no ve** la sala.
- **Resultado de ejemplo (laptop en Wi-Fi de Ceibal):**
  ```
  Adaptador de LAN inalámbrica Wi-Fi:
     Dirección IPv4. . . . : 10.42.58.121
     Máscara de subred . . : 255.255.248.0
     Puerta de enlace . . .: 10.42.56.2
  ```

### `ping DIRECCIÓN`
- **Para qué sirve:** comprobar si otro equipo responde. Igual que en Ubuntu, pero en Windows envía 4 pruebas por defecto.
- **Ejemplo:** `ping 192.168.5.11`
- **Cómo leerlo:**
  - `Respuesta desde 192.168.5.11: bytes=32 tiempo<1ms` → hay comunicación.
  - `Tiempo de espera agotado` → **no hay comunicación**. Eso pasó entre la laptop (red Ceibal) y la sala.

---

## Equivalencias con Ubuntu

Tabla de referencia para cuando haga falta el mismo dato en la otra computadora. Los de la columna Windows marcados con (*) todavía no los usamos.

| Qué se quiere saber | Ubuntu | Windows |
|---|---|---|
| IP del equipo | `hostname -I` o `ip -br addr` | `ipconfig` |
| Nombre del equipo | `hostname` | `hostname` (*) |
| Usuario actual | `whoami` | `whoami` (*) |
| Probar si otro equipo responde | `ping -c 2 DIRECCIÓN` | `ping DIRECCIÓN` |
| Ver la MAC del equipo | `ip link` | `ipconfig /all` (*) |
| Ver con quién se comunicó el equipo hace poco | `ip neigh` | `arp -a` (*) |
| Ver qué equipos hay encendidos en la red | `sudo nmap -sn 192.168.5.0/26` | `arp -a` solo muestra los que ya se comunicaron; para un barrido completo se necesita instalar Nmap (*) |

---

*Se agregan comandos nuevos a medida que los usamos.*