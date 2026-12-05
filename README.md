![](./img/banner_kali_linux.jpg)

# Linux-SOC-Labs - Portafolio SOC L1 (Blue Team)

Este repo es donde partí en SOC. Todo lo trabajé en **Kali Linux** en VirtualBox, combinando prácticas con Bash y logs de laboratorio junto a playbooks base de triaje. Es la base que después me permitió operar en [![Kali-Purple-SOC-Ops](https://img.shields.io/badge/Kali--Purple--SOC--Ops-3b82f6?style=flat)](https://github.com/gutierrezsebasg/Kali-Purple-SOC-Ops).

<p align="center">
  <a href="#m1-2"><img src="https://img.shields.io/badge/M1--M2-FUNDAMENTOS-3b82f6?style=for-the-badge" /></a>
  <a href="#m3"><img src="https://img.shields.io/badge/M3-MONITOREO_SSH-3b82f6?style=for-the-badge" /></a>
  <a href="#m4"><img src="https://img.shields.io/badge/M4-CAPTURA_RED-3b82f6?style=for-the-badge" /></a>
  <a href="#m5"><img src="https://img.shields.io/badge/M5-SIEM_SPLUNK-3b82f6?style=for-the-badge" /></a>
  <a href="#m6"><img src="https://img.shields.io/badge/M6-TCPDUMP_WIRESHARK-3b82f6?style=for-the-badge" /></a>
  <a href="#m7"><img src="https://img.shields.io/badge/M7-MALWARE_IOC-3b82f6?style=for-the-badge" /></a>
  <a href="#m8"><img src="https://img.shields.io/badge/M8-PHISHING_HEADERS-3b82f6?style=for-the-badge" /></a>
  <a href="#m9"><img src="https://img.shields.io/badge/M9-BRUTE_FORCE_SSH-3b82f6?style=for-the-badge" /></a>
  <a href="#m10"><img src="https://img.shields.io/badge/M10-TRIAJE_CIERRE-3b82f6?style=for-the-badge" /></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kali_Linux-557C94?style=flat&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/Splunk_SPL-000000?style=flat&logo=splunk&logoColor=white" />
  <img src="https://img.shields.io/badge/SOC_L1-Fundamentos-3b82f6" />
</p>

<img width="800" height="4" alt="linea azul" src="./img/linea-azul.jpg" />

<a id="m1-2"></a>
## Módulo 1 y 2: Fundamentos de Terminal y Archivos [Práctica]

<details open>
<summary><b>Objetivo: Dejé mi terminal operativa - navegación, archivos y permisos para investigar en Linux</b></summary>

### 1. Entorno de Trabajo y Herramientas
- **Sistema Operativo:** Kali Linux (VirtualBox)
- **Lenguaje:** Bash Shell Scripting

### 2. Comandos Practicados

**2.1 Ubicación y Navegación**
```bash
pwd          # Ruta del directorio actual
ls -la       # Listado con archivos ocultos y permisos
cd /var/log  # Navegación al directorio de logs del sistema
```

**2.2 Inspección de Archivos y Eventos**
```bash
cat auth.log  # Visualización de logs de autenticación en terminal
```

**2.3 Aplicación SOC**
- Exploración de estructura de archivos y rutas críticas de logs
- Identificación de eventos `Failed password` y conexiones sospechosas
- Base de permisos y navegación para investigar incidentes en Linux

### Resultado
**Terminal lista.** Sin dominio básico de consola y rutas de logs no hay triage. Base de navegación y permisos cubierta para pasar a servicios y red.

</details>

<img width="800" height="4" alt="linea azul" src="./img/linea-azul.jpg" />

<a id="m3"></a>
## Módulo 3: Monitoreo de SSH, Gestión de Servicios y Puertos [Práctica]

<details>
<summary><b>Objetivo: Monitoreo SSH operativo - generé 3 intentos fallidos con hacker_falso y validé puerto 22 con ss</b></summary>

### Descripción General
Revisión de puertos abiertos, conexiones activas y supervisión en vivo del servicio SSH. Automatización básica mediante `monitor_ssh.sh`.

### Comandos y Herramientas Utilizadas
```bash
ss -tulanp                          # Verifica puertos en escucha y confirma 22/tcp para sshd
ssh hacker_falso@127.0.0.1          # Genera intentos fallidos controlados para la prueba
sudo journalctl -u ssh -f           # Monitoreo en vivo del servicio SSH
sudo journalctl -u ssh -n 15        # Últimas 15 líneas (usado en la evidencia)
chmod 600 ~/.ssh/id_rsa             # Permisos estrictos para llave privada
```

### Evidencia de Análisis
<p align="center">
  <img src="./img/log.ssh.jpeg" width="85%" alt="Evidencia journalctl SSH 3 intentos" />
</p>

> **Validación:** Captura con `journalctl -u ssh -n 15` tras 3 intentos fallidos con `hacker_falso`. Se registran `Invalid user`, `pam_unix(sshd:auth): check pass; user unknown` y `authentication failure`.

### Resultado
**Monitoreo SSH validado.** Servicio auditado y evidencia de eventos de autenticación lista para correlacionar en M9.

</details>

<img width="800" height="4" alt="linea azul" src="./img/linea-azul.jpg" />

<a id="m4"></a>
## Módulo 4: Captura y Análisis de Tráfico de Red (`captura_red.sh`) [Práctica]

<details>
<summary><b>Objetivo: Captura validada - capturé 20 paquetes con tcpdump y los inspeccioné en Wireshark</b></summary>

### Objetivo
Capturar tráfico en vivo, exportar a formato `.pcap` e inspeccionar protocolos y capas OSI para análisis SOC.

### Herramientas
- **tcpdump**: Captura CLI en tiempo real
- **Wireshark**: Inspección profunda de paquetes

### Procedimiento
```bash
ip a                                              # Identifica interfaz eth0 e IP (10.0.2.15)
sudo tcpdump -i eth0 -c 20 -w red_laboratorio.pcap # Captura 20 paquetes en archivo .pcap
```

1. Identificación de interfaz `eth0` con `ip a`
2. Captura en vivo de 20 paquetes
3. Exportación a `red_laboratorio.pcap`
4. Inspección OSI (L3 IP, L4 TCP/UDP) y filtros `icmp`, `dns`
5. Automatización con script `captura_red.sh`

### Evidencia de Análisis
<p align="center">
  <img src="./img/captura_modulo4.jpeg" width="85%" alt="Evidencia Wireshark 20 paquetes" />
</p>

> **Validación:** 20 paquetes capturados con `tcpdump` y analizados en Wireshark.

### Resultado
**Captura de red validada.** Flujo `ip a` -> `tcpdump` -> `.pcap` -> Wireshark probado y documentado.

</details>

<img width="800" height="4" alt="linea azul" src="./img/linea-azul.jpg" />

<a id="m5"></a>
## Módulo 5: Consultas SIEM (SPL), Análisis de Logs y Contención [Guía / Playbook]

<details>
<summary><b>Objetivo: Guía de referencia - equivalencias entre filtros Linux, consultas SPL (Splunk) y comandos de contención L1</b></summary>

### Objetivo
Documentar la lógica de búsqueda en logs Linux, su equivalencia en sintaxis **SPL (Splunk)** y un playbook rápido de contención inicial para triaje L1.

### Consultas de Referencia

**Linux (Procesamiento de Logs)**
```bash
# Top IPs con intentos de acceso en servidor web
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -n 10

# Verificación de login exitoso desde una IP sospechosa
grep "10.0.0.55" /var/log/auth.log | grep -i "Accepted"
```

**Splunk (Sintaxis SPL equivalente)**
```spl
index=main sourcetype=syslog "Failed password" | stats count by src_ip | sort -count
index=main src_ip="10.0.0.55" "Accepted password"
```

### Playbook de Contención (Referencia Linux)
```bash
sudo iptables -I INPUT 1 -s IP_ATACANTE -j DROP  # Bloqueo prioritario en firewall
sudo ip link set dev eth0 down                   # Aislamiento de interfaz de red
sudo passwd -l usuario                           # Bloqueo de cuenta comprometida
sudo pkill -u usuario                            # Cierre de sesiones activas
```

### Resultado
**Guía de triaje y contención documentada.** Referencia lista para aplicar lógica de filtrado de logs en M9 y en el repositorio operativo.

</details>

<img width="800" height="4" alt="linea azul" src="./img/linea-azul.jpg" />

<a id="m6"></a>
## Módulo 6: Filtros de Inspección de Tráfico con tcpdump y Wireshark [Guía de Referencia]

<details>
<summary><b>Objetivo: Guía práctica de filtros clave en tcpdump y Wireshark para detectar tráfico HTTP en texto claro</b></summary>

### Objetivo
Estandarizar los comandos de captura y filtros de Wireshark necesarios para revisar archivos `.pcap` en busca de tráfico sin cifrar (HTTP en puerto 80) y consultas DNS sospechosas.

### Captura y Lectura en Consola
```bash
sudo tcpdump -i eth0 -w captura.pcap   # Captura tráfico de eth0 y guarda evidencia en .pcap
sudo tcpdump -r captura.pcap           # Lee e inspecciona el .pcap en terminal sin Wireshark
```

### Filtros Clave en Wireshark
```text
ip.addr == 192.168.1.105               # Tráfico completo de IP sospechosa (origen y destino)
http                                   # Peticiones HTTP en texto plano (puerto 80)
http.request.method == "POST"          # Envíos de formularios y posibles credenciales en claro
dns                                    # Consultas de nombres de dominio
```

> **Criterio SOC:** El tráfico HTTP sobre puerto 80 expone cabeceras y credenciales en texto claro ante cualquier captura en la red, reforzando la necesidad de migrar a TLS/HTTPS (puerto 443).

### Resultado
**Guía de filtros documentada.** Base aplicada directamente en el análisis de cabeceras HTTP de `Kali-Purple-SOC-Ops` (M2).

</details>

<img width="800" height="4" alt="linea azul" src="./img/linea-azul.jpg" />

<a id="m7"></a>
## Módulo 7: Análisis de Malware e IoCs [Playbook]

<details>
<summary><b>Objetivo: Playbook base - clasificación de 5 familias de malware, tabla de IoCs y flujo de triaje con SHA-256</b></summary>

### Descripción General
Documentación de referencia sobre familias principales de malware, tipos de Indicadores de Compromiso (IoCs) y procedimiento estándar de triaje L1.

### 1. Clasificación de Amenazas
- **Ransomware:** Cifrado de archivos con fines de extorsión
- **InfoStealer / Spyware:** Robo de credenciales, cookies y tokens de sesión
- **Trojan:** Código malicioso oculto dentro de un archivo aparentemente legítimo
- **Worm:** Propagación autónoma por red sin intervención del usuario
- **Rootkit:** Ocultamiento a nivel de sistema o kernel para evadir detección

### 2. Indicadores de Compromiso (IoCs)
| Tipo de IoC | Ejemplo / Formato | Uso en el SOC |
| :--- | :--- | :--- |
| **Archivo** | SHA-256, MD5 | Consulta de reputación en VirusTotal / EDR |
| **Red (C2)** | IP, Dominio, URL | Bloqueo en Firewall, Proxy o DNS Sinkhole |
| **Host** | `%APPDATA%`, Clave `Run` | Detección de persistencia y aislamiento |

### 3. Flujo Operativo de Triaje L1
```bash
# Extracción de hash SHA-256
Get-FileHash -Algorithm SHA256 .\archivo.exe   # PowerShell (Windows)
sha256sum archivo.exe                          # Linux
```
1. Extracción de hash criptográfico (SHA-256)
2. Revisión de reputación en VirusTotal / MalwareBazaar
3. Análisis de comportamiento en sandbox (ANY.RUN, Hybrid Analysis)
4. Contención, bloqueo de IoCs y escalamiento a L2 si se confirma compromiso

### Resultado
**Playbook de malware documentado.** Procedimiento de referencia listo para triaje de archivos sospechosos.

</details>

<img width="800" height="4" alt="linea azul" src="./img/linea-azul.jpg" />

<a id="m8"></a>
## Módulo 8: Análisis de Phishing e Investigación de Headers [Playbook]

<details>
<summary><b>Objetivo: Playbook base - capas de inspección de correos, validación SPF/DKIM/DMARC y contención de Verdadero Positivo</b></summary>

### 1. Capas de Inspección
- **Cabecera (Headers):** Metadatos, ruta SMTP (`Received`), validación de IP origen y autenticación
- **Cuerpo y URLs:** Ingeniería social, urgencia artificial y enlaces de *credential harvesting*
- **Adjuntos:** Payloads maliciosos (macros, archivos comprimidos, ejecutables, enlaces HTML)

### 2. Validación de Autenticación de Correo
| Mecanismo | Función | Criterio de Verificación |
| :--- | :--- | :--- |
| **SPF** | Define qué servidores tienen permiso para enviar por un dominio | `FAIL` = IP no autorizada |
| **DKIM** | Firma criptográfica que valida integridad y origen del mensaje | `FAIL` = mensaje alterado o firma inválida |
| **DMARC** | Política del dominio ante fallos de SPF/DKIM y alineación | `reject` / `quarantine` / `none` |

### 3. Flujo Operativo L1
1. Recepción del correo reportado en formato `.eml` o `.msg`
2. Inspección de cabeceras (Google Admin Toolbox, MXToolbox)
3. Revisión segura de URLs en entorno aislado (URLScan.io, VirusTotal)
4. Extracción de hash SHA-256 de adjuntos y verificación de reputación

### 4. Contención (Verdadero Positivo)
- Bloqueo de remitente, dominio, IP origen y URLs en gateway de correo / proxy
- Purga del mensaje en los buzones afectados (ej. Microsoft 365 Defender)
- Notificación al usuario afectado, verificación de clics/credenciales y cierre de ticket

### Resultado
**Playbook de phishing documentado.** Procedimiento estándar para triaje y contención de correos maliciosos.

</details>

<img width="800" height="4" alt="linea azul" src="./img/linea-azul.jpg" />

<a id="m9"></a>
## Módulo 9: Auditoría y Detección de Fuerza Bruta SSH [Práctica]

<details>
<summary><b>Objetivo: Práctica de análisis de logs - identifiqué 192.168.1.105 como Top IP atacante en simulación controlada de SSH</b></summary>

### Descripción
Análisis de un log simulado (`~/analisis_ataque.log`, modelado sobre `/var/log/auth.log`) para extraer IPs con intentos fallidos de SSH y priorizar IoCs desde consola.

### Metodología
```bash
cat ~/analisis_ataque.log
grep "Failed password" ~/analisis_ataque.log | awk '{print $11}' | sort | uniq -c | sort -nr
```

1. **Filtrado:** Seleccionar únicamente líneas con `Failed password`
2. **Aislamiento:** Extraer la IP origen con `awk '{print $11}'`
3. **Consolidación:** Agrupar, contar y ordenar de mayor a menor con `sort | uniq -c | sort -nr`

### Resultado del Análisis
Se identificó a `192.168.1.105` encabezando el conteo con 3 intentos fallidos en la muestra controlada frente a `10.0.0.50` con 1 intento.

> **Nota operativa:** En esta simulación reducida se usó un umbral de 3 intentos para validar el flujo de parsing. En un entorno real de producción, las reglas de fuerza bruta suelen configurarse con umbrales más altos (por ejemplo, 5 a 10+ fallos en pocos segundos) para evitar falsos positivos por errores de escritura, y la extracción en `/var/log/auth.log` se ajusta con `$(NF-3)` para cubrir tanto usuarios válidos como `invalid user`.

### Evidencia
<p align="center">
  <img src="./img/evidencia.jpeg" width="85%" alt="Evidencia analisis ataque log Top IPs" />
</p>

> **Validación:** Top IPs detectadas: `192.168.1.105` (3 intentos) y `10.0.0.50` (1 intento).

### Aplicación SOC L1
- Extracción rápida de IoCs desde terminal
- Priorización de IPs para bloqueo perimetral
- Base lógica para automatización en Python (`Kali-Purple-SOC-Ops`, M5)

### Resultado
**Auditoría de log SSH completada.** Flujo base verificado y posteriormente automatizado con Python en el repositorio operativo.

</details>

<img width="800" height="4" alt="linea azul" src="./img/linea-azul.jpg" />

<a id="m10"></a>
## Módulo 10: Síntesis, Triaje L1 y Cierre de Fundamentos [Completado]

<details>
<summary><b>Objetivo: Cierre de fundamentos - flujo de triaje VP/FP y matriz de severidad listos para la fase operativa en Kali Purple</b></summary>

### 1. Introducción
Cierre de la etapa de fundamentos SOC L1 (Módulos 1 al 9), integrando prácticas en terminal con playbooks de referencia antes de pasar a la operación en Kali Purple.

### 2. Síntesis del Aprendizaje

**Terminal, Permisos y Servicios (Módulos 1–3)**
Navegación en Linux, permisos, puertos con `ss` y monitoreo de SSH con `journalctl`.

**Captura e Inspección de Red (Módulos 4 y 6)**
Captura de `.pcap` con `tcpdump` y filtros clave de inspección en Wireshark.

**Logs, SIEM y Detección SSH (Módulos 5 y 9)**
Procesamiento de registros con `grep`, `awk`, `sort`, `uniq`, sintaxis base SPL y detección de fuerza bruta SSH.

**Playbooks de Amenazas (Módulos 7 y 8)**
Clasificación de malware, manejo de IoCs (SHA-256) y triaje de phishing con SPF, DKIM y DMARC.

### 3. Flujo de Triaje L1
1. **Ingreso:** Recepción de alerta desde SIEM, IDS o ticket de usuario
2. **Parsing y Enriquecimiento:** Extracción de IP origen/destino, puerto, hash o usuario y consulta OSINT
3. **Análisis de Contexto:** Correlación con actividad previa, horarios y activos críticos
4. **Dictamen:**
   - **Verdadero Positivo (VP):** Actividad maliciosa confirmada -> contener y escalar si aplica
   - **Falso Positivo (FP):** Actividad legítima -> documentar evidencia y proponer ajuste de regla

### 4. Matriz de Severidad
| Nivel | Descripción | Acción Recomendada |
| :--- | :--- | :--- |
| **Bajo (Low)** | Escaneos bloqueados, eventos informativos | Registro y monitoreo pasivo |
| **Medio (Medium)** | Múltiples logins fallidos, tráfico en puertos inusuales | Revisar logs y correlacionar IP |
| **Alto (High)** | Conexión a IP C2, actividad sospechosa confirmada | Triaje prioritario, preservar evidencia y contener |
| **Crítico (Critical)** | Movimiento lateral, exfiltración, acceso `root` no autorizado | Contención inmediata y escalamiento a L2 / IR |

### 5. Transición a Fase Operativa
Base de Linux, redes y triaje documentada. La continuación práctica se encuentra en:

**Repositorio Operativo:** https://github.com/gutierrezsebasg/Kali-Purple-SOC-Ops

### Resultado
**Fundamentos cerrados.** Base operativa y criterios de triaje listos para aplicar en los escenarios de `Kali-Purple-SOC-Ops`.

</details>

<img width="800" height="4" alt="linea azul" src="./img/linea-azul.jpg" />
