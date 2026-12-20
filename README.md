<p align="center">
  <img src="./assets/header-linux.svg" alt="Linux-SOC-Labs - Fundamentos Linux, Red y Triaje SOC L1" width="100%" />
</p>

<p align="center">
  <img src="./assets/divider-text.svg" alt="" width="100%" />
</p>

Base práctica donde inicié mi recorrido en operaciones SOC Nivel 1. Todo el laboratorio práctico fue ejecutado en **Kali Linux (VirtualBox)**, combinando administración de terminal, análisis de logs con Bash, captura de tráfico de red y playbooks base de triaje. Sirve como fundamento operativo previo a [**Kali-Purple-SOC-Ops**](https://github.com/gutierrezsebasg/Kali-Purple-SOC-Ops).

**Entorno y herramientas:** `Kali Linux` · `Bash` · `ss` · `journalctl` · `tcpdump` · `Wireshark` · `iptables` · `Splunk SPL`

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

### Índice de módulos

| Módulo | Contenido | Modalidad |
| :--- | :--- | :--- |
| [**M1 – M2**](#m1-2) | Fundamentos de terminal, rutas de logs y permisos | `Práctica` |
| [**M3**](#m3) | Monitoreo de SSH, servicios y puertos (`ss`, `journalctl`) | `Práctica` |
| [**M4**](#m4) | Captura y análisis de tráfico `.pcap` (`tcpdump`, Wireshark) | `Práctica` |
| [**M5**](#m5) | Consultas SIEM (SPL), filtros Linux y contención L1 | `Guía / Playbook` |
| [**M6**](#m6) | Filtros de inspección de red (`tcpdump` / Wireshark) | `Guía de Referencia` |
| [**M7**](#m7) | Análisis de malware, familias e IoCs (`SHA-256`) | `Playbook` |
| [**M8**](#m8) | Análisis de phishing e inspección de headers (`SPF/DKIM/DMARC`) | `Playbook` |
| [**M9**](#m9) | Auditoría y detección de fuerza bruta SSH en logs | `Práctica` |
| [**M10**](#m10) | Síntesis, flujo de triaje VP/FP y matriz de severidad | `Cierre` |

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

<a id="m1-2"></a>
### `M01–M02` · Fundamentos de Terminal y Archivos · `Práctica`

<details open>
<summary><b>Terminal operativa: navegación, rutas de logs y permisos base para investigar en Linux</b></summary>

#### 1. Entorno de trabajo
* **Sistema Operativo:** Kali Linux (VirtualBox)
* **Lenguaje:** Bash Shell Scripting

#### 2. Comandos practicados

**Ubicación y navegación**
```bash
pwd          # Ruta del directorio actual
ls -la       # Listado con archivos ocultos y permisos
cd /var/log  # Navegación al directorio de logs del sistema
```

**Inspección de archivos y eventos**
```bash
cat auth.log  # Visualización de logs de autenticación en terminal
```

**Aplicación SOC**
* Exploración de estructura de archivos y rutas críticas de logs
* Identificación de eventos `Failed password` y conexiones sospechosas
* Base de permisos y navegación para investigar incidentes en Linux

> **Resultado:** Terminal lista. Base de navegación, rutas `/var/log` y permisos cubierta para pasar a servicios y red.

</details>

---

<a id="m3"></a>
### `M03` · Monitoreo de SSH, Gestión de Servicios y Puertos · `Práctica`

<details>
<summary><b>Monitoreo SSH operativo: 3 intentos fallidos con <code>hacker_falso</code> y validación de puerto 22 con <code>ss</code></b></summary>

#### Descripción
Revisión de puertos abiertos, conexiones activas y supervisión en vivo del servicio SSH. Automatización básica mediante `monitor_ssh.sh`.

#### Comandos y herramientas utilizadas
```bash
ss -tulanp                          # Verifica puertos en escucha y confirma 22/tcp para sshd
ssh hacker_falso@127.0.0.1          # Genera intentos fallidos controlados para la prueba
sudo journalctl -u ssh -f           # Monitoreo en vivo del servicio SSH
sudo journalctl -u ssh -n 15        # Últimas 15 líneas (usado en la evidencia)
chmod 600 ~/.ssh/id_rsa             # Permisos estrictos para llave privada
```

#### Evidencia de análisis
<p align="center">
  <img src="./img/log.ssh.jpeg" width="85%" alt="Evidencia journalctl SSH 3 intentos" />
</p>

> **Validación:** Captura con `journalctl -u ssh -n 15` tras 3 intentos fallidos con `hacker_falso`. Se registran `Invalid user`, `pam_unix(sshd:auth): check pass; user unknown` y `authentication failure`.

> **Resultado:** Servicio SSH auditado y evidencia de eventos de autenticación lista para correlacionar en M9.

</details>

---

<a id="m4"></a>
### `M04` · Captura y Análisis de Tráfico de Red (`captura_red.sh`) · `Práctica`

<details>
<summary><b>Captura validada: 20 paquetes con <code>tcpdump</code> exportados a <code>.pcap</code> e inspeccionados en Wireshark</b></summary>

#### Objetivo
Capturar tráfico en vivo, exportar a formato `.pcap` e inspeccionar protocolos y capas OSI para análisis de red y SOC.

#### Herramientas
* **`tcpdump`:** Captura CLI en tiempo real
* **Wireshark:** Inspección profunda de paquetes

#### Procedimiento
```bash
ip a                                               # Identifica interfaz eth0 e IP (10.0.2.15)
sudo tcpdump -i eth0 -c 20 -w red_laboratorio.pcap # Captura 20 paquetes en archivo .pcap
```

1. Identificación de interfaz `eth0` con `ip a`
2. Captura en vivo de 20 paquetes con `tcpdump`
3. Exportación a `red_laboratorio.pcap`
4. Inspección OSI (L3 IP, L4 TCP/UDP) y filtros `icmp`, `dns` en Wireshark
5. Automatización con script `captura_red.sh`

#### Evidencia de análisis
<p align="center">
  <img src="./img/captura_modulo4.jpeg" width="85%" alt="Evidencia Wireshark 20 paquetes" />
</p>

> **Validación:** 20 paquetes capturados con `tcpdump` y analizados en Wireshark. Flujo `ip a` → `tcpdump` → `.pcap` → Wireshark probado y documentado.

</details>

---

<a id="m5"></a>
### `M05` · Consultas SIEM (SPL), Análisis de Logs y Contención · `Guía / Playbook`

<details>
<summary><b>Guía de referencia: equivalencias entre filtros Linux, consultas SPL (Splunk) y comandos de contención L1</b></summary>

#### Objetivo
Documentar la lógica de búsqueda en logs Linux, su equivalencia en sintaxis **SPL (Splunk)** y un playbook rápido de contención inicial para triaje L1.

#### Consultas de referencia

**Linux (procesamiento de logs)**
```bash
# Top IPs con intentos de acceso en servidor web
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head -n 10

# Verificación de login exitoso desde una IP sospechosa
grep "10.0.0.55" /var/log/auth.log | grep -i "Accepted"
```

**Splunk (sintaxis SPL equivalente)**
```spl
index=main sourcetype=syslog "Failed password" | stats count by src_ip | sort -count
index=main src_ip="10.0.0.55" "Accepted password"
```

#### Playbook de contención (referencia Linux)
```bash
sudo iptables -I INPUT 1 -s IP_ATACANTE -j DROP  # Bloqueo prioritario en firewall
sudo ip link set dev eth0 down                   # Aislamiento de interfaz de red
sudo passwd -l usuario                           # Bloqueo de cuenta comprometida
sudo pkill -u usuario                            # Cierre de sesiones activas
```

> **Resultado:** Guía de triaje y contención documentada. Referencia lista para aplicar lógica de filtrado de logs en M9 y en el repositorio operativo.

</details>

---

<a id="m6"></a>
### `M06` · Filtros de Inspección de Tráfico (`tcpdump` y Wireshark) · `Guía de Referencia`

<details>
<summary><b>Comandos y filtros clave en <code>tcpdump</code> y Wireshark para detectar tráfico HTTP en texto claro y DNS</b></summary>

#### Objetivo
Estandarizar los comandos de captura y filtros de Wireshark necesarios para revisar archivos `.pcap` en busca de tráfico sin cifrar (HTTP en puerto 80) y consultas DNS sospechosas.

#### Captura y lectura en consola
```bash
sudo tcpdump -i eth0 -w captura.pcap   # Captura tráfico de eth0 y guarda evidencia en .pcap
sudo tcpdump -r captura.pcap           # Lee e inspecciona el .pcap en terminal sin Wireshark
```

#### Filtros clave en Wireshark
```text
ip.addr == 192.168.1.105               # Tráfico completo de IP sospechosa (origen y destino)
http                                   # Peticiones HTTP en texto plano (puerto 80)
http.request.method == "POST"          # Envíos de formularios y posibles credenciales en claro
dns                                    # Consultas de nombres de dominio
```

> **Criterio SOC:** El tráfico HTTP sobre puerto 80 expone cabeceras y credenciales en texto claro ante cualquier captura en la red, reforzando la necesidad de migrar a TLS/HTTPS (puerto 443). Base aplicada directamente en `Kali-Purple-SOC-Ops` (M2).

</details>

---

<a id="m7"></a>
### `M07` · Análisis de Malware e IoCs · `Playbook`

<details>
<summary><b>Playbook base: clasificación de 5 familias de malware, tabla de IoCs y flujo de triaje con <code>SHA-256</code></b></summary>

#### 1. Clasificación de amenazas
* **Ransomware:** Cifrado de archivos con fines de extorsión
* **InfoStealer / Spyware:** Robo de credenciales, cookies y tokens de sesión
* **Trojan:** Código malicioso oculto dentro de un archivo aparentemente legítimo
* **Worm:** Propagación autónoma por red sin intervención del usuario
* **Rootkit:** Ocultamiento a nivel de sistema o kernel para evadir detección

#### 2. Indicadores de Compromiso (IoCs)
| Tipo de IoC | Ejemplo / Formato | Uso en el SOC |
| :--- | :--- | :--- |
| **Archivo** | `SHA-256`, `MD5` | Consulta de reputación en VirusTotal / EDR |
| **Red (C2)** | IP, Dominio, URL | Bloqueo en Firewall, Proxy o DNS Sinkhole |
| **Host** | `%APPDATA%`, Clave `Run` | Detección de persistencia y aislamiento |

#### 3. Flujo operativo de triaje L1
```bash
# Extracción de hash SHA-256
Get-FileHash -Algorithm SHA256 .\archivo.exe   # PowerShell (Windows)
sha256sum archivo.exe                          # Linux
```

1. Extracción de hash criptográfico (`SHA-256`)
2. Revisión de reputación en VirusTotal / MalwareBazaar
3. Análisis de comportamiento en sandbox (ANY.RUN, Hybrid Analysis)
4. Contención, bloqueo de IoCs y escalamiento a L2 si se confirma compromiso

</details>

---

<a id="m8"></a>
### `M08` · Análisis de Phishing e Investigación de Headers · `Playbook`

<details>
<summary><b>Playbook base: capas de inspección de correos, validación SPF/DKIM/DMARC y contención de Verdadero Positivo</b></summary>

#### 1. Capas de inspección
* **Cabecera (Headers):** Metadatos, ruta SMTP (`Received`), validación de IP origen y autenticación
* **Cuerpo y URLs:** Ingeniería social, urgencia artificial y enlaces de *credential harvesting*
* **Adjuntos:** Payloads maliciosos (macros, archivos comprimidos, ejecutables, enlaces HTML)

#### 2. Validación de autenticación de correo
| Mecanismo | Función | Criterio de verificación |
| :--- | :--- | :--- |
| **SPF** | Define qué servidores tienen permiso para enviar por un dominio | `FAIL` = IP no autorizada |
| **DKIM** | Firma criptográfica que valida integridad y origen del mensaje | `FAIL` = mensaje alterado o firma inválida |
| **DMARC** | Política del dominio ante fallos de SPF/DKIM y alineación | `reject` / `quarantine` / `none` |

#### 3. Flujo operativo L1
1. Recepción del correo reportado en formato `.eml` o `.msg`
2. Inspección de cabeceras (Google Admin Toolbox, MXToolbox)
3. Revisión segura de URLs en entorno aislado (URLScan.io, VirusTotal)
4. Extracción de hash `SHA-256` de adjuntos y verificación de reputación

#### 4. Contención (Verdadero Positivo)
* Bloqueo de remitente, dominio, IP origen y URLs en gateway de correo / proxy
* Purga del mensaje en los buzones afectados (ej. Microsoft 365 Defender)
* Notificación al usuario afectado, verificación de clics/credenciales y cierre de ticket

</details>

---

<a id="m9"></a>
### `M09` · Auditoría y Detección de Fuerza Bruta SSH · `Práctica`

<details>
<summary><b>Práctica de análisis de logs: <code>192.168.1.105</code> identificada como Top IP atacante en simulación controlada</b></summary>

#### Descripción y metodología
Análisis de un log simulado (`~/analisis_ataque.log`, modelado sobre `/var/log/auth.log`) para extraer IPs con intentos fallidos de SSH y priorizar IoCs desde consola.

```bash
cat ~/analisis_ataque.log
grep "Failed password" ~/analisis_ataque.log | awk '{print $11}' | sort | uniq -c | sort -nr
```

1. **Filtrado:** Seleccionar únicamente líneas con `Failed password`
2. **Aislamiento:** Extraer la IP origen con `awk '{print $11}'` 3. **Consolidación:** Agrupar, contar y ordenar de mayor a menor con `sort \vert{} uniq -c \vert{} sort -nr`  #### Resultado del análisis Se identificó a `192.168.1.105` encabezando el conteo con 3 intentos fallidos en la muestra controlada frente a `10.0.0.50` con 1 intento.  > **Nota operativa:** En esta simulación reducida se usó un umbral de 3 intentos para validar el flujo de parsing. En un entorno real de producción, las reglas de fuerza bruta suelen configurarse con umbrales más altos (5 a 10+ fallos en pocos segundos) para evitar falsos positivos por errores de escritura, y la extracción en `/var/log/auth.log` se ajusta con `$(NF-3)` para cubrir tanto usuarios válidos como `invalid user`.

#### Evidencia
<p align="center">
  <img src="./img/evidencia.jpeg" width="85%" alt="Evidencia analisis ataque log Top IPs" />
</p>

> **Validación:** Top IPs detectadas: `192.168.1.105` (3 intentos) y `10.0.0.50` (1 intento).

#### Aplicación SOC L1
* Extracción rápida de IoCs desde terminal
* Priorización de IPs para bloqueo perimetral
* Base lógica para automatización en Python (`Kali-Purple-SOC-Ops`, M5)

</details>

---

<a id="m10"></a>
### `M10` · Síntesis, Triaje L1 y Cierre de Fundamentos · `Cierre`

<details>
<summary><b>Cierre de fundamentos: síntesis por bloques, flujo de triaje VP/FP y matriz de severidad listos para Kali Purple</b></summary>

#### 1. Síntesis del aprendizaje
* **Terminal, permisos y servicios (M1–M3):** Navegación en Linux, permisos, puertos con `ss` y monitoreo de SSH con `journalctl`.
* **Captura e inspección de red (M4 y M6):** Captura de `.pcap` con `tcpdump` y filtros clave de inspección en Wireshark.
* **Logs, SIEM y detección SSH (M5 y M9):** Procesamiento de registros con `grep`, `awk`, `sort`, `uniq`, sintaxis base SPL y detección de fuerza bruta SSH.
* **Playbooks de amenazas (M7 y M8):** Clasificación de malware, manejo de IoCs (`SHA-256`) y triaje de phishing con SPF, DKIM y DMARC.

#### 2. Flujo de triaje L1
1. **Ingreso:** Recepción de alerta desde SIEM, IDS o ticket de usuario
2. **Parsing y enriquecimiento:** Extracción de IP origen/destino, puerto, hash o usuario y consulta OSINT
3. **Análisis de contexto:** Correlación con actividad previa, horarios y activos críticos
4. **Dictamen:**
   * **Verdadero Positivo (VP):** Actividad maliciosa confirmada → contener y escalar si aplica
   * **Falso Positivo (FP):** Actividad legítima → documentar evidencia y proponer ajuste de regla

#### 3. Matriz de severidad
| Nivel | Descripción | Acción recomendada |
| :--- | :--- | :--- |
| **Bajo (Low)** | Escaneos bloqueados, eventos informativos | Registro y monitoreo pasivo |
| **Medio (Medium)** | Múltiples logins fallidos, tráfico en puertos inusuales | Revisar logs y correlacionar IP |
| **Alto (High)** | Conexión a IP C2, actividad sospechosa confirmada | Triaje prioritario, preservar evidencia y contener |
| **Crítico (Critical)** | Movimiento lateral, exfiltración, acceso `root` no autorizado | Contención inmediata y escalamiento a L2 / IR |

</details>

<p align="center">
  <img src="./assets/divider.svg" alt="" width="100%" />
</p>

**Continuación operativa →** [**Kali-Purple-SOC-Ops**](https://github.com/gutierrezsebasg/Kali-Purple-SOC-Ops) · **Volver al perfil →** [**@gutierrezsebasg**](https://github.com/gutierrezsebasg)
