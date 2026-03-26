# MDSS en RHEL — Guía completa de despliegue offline

> **Guía paso a paso, probada en entorno real**, para desplegar OPSWAT MetaDefender Storage Security (MDSS) en RHEL usando el **Offline Docker Toolkit (Option 2: bundled binaries)**.
>
> Dirigida a personal con poca experiencia en Linux y sin conocimiento previo de MDSS.
>
> **Última versión probada:** MDSS 4.3.1 sobre RHEL 9.7 (Plow) — marzo 2026.

---

## Tabla de contenidos

- [1. Qué es MDSS y qué vamos a hacer](#1-qué-es-mdss-y-qué-vamos-a-hacer)
- [2. Requisitos previos](#2-requisitos-previos)
- [3. Preparación del host RHEL](#3-preparación-del-host-rhel)
- [4. Estructura de directorios](#4-estructura-de-directorios)
- [5. Obtención y verificación del toolkit](#5-obtención-y-verificación-del-toolkit)
- [6. Extracción e inspección del toolkit](#6-extracción-e-inspección-del-toolkit)
- [7. Carga de imágenes Docker offline](#7-carga-de-imágenes-docker-offline)
- [8. Arranque de MDSS](#8-arranque-de-mdss)
- [9. Persistencia con systemd](#9-persistencia-con-systemd)
- [10. Validación post-reboot](#10-validación-post-reboot)
- [11. Captura de evidencias y línea base](#11-captura-de-evidencias-y-línea-base)
- [12. Troubleshooting](#12-troubleshooting)
- [13. Hardening básico para PoC](#13-hardening-básico-para-poc)
- [14. Operación diaria](#14-operación-diaria)
- [15. Upgrade path](#15-upgrade-path)
- [16. Gotchas — lo que ninguna doc oficial te dice](#16-gotchas--lo-que-ninguna-doc-oficial-te-dice)
- [17. Referencias](#17-referencias)
- [Licencia](#licencia)

---

## 1. Qué es MDSS y qué vamos a hacer

### 1.1 MetaDefender Storage Security en una frase

**MetaDefender Storage Security (MDSS)** es la solución de OPSWAT que escanea, detecta y remedia amenazas en repositorios de almacenamiento — on-premises y cloud — antes de que el malware, las vulnerabilidades o los datos sensibles expuestos se conviertan en un incidente.

### 1.2 El problema que resuelve

Las organizaciones almacenan datos en decenas de repositorios (NAS, cloud, backups, file shares) pero rara vez escanean esos datos en reposo de forma continua. Los riesgos reales:

- **Malware dormido** en ficheros legacy que nunca se re-escanearon con motores actualizados.
- **Amenazas zero-day** que las soluciones de perímetro no detectaron en su momento.
- **Datos sensibles expuestos** (PII, credenciales, secretos cloud) dentro de ficheros almacenados.
- **Backups infectados** que restaurarían el malware junto con los datos.
- **Requisitos de cumplimiento** (GDPR, NIS2, HIPAA, PCI-DSS, DORA) que exigen escaneo periódico de datos en reposo.

### 1.3 Cómo funciona — tres fases

| Fase | Qué hace | Detalle |
|------|----------|---------|
| **Integrar** | Conectar repositorios | NAS (SMB, NFS, SFTP, FTP), cloud (AWS S3, Azure Blob, Azure Files, Google Cloud, Alibaba Cloud), colaboración (OneDrive/SharePoint via Graph API, Box), S3-compatible (Wasabi, MinIO, NetApp StorageGRID). |
| **Escanear** | Analizar ficheros | Multiscanning con 30+ motores antivirus simultáneos (99.2% de detección verificada por SE Labs), Deep CDR (sanitización de ficheros), detección de vulnerabilidades basadas en ficheros, Proactive DLP (datos sensibles), Sandbox adaptativo. |
| **Remediar** | Actuar sobre resultados | Workflows automatizados: etiquetar, copiar, mover, eliminar ficheros según el veredicto. Hasta 5 destinos de remediación. Escaneo en tiempo real, programado y bajo demanda. |

### 1.4 Tecnologías core de OPSWAT integradas

| Tecnología | Función |
|-----------|---------|
| **Metascan™ Multiscanning** | 30+ motores AV simultáneos para máxima detección |
| **Deep CDR™** | Desarma y reconstruye ficheros eliminando contenido activo (macros, scripts, objetos embebidos) — previene amenazas conocidas y desconocidas |
| **Proactive DLP** | Detecta datos sensibles: SSN, tarjetas de crédito, IPs, credenciales cloud (AWS, Azure, GCP), PHI/PII en ficheros DICOM, expresiones regulares personalizadas |
| **Sandbox adaptativo** | Análisis dinámico de comportamiento para amenazas evasivas |
| **Vulnerability Assessment** | Detección de vulnerabilidades (CVEs) basadas en ficheros |

### 1.5 Top casos de uso

1. **Remediación de malware y cumplimiento** — Descubrir y eliminar amenazas dormidas en datos legacy. Escaneos en tiempo real, programados y bajo demanda con generación de informes de auditoría (HIPAA, GDPR, PCI-DSS).

2. **Seguridad de NAS y file storage** — Escaneo directo de ficheros en dispositivos NAS (NetApp, Dell EMC, Isilon) vía SMB/NFS/SFTP. Detección y remediación de malware en shares y directorios de usuario.

3. **Seguridad híbrida/multi-cloud** — Escaneo consistente de ficheros antes de que entren o salgan de entornos on-premises y cloud, asegurando que los datos en reposo están limpios.

4. **Protección proactiva de backups** — Escaneo de repositorios de backup (NFS, SMB, S3) con Identity Scanning (detección incremental), verificación multi-capa y detección rápida de cambios post-incidente.

5. **Manejo de workloads tóxicos** — Transferencia segura de ficheros complejos (ISOs, WSI, MSI, contenedores) entre zonas de clasificación baja y alta, donde las inspecciones tradicionales de contenido no son efectivas.

### 1.6 Lo que esta guía cubre

Desplegar MDSS en una VM RHEL usando el **Offline Docker Toolkit (Option 2: bundled binaries)**, que empaqueta:

- Binarios de Docker (dockerd, docker CLI, containerd, runc, docker-compose) → no necesitas instalar Docker por tu cuenta.
- Imágenes de contenedores de todos los microservicios MDSS → no necesitas acceso a Docker Hub.
- Un script de orquestación (`mdss.sh`) → una sola herramienta para arrancar, parar, verificar y operar MDSS.

**¿Por qué este método?**

| Razón | Detalle |
|-------|---------|
| Entornos air-gapped | La VM puede no tener acceso a internet. El toolkit es autocontenido. |
| Simplicidad | Un solo ZIP, un solo directorio de trabajo, un solo script. |
| Independencia de repos | No necesitas configurar repositorios dnf de Docker ni acceso a Docker Hub. |
| Consistencia | El mismo paquete produce el mismo resultado en cualquier Linux x86_64 con kernel compatible. |

---

## 2. Requisitos previos

### 2.1 Hardware mínimo y recomendado

| Recurso | Mínimo | Recomendado | Notas |
|---------|--------|-------------|-------|
| vCPU | 4 | 8-16 | MDSS arranca ~50 contenedores |
| RAM | 8 GiB | 16-64 GiB | En runtime real consume ~6 GiB; PostgreSQL usa ~25% de RAM para buffers |
| Disco | 50 GiB libres | 300+ GiB | El toolkit ZIP pesa ~4.4 GiB, el tar interno ~4.3 GiB, y las imágenes extraídas ocupan espacio adicional |
| Swap | Recomendado | 4-8 GiB | Colchón de seguridad |

> **Dato real de esta instalación:** Con 12 vCPU, 48 GiB RAM, 500 GiB SSD y layout LVM dedicado, el sistema queda holgado tras el despliegue.

### 2.2 Sistema operativo

- **RHEL 9.x** (probado en 9.7 Plow). Rocky Linux 9.x y AlmaLinux 9.x deberían funcionar igual — no probados en esta guía.
- Arquitectura **x86_64**.
- Kernel 5.14.x o superior (RHEL 9.7 trae 5.14.0-611.x).

### 2.3 Layout de disco recomendado (LVM)

A diferencia de Ubuntu (donde todo va en `/`), en RHEL es buena práctica separar particiones para aislar datos y logs:

| Punto de montaje | Tamaño recomendado | Propósito |
|------------------|-------------------|-----------|
| `/` | 40 GiB | Sistema operativo |
| `/srv/mdss-offline` | 300 GiB | Toolkit + imágenes Docker + datos runtime |
| `/etc/mdss` | 60 GiB | Configuración persistente de MDSS |
| `/var/log/mdss` | 60 GiB | Logs de MDSS y contenedores |
| `/boot` | 1 GiB | Kernel e initramfs |
| `/boot/efi` | 600 MiB | EFI System Partition |
| swap | 8 GiB | Swap |

> Este layout aísla los datos de MDSS del sistema operativo. Si `/srv/mdss-offline` se llena, el SO sigue funcionando. Si los logs crecen, no afectan al toolkit.

### 2.4 Artefactos a obtener antes de empezar

Descárgalos desde el portal [MyOPSWAT](https://my.opswat.com/) (requiere cuenta):

| Artefacto | Dónde encontrarlo |
|-----------|--------------------|
| `offline-docker-toolkit-<VERSION>.zip` | MyOPSWAT → Downloads → MetaDefender Storage Security → Offline Docker Toolkit |
| SHA256 del ZIP | Publicado en la página de descarga o en las release notes |
| Clave de licencia MDSS | MyOPSWAT → Licenses |

### 2.5 Acceso al host

- Usuario con permisos `sudo` (grupo `wheel` en RHEL).
- Acceso SSH o consola directa.

---

## 3. Preparación del host RHEL

### 3.1 Verificar el sistema

```bash
echo "=== Verificación del sistema ==="
echo "CPUs: $(nproc)"
free -h
df -h
swapon --show
uname -r
cat /etc/redhat-release
getenforce
```

Confirmar que hay suficiente RAM, disco y CPUs según la tabla de requisitos.

### 3.2 Paquetes prerrequisito

```bash
for pkg in curl openssl sudo ca-certificates jq gnupg2 iproute unzip wget iptables policycoreutils-python-utils; do
  rpm -q "$pkg" &>/dev/null && echo "[OK] $pkg" || echo "[FALTA] $pkg"
done
```

Instalar los que falten:

```bash
# Si la VM tiene internet o suscripción RHEL activa:
sudo dnf install -y curl openssl sudo ca-certificates jq gnupg2 iproute unzip wget \
  iptables device-mapper-persistent-data lvm2 policycoreutils-python-utils

# Si la VM NO tiene internet:
# Descargar los .rpm en otra máquina y transferirlos via SCP/USB.
# Instalar con: sudo rpm -ivh <paquete>.rpm
```

> **`policycoreutils-python-utils`** es esencial en RHEL — contiene `semanage` para gestionar contextos SELinux.

### 3.3 Hostname y /etc/hosts

```bash
# Verificar hostname actual
hostnamectl

# Añadir resolución local
grep $(hostname) /etc/hosts || echo "$(hostname -I | awk '{print $1}')  $(hostname)" | sudo tee -a /etc/hosts
```

### 3.4 SELinux — verificar estado

```bash
getenforce
sestatus
```

**RHEL 9 trae SELinux en Enforcing por defecto.** Mantenerlo así — desactivar SELinux para "que funcione" es una mala práctica. Esta guía incluye los comandos de relabeling necesarios.

### 3.5 NTP

```bash
timedatectl
chronyc tracking
```

RHEL 9 usa `chronyd` por defecto. Confirmar que `System clock synchronized: yes`.

### 3.6 Ajustar ulimits

```bash
ulimit -n
```

Si devuelve menos de 65536:

```bash
sudo tee /etc/security/limits.d/99-mdss.conf > /dev/null <<'EOF'
*    soft    nofile    65536
*    hard    nofile    65536
root soft    nofile    65536
root hard    nofile    65536
EOF
```

> ⚠️ **Este cambio requiere cerrar sesión y volver a entrar** (logout/login SSH completo).

### 3.7 Ajustar parámetros de kernel (sysctl)

```bash
sudo tee /etc/sysctl.d/99-mdss.conf > /dev/null <<'EOF'
# MDSS / Docker optimizations
net.core.somaxconn = 1024
net.ipv4.ip_forward = 1
vm.max_map_count = 262144
fs.file-max = 262144
fs.inotify.max_user_instances = 8192
EOF

sudo sysctl --system
```

Verificar:

```bash
sysctl net.ipv4.ip_forward vm.max_map_count fs.file-max net.core.somaxconn fs.inotify.max_user_instances
```

> `mdss.sh` comprueba explícitamente `inotify.max_user_instances >= 1024` al arrancar. Con 8192 se evita el warning y se deja margen para los ~50 contenedores.

### 3.8 Crear directorio de logs de MDSS

El script `mdss.sh` intenta escribir logs en `/var/log/mdss/` pero **no crea el directorio automáticamente**.

```bash
# Si /var/log/mdss ya existe como punto de montaje LVM (layout recomendado):
ls -la /var/log/mdss/

# Si no existe:
sudo mkdir -p /var/log/mdss
sudo chmod 0755 /var/log/mdss
```

---

## 4. Estructura de directorios

### 4.1 Con layout LVM dedicado (recomendado)

Si seguiste el layout de la sección 2.3, `/srv/mdss-offline` ya es un punto de montaje con 300 GiB dedicados:

```bash
df -h /srv/mdss-offline
```

Crear los subdirectorios:

```bash
sudo mkdir -p /srv/mdss-offline/{stage,package/current,backup}
sudo chown -R root:root /srv/mdss-offline
sudo chmod -R 0755 /srv/mdss-offline
```

### 4.2 Sin layout LVM (partición única)

Si todo va en `/`:

```bash
sudo mkdir -p /srv/mdss-offline/{stage,package/current,backup}
sudo mkdir -p /var/log/mdss
sudo chown -R root:root /srv/mdss-offline
sudo chmod -R 0755 /srv/mdss-offline
```

### 4.3 Estructura resultante

```
/srv/mdss-offline/                  ← Raíz del despliegue (LVM: 300 GiB)
├── stage/                          ← ZIPs descargados + checksums
├── package/
│   └── current/                    ← Toolkit extraído (PATH OPERATIVO FIJO)
│       ├── mdss.sh                 ← Script de orquestación
│       ├── mdss.tar                ← Imágenes Docker empaquetadas (~4.3 GiB)
│       ├── .env                    ← Variables de configuración
│       ├── customer.env            ← Overrides del cliente (auto-generado)
│       ├── docker/                 ← Binarios Docker bundled
│       ├── docker-compose.*.yml    ← Definiciones de servicios
│       ├── configurations/         ← Config de la aplicación
│       ├── rabbitmq/               ← Config de RabbitMQ
│       └── webclient/              ← Config de nginx
└── backup/                         ← Backups y evidencias

/etc/mdss/                          ← Configuración persistente (LVM: 60 GiB)
/var/log/mdss/                      ← Logs (LVM: 60 GiB)
```

> **Importante:** Una vez extraído el toolkit en `package/current/`, **no mover ni renombrar ese directorio**. El toolkit resuelve rutas relativas a su ubicación.

---

## 5. Obtención y verificación del toolkit

### 5.1 Transferir el ZIP al host

```bash
export MDSS_VERSION="4.3.1"
export MDSS_TOOLKIT_ZIP="offline-docker-toolkit-${MDSS_VERSION}.zip"
```

**Si la VM tiene internet:**

```bash
cd /srv/mdss-offline/stage
# sudo wget -O "${MDSS_TOOLKIT_ZIP}" "<URL_de_MyOPSWAT>"
```

**Si la VM NO tiene internet:**

```bash
# Desde la máquina con el ZIP:
scp offline-docker-toolkit-4.3.1.zip usuario@<IP_VM>:/tmp/

# En la VM:
sudo mv /tmp/offline-docker-toolkit-4.3.1.zip /srv/mdss-offline/stage/
```

### 5.2 Verificar integridad SHA256

```bash
cd /srv/mdss-offline/stage
sha256sum "${MDSS_TOOLKIT_ZIP}"

# Comparar con el hash de MyOPSWAT:
echo "<HASH_OFICIAL>  ${MDSS_TOOLKIT_ZIP}" | sha256sum -c -
```

Resultado esperado: `offline-docker-toolkit-4.3.1.zip: OK`

> ⚠️ **Si el checksum falla: NO continuar.** Re-transferir el fichero. Un ZIP corrupto producirá imágenes Docker inválidas.

---

## 6. Extracción e inspección del toolkit

### 6.1 Extraer

> **Nota importante:** El ZIP de MDSS 4.3.1 extrae los ficheros **directamente en el directorio destino**, sin crear un subdirectorio con el nombre de la versión. Por eso descomprimimos directamente en `package/current/`.

```bash
export MDSS_HOME="/srv/mdss-offline/package/current"

sudo rm -rf "${MDSS_HOME:?}"/*
cd "${MDSS_HOME}"
sudo unzip "/srv/mdss-offline/stage/${MDSS_TOOLKIT_ZIP}"
```

> ⚠️ **Si redesplegas sobre un directorio existente** (wipe + reinstall), los contextos SELinux se pierden con el `rm -rf`. Hay que re-aplicar `restorecon` después de la extracción (sección 6.4).

### 6.2 Dar permisos de ejecución

```bash
sudo chmod +x ./mdss.sh
sudo chmod +x ./docker/*
```

### 6.3 Inspeccionar el contenido

```bash
echo "=== Script principal ==="
ls -lh mdss.sh
file mdss.sh

echo "=== Imágenes empaquetadas ==="
ls -lh mdss.tar

echo "=== Binarios Docker bundled ==="
ls -lh docker/

echo "=== Docker version ==="
./docker/docker --version
```

### 6.4 SELinux — relabeling para /srv

En RHEL, SELinux etiqueta los ficheros en `/srv` como `var_t`, lo que impide que systemd los ejecute. Esto es el **gotcha más común en RHEL** y no existe en Ubuntu.

```bash
# Aplicar contextos de ejecución persistentes
sudo semanage fcontext -a -t bin_t '/srv/mdss-offline/package/current/mdss\.sh'
sudo semanage fcontext -a -t bin_t '/srv/mdss-offline/package/current/docker(/.*)?'
sudo restorecon -Rv /srv/mdss-offline/package/current
```

Verificar:

```bash
ls -lZ /srv/mdss-offline/package/current/mdss.sh
ls -lZ /srv/mdss-offline/package/current/docker/
```

Resultado esperado: contexto `bin_t` en mdss.sh y en los binarios de docker/.

### 6.5 Verificar que no hay Docker de sistema en conflicto

```bash
which docker 2>/dev/null && echo "⚠️  Docker de sistema detectado" || echo "✅ Sin Docker de sistema"
systemctl is-active docker 2>/dev/null && echo "⚠️  docker.service activo" || echo "✅ Sin docker.service activo"
```

Si hay Docker de sistema:

```bash
sudo systemctl stop docker docker.socket
sudo systemctl disable docker docker.socket
```

---

## 7. Carga de imágenes Docker offline

```bash
cd /srv/mdss-offline/package/current
sudo ./mdss.sh -u load_images
```

**Puede tardar 3-7 minutos.**

Verificar:

```bash
sudo /srv/mdss-offline/package/current/docker/docker images
```

> ⚠️ **Gotcha:** No usar `sudo ./docker/docker` (ruta relativa). Usar la **ruta absoluta**: `sudo /srv/mdss-offline/package/current/docker/docker`. Ver sección [Gotchas](#16-gotchas--lo-que-ninguna-doc-oficial-te-dice).

Resultado esperado: ~57 imágenes con tags de la versión + imágenes de infraestructura (postgres, redis, rabbitmq, mongo).

---

## 8. Arranque de MDSS

```bash
cd /srv/mdss-offline/package/current
sudo ./mdss.sh -c start
```

**Puede tardar 1-3 minutos.**

### 8.1 Verificación completa

```bash
# Estado de MDSS
sudo ./mdss.sh -c status

# Contenedores
sudo /srv/mdss-offline/package/current/docker/docker ps --format "table {{.Names}}\t{{.Status}}" | head -30

# Puertos
sudo ss -ltnp | grep -E ':(80|443)\s'

# Acceso web local
curl -sI http://127.0.0.1/ | head -5
```

### 8.2 Abrir firewalld para la UI

RHEL usa `firewalld` por defecto (no `ufw`):

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

### 8.3 Acceso web

Abrir en un navegador: `http://<IP_de_tu_VM>/`

En la primera conexión, MDSS te pedirá crear el usuario administrador.

---

## 9. Persistencia con systemd

### 9.1 Crear la unidad

```bash
sudo tee /etc/systemd/system/mdss-offline.service > /dev/null <<'EOF'
[Unit]
Description=OPSWAT MetaDefender Storage Security (Offline Docker Toolkit)
Documentation=https://www.opswat.com/docs/mdss
After=network-online.target
Wants=network-online.target
ConditionPathExists=/srv/mdss-offline/package/current/mdss.sh

[Service]
Type=oneshot
RemainAfterExit=yes
User=root
Group=root
WorkingDirectory=/srv/mdss-offline/package/current

ExecStart=/usr/bin/bash /srv/mdss-offline/package/current/mdss.sh -c start
ExecStop=/usr/bin/bash /srv/mdss-offline/package/current/mdss.sh -c stop
ExecReload=/usr/bin/bash /srv/mdss-offline/package/current/mdss.sh -c restart

TimeoutStartSec=1800
TimeoutStopSec=1800

StandardOutput=journal
StandardError=journal
SyslogIdentifier=mdss-offline

[Install]
WantedBy=multi-user.target
EOF
```

### 9.2 Habilitar

```bash
sudo systemctl daemon-reload
sudo systemctl enable mdss-offline.service
systemctl is-enabled mdss-offline.service
```

---

## 10. Validación post-reboot

### 10.1 Reboot controlado

```bash
cd /srv/mdss-offline/package/current
sudo ./mdss.sh -c stop
sync
sudo systemctl reboot
```

### 10.2 Verificación tras reconectar

```bash
sudo systemctl status mdss-offline.service
cd /srv/mdss-offline/package/current
sudo ./mdss.sh -c status
sudo /srv/mdss-offline/package/current/docker/docker ps | head -10
curl -sI http://127.0.0.1/ | head -3
```

---

## 11. Captura de evidencias y línea base

```bash
export EVIDENCE_DIR="/srv/mdss-offline/backup/evidence-$(date +%Y%m%d-%H%M%S)"
sudo mkdir -p "${EVIDENCE_DIR}"

hostnamectl | sudo tee "${EVIDENCE_DIR}/hostnamectl.txt" > /dev/null
uname -a | sudo tee "${EVIDENCE_DIR}/uname.txt" > /dev/null
free -h | sudo tee "${EVIDENCE_DIR}/memory.txt" > /dev/null
df -h | sudo tee "${EVIDENCE_DIR}/disk.txt" > /dev/null
ip -4 addr show | sudo tee "${EVIDENCE_DIR}/network.txt" > /dev/null
getenforce | sudo tee "${EVIDENCE_DIR}/selinux.txt" > /dev/null
sudo ss -ltnp | sudo tee "${EVIDENCE_DIR}/ports.txt" > /dev/null
sudo firewall-cmd --list-all | sudo tee "${EVIDENCE_DIR}/firewall.txt" > /dev/null

cd /srv/mdss-offline/package/current
sudo ./mdss.sh -c status 2>&1 | sudo tee "${EVIDENCE_DIR}/mdss-status.txt" > /dev/null
sudo /srv/mdss-offline/package/current/docker/docker ps -a 2>&1 | sudo tee "${EVIDENCE_DIR}/docker-ps.txt" > /dev/null
sudo /srv/mdss-offline/package/current/docker/docker images 2>&1 | sudo tee "${EVIDENCE_DIR}/docker-images.txt" > /dev/null
sha256sum /srv/mdss-offline/stage/*.zip | sudo tee "${EVIDENCE_DIR}/toolkit-sha256.txt" > /dev/null
systemctl status mdss-offline.service 2>&1 | sudo tee "${EVIDENCE_DIR}/systemd-status.txt" > /dev/null

ls -la "${EVIDENCE_DIR}/"
```

---

## 12. Troubleshooting

### 12.1 `mdss.sh -u load_images` falla

| Síntoma | Causa | Solución |
|---------|-------|----------|
| `No such file or directory` | Nombre del tar difiere | `ls *.tar` y usar el nombre real |
| `invalid tar header` | ZIP corrupto | Re-verificar SHA256, re-transferir |
| `Error processing tar file` | Disco lleno | `df -h /srv/mdss-offline` — liberar espacio |
| `permission denied` | Falta sudo | Ejecutar con `sudo` |

### 12.2 `mdss.sh -c start` falla

| Síntoma | Causa | Solución |
|---------|-------|----------|
| `Permission denied` | Falta `chmod +x` | `sudo chmod +x mdss.sh` |
| `bad interpreter` | Fin de línea Windows | `sudo sed -i 's/\r$//' mdss.sh` |

Diagnóstico en modo debug:

```bash
sudo bash -x ./mdss.sh -c start 2>&1 | head -100
```

### 12.3 Systemd falla con 203/EXEC

**Este es el problema más habitual en RHEL.** Causa: SELinux bloqueando la ejecución desde `/srv`.

**Aparece en dos escenarios:**
1. **Primera instalación** — los ficheros extraídos heredan contexto `var_t`.
2. **Redespliegue o upgrade** — tras `rm -rf` + nuevo `unzip`, los contextos SELinux se pierden aunque se hayan configurado antes con `semanage fcontext`.

Diagnóstico:

```bash
sudo journalctl -xeu mdss-offline.service --no-pager | tail -30
sudo ausearch -m avc -ts recent
ls -lZ /srv/mdss-offline/package/current/mdss.sh
```

Solución:

```bash
sudo semanage fcontext -a -t bin_t '/srv/mdss-offline/package/current/mdss\.sh'
sudo semanage fcontext -a -t bin_t '/srv/mdss-offline/package/current/docker(/.*)?'
sudo restorecon -Rv /srv/mdss-offline/package/current
```

> Si las reglas de `semanage fcontext` ya existen (por una instalación anterior), `restorecon` solo es suficiente. El `-a` dará error "already defined" — se puede ignorar o usar `-m` (modify) en su lugar.

### 12.4 Contenedores en Restarting o Exited

```bash
sudo /srv/mdss-offline/package/current/docker/docker ps -a
sudo /srv/mdss-offline/package/current/docker/docker logs <NOMBRE_CONTENEDOR> --tail 100
```

| Contenedor | Causa típica | Solución |
|-----------|-------------|----------|
| PostgreSQL | Permisos en data dir | `sudo chown -R 999:999 <path>` |
| RabbitMQ | Hostname cambió | Limpiar data de RabbitMQ y reiniciar |
| Cualquiera | OOM killed | `dmesg \| grep -i oom` — verificar RAM |

### 12.5 UI no accesible

```bash
curl -sI http://127.0.0.1/ | head -5
sudo ss -ltnp | grep -E ':(80|443)\s'
sudo firewall-cmd --list-all
```

| Resultado | Causa | Solución |
|-----------|-------|----------|
| OK local, falla remoto | firewalld | `sudo firewall-cmd --permanent --add-service=http && sudo firewall-cmd --reload` |
| Connection refused local | Contenedor web caído | Ver logs del contenedor frontend |

### 12.6 Error de logs: `/var/log/mdss/` no existe

```bash
sudo mkdir -p /var/log/mdss
sudo chmod 0755 /var/log/mdss
```

### 12.7 Recopilar información para soporte OPSWAT

```bash
SUPPORT_DIR="/tmp/mdss-support-$(date +%Y%m%d-%H%M%S)"
mkdir -p "${SUPPORT_DIR}"

cd /srv/mdss-offline/package/current
uname -a > "${SUPPORT_DIR}/system.txt"
free -h >> "${SUPPORT_DIR}/system.txt"
df -h >> "${SUPPORT_DIR}/system.txt"
getenforce >> "${SUPPORT_DIR}/system.txt"

sudo ./mdss.sh -c status > "${SUPPORT_DIR}/mdss-status.txt" 2>&1
sudo /srv/mdss-offline/package/current/docker/docker ps -a > "${SUPPORT_DIR}/docker-ps.txt" 2>&1

for c in $(sudo /srv/mdss-offline/package/current/docker/docker ps -a --format '{{.Names}}'); do
  sudo /srv/mdss-offline/package/current/docker/docker logs "$c" --tail 500 > "${SUPPORT_DIR}/logs-${c}.txt" 2>&1
done

sudo journalctl -u mdss-offline --no-pager -n 500 > "${SUPPORT_DIR}/journal.txt" 2>&1
sudo ausearch -m avc -ts recent > "${SUPPORT_DIR}/selinux-avc.txt" 2>&1

tar czf "${SUPPORT_DIR}.tar.gz" -C /tmp "$(basename ${SUPPORT_DIR})"
echo "Paquete de soporte: ${SUPPORT_DIR}.tar.gz"
```

---

## 13. Hardening básico para PoC

### 13.1 SELinux — mantener en Enforcing

```bash
getenforce
# Debe ser: Enforcing
```

**Nunca** poner `setenforce 0` ni editar `/etc/selinux/config` para desactivar SELinux. Esta guía incluye todos los relabeling necesarios.

### 13.2 Firewall (firewalld)

```bash
sudo firewall-cmd --list-all

# Verificar que solo están abiertos los servicios necesarios:
# ssh, http, https (y dhcpv6-client si procede)
```

Para eliminar servicios no necesarios:

```bash
sudo firewall-cmd --permanent --remove-service=cockpit  # Si no usas cockpit
sudo firewall-cmd --reload
```

### 13.3 SSH

```bash
sudo sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo systemctl reload sshd
```

### 13.4 Logging — retención de journald

```bash
sudo mkdir -p /etc/systemd/journald.conf.d
sudo tee /etc/systemd/journald.conf.d/mdss.conf > /dev/null <<'EOF'
[Journal]
SystemMaxUse=2G
SystemKeepFree=1G
MaxRetentionSec=30day
Compress=yes
EOF

sudo systemctl restart systemd-journald
```

### 13.5 Integridad de binarios

```bash
cd /srv/mdss-offline/package/current
sha256sum mdss.sh docker/* | sudo tee /srv/mdss-offline/backup/binaries-sha256.txt > /dev/null
```

### 13.6 Backup de configuración

```bash
sudo tar czf /srv/mdss-offline/backup/config-$(date +%Y%m%d).tar.gz \
  /etc/systemd/system/mdss-offline.service \
  /etc/sysctl.d/99-mdss.conf \
  /etc/security/limits.d/99-mdss.conf \
  /srv/mdss-offline/package/current/.env \
  /srv/mdss-offline/package/current/customer.env \
  2>/dev/null
```

---

## 14. Operación diaria

### 14.1 Path operativo fijo

**Siempre** operar desde:

```bash
cd /srv/mdss-offline/package/current
```

### 14.2 Comandos esenciales

| Acción | Comando |
|--------|---------|
| Ver estado | `sudo ./mdss.sh -c status` |
| Arrancar | `sudo ./mdss.sh -c start` |
| Parar | `sudo ./mdss.sh -c stop` |
| Reiniciar | `sudo ./mdss.sh -c restart` |
| Ver contenedores | `sudo /srv/mdss-offline/package/current/docker/docker ps` |
| Ver logs | `sudo /srv/mdss-offline/package/current/docker/docker logs <NOMBRE> --tail 100` |
| Ver imágenes | `sudo /srv/mdss-offline/package/current/docker/docker images` |

### 14.3 Apagado limpio

```bash
cd /srv/mdss-offline/package/current
sudo ./mdss.sh -c stop
sync
sudo systemctl poweroff   # o reboot
```

### 14.4 Monitorización rápida

```bash
echo "=== MDSS Health Check — $(date) ==="
cd /srv/mdss-offline/package/current
sudo ./mdss.sh -c status
echo "--- Contenedores con problemas ---"
sudo /srv/mdss-offline/package/current/docker/docker ps -a --filter "status=exited" --filter "status=restarting" --format "{{.Names}}: {{.Status}}"
echo "--- Recursos ---"
free -h | grep Mem
df -h /srv/mdss-offline /var/log/mdss /etc/mdss 2>/dev/null
echo "--- SELinux ---"
getenforce
echo "--- Puertos ---"
sudo ss -ltnp | grep -E ':(80|443)\s'
```

---

## 15. Upgrade path

### 15.1 Procedimiento

```bash
export NEW_VERSION="4.4.0"
export NEW_ZIP="offline-docker-toolkit-${NEW_VERSION}.zip"

# 1. Backup
sudo cp -a /srv/mdss-offline/package/current /srv/mdss-offline/backup/package-$(date +%Y%m%d)
sudo cp /srv/mdss-offline/package/current/customer.env /srv/mdss-offline/backup/customer.env.$(date +%Y%m%d)

# 2. Parar
cd /srv/mdss-offline/package/current
sudo ./mdss.sh -c stop

# 3. Extraer nueva versión
sudo rm -rf /srv/mdss-offline/package/current/*
cd /srv/mdss-offline/package/current
sudo unzip "/srv/mdss-offline/stage/${NEW_ZIP}"
sudo chmod +x ./mdss.sh ./docker/*

# 4. Re-aplicar SELinux contexts
sudo restorecon -Rv /srv/mdss-offline/package/current

# 5. Restaurar customer.env
sudo cp /srv/mdss-offline/backup/customer.env.$(date +%Y%m%d) /srv/mdss-offline/package/current/customer.env

# 6. Cargar nuevas imágenes y arrancar
sudo ./mdss.sh -u load_images
sudo ./mdss.sh -c start

# 7. Verificar
sudo ./mdss.sh -c status
curl -sI http://127.0.0.1/ | head -3
```

> ⚠️ **En RHEL, siempre re-aplicar `restorecon` después de extraer ficheros nuevos en `/srv`.** Tras un `rm -rf` + `unzip`, los contextos SELinux se pierden. Sin `restorecon`, systemd fallará con 203/EXEC (ver sección 12.3).

> ⚠️ **`customer.env` es CRÍTICO.** Contiene `POSTGRES_PASSWORD`, `POSTGRES_SUPERUSER_PASSWORD` y `POSTGRESQL_URL` generadas automáticamente en la primera instalación. Sin este fichero, una reinstalación creará passwords nuevas incompatibles con los datos existentes en el volumen PostgreSQL, dejando la base de datos inaccesible.

### 15.2 Rollback

```bash
cd /srv/mdss-offline/package/current
sudo ./mdss.sh -c stop
sudo rm -rf /srv/mdss-offline/package/current/*
sudo cp -a /srv/mdss-offline/backup/package-<FECHA>/* /srv/mdss-offline/package/current/
sudo restorecon -Rv /srv/mdss-offline/package/current
sudo ./mdss.sh -u load_images
sudo ./mdss.sh -c start
```

---

## 16. Gotchas — lo que ninguna doc oficial te dice

### G1. SELinux en `/srv` → systemd falla con 203/EXEC

**El gotcha #1 en RHEL.** SELinux etiqueta ficheros en `/srv` como `var_t`. Systemd no puede ejecutar binarios con ese contexto. El error típico en `journalctl` es `code=exited, status=203/EXEC`.

**Solución:** `semanage fcontext` + `restorecon` (ver sección 6.4). Hay que re-aplicarlo después de cada upgrade o extracción de toolkit.

### G2. `sudo ./docker/docker` → command not found

Igual que en Ubuntu: `sudo` con ruta relativa falla. Usar siempre la ruta absoluta:

```bash
sudo /srv/mdss-offline/package/current/docker/docker images
```

### G3. `/var/log/mdss/` no existe

`mdss.sh` intenta escribir logs ahí pero no crea el directorio. Si usas layout LVM, el punto de montaje ya existe pero puede estar vacío. Sin LVM, hay que crearlo manualmente.

### G4. Redirección `>` a directorio root → Permission denied

Usar `| sudo tee` en lugar de `>`:

```bash
hostnamectl | sudo tee /dir/file.txt > /dev/null
```

### G5. HTTPS desactivado por defecto

El primer arranque muestra `HTTPS is not active`. Para PoC interna es aceptable. Para producción, configurar TLS.

### G6. firewalld ≠ ufw

En RHEL se usa `firewall-cmd`, no `ufw`. Los comandos no son intercambiables:

| Ubuntu (ufw) | RHEL (firewalld) |
|--------------|-----------------|
| `sudo ufw allow 80/tcp` | `sudo firewall-cmd --permanent --add-service=http` |
| `sudo ufw enable` | `sudo firewall-cmd --reload` |
| `sudo ufw status` | `sudo firewall-cmd --list-all` |

### G7. `ausearch` es tu amigo para SELinux

Si algo falla y sospechas de SELinux:

```bash
sudo ausearch -m avc -ts recent
```

Esto muestra los bloqueos de SELinux recientes. Busca la línea `scontext=` y `tcontext=` para entender qué se bloqueó.

### G8. Docker y firewalld

Docker modifica iptables directamente y puede bypasear reglas de firewalld. Para PoC es aceptable. Para producción, investigar la opción `--iptables=false` de Docker o la integración nativa de firewalld con Docker.

### G9. Layout LVM = tu seguro de vida

Con particiones dedicadas, un volumen que se llena no tumba el SO. Si `/srv/mdss-offline` se llena de imágenes Docker, `/` sigue operativo. Si `/var/log/mdss` crece descontrolado, tampoco afecta al toolkit. Merece la planificación extra al crear la VM.

---

## 17. Referencias

- [Documentación oficial MDSS — Instalación offline Linux](https://www.opswat.com/docs/mdss/installation/linux-offline-installation)
- [Documentación oficial MDSS — Requisitos del sistema](https://www.opswat.com/docs/mdss/getting-started/general-system-requirements)
- [Portal MyOPSWAT — Descargas y licencias](https://my.opswat.com/)
- [Red Hat — Gestión de SELinux](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/using_selinux/)
- [Red Hat — firewalld](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/9/html/configuring_firewalls_and_packet_filters/)
- [Guía hermana para Ubuntu LTS](https://github.com/pedrohaoa/mdss-offline-ubuntu)

---

## Licencia

Este documento se distribuye bajo [MIT License](LICENSE).

No tiene afiliación oficial con OPSWAT. MetaDefender y MDSS son marcas registradas de OPSWAT, Inc.

---

> **Mantenido por:** [@pedrohaoa](https://github.com/pedrohaoa)
>
> **Repo:** [mdss-offline-rhel](https://github.com/pedrohaoa/mdss-offline-rhel)
>
> **Última versión probada:** RHEL 9.7 (Plow), MDSS 4.3.1, Offline Docker Toolkit, marzo 2026.
>
> **Guía hermana:** [mdss-offline-ubuntu](https://github.com/pedrohaoa/mdss-offline-ubuntu) — misma guía adaptada a Ubuntu LTS.
>
> **Contribuciones bienvenidas** — abre un issue o un PR si encuentras errores o tienes mejoras.
