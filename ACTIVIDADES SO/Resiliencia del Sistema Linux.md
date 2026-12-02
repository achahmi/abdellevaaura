# Resiliencia del Sistema Linux - Copias de seguridad de PhishGuard

## 1. Objetivo e inventario

El objetivo de esta práctica es proteger los datos de mi proyecto final PhishGuard mediante la estrategia 3-2-1. He elegido Restic porque permite cifrar las copias con AES-256 y guardar únicamente los bloques nuevos que no están ya en el repositorio. Para automatizar las copias utilizaré systemd timers.

La entrega es individual. Esta documentación recoge el procedimiento previsto y deja las evidencias pendientes hasta realizar las pruebas.

| Datos | Ruta prevista | Frecuencia | Prioridad | Destino |
|---|---|---|---|---|
| Web | /var/www/html | Diaria | Alta | Servidor BACKUP + USB semanal |
| Backend Flask | /opt/phishguard (confirmar ruta real) | Diaria | Alta | Servidor BACKUP + USB semanal |
| Nginx | /etc/nginx | Diaria | Alta | Servidor BACKUP + USB semanal |
| Base de datos | /var/backups/mysql (exportación SQL) | Diaria | Crítica | Servidor BACKUP + USB semanal |
| MySQL | /etc/mysql | Diaria | Alta | Servidor BACKUP + USB semanal |
| DNS y DHCP | /etc/dnsmasq.conf y /etc/dnsmasq.d | Diaria | Alta | Servidor BACKUP + USB semanal |

Las rutas y servicios se deben ajustar a lo que realmente esté desplegado. Si existen certificados TLS o unidades propias de Flask, también se deben incluir sus rutas reales.

### Estrategia 3-2-1

```mermaid
flowchart TD
    A["Producción: WEB, MySQL y DNS"] -->|"Restic por SFTP · diario a las 02:00"| B["Servidor BACKUP: repositorios cifrados"]
    B -->|"Copia semanal con Restic"| C["USB externo cifrado"]
    C --> D["Desconectado y guardado fuera de sitio"]
```

La primera copia son los datos originales, la segunda se guarda en el servidor de backups y la tercera en un USB independiente que se desconecta y se guarda fuera de sitio. Si las máquinas virtuales comparten disco físico, esto no equivale a disponer de discos independientes. El cifrado tampoco hace que una copia sea inmutable.

## 2. Preparación del servidor BACKUP (pasos 1 y 2)

En el servidor de copias instalo SSH, creo un usuario dedicado y preparo los directorios para cada máquina.

```bash
sudo -i
apt update
apt install openssh-server -y
systemctl enable --now ssh
adduser backup
mkdir -p /srv/backups/{web,bbdd,dns}
chown -R backup:backup /srv/backups
chmod -R 700 /srv/backups
ls -l /srv/backups
ip -br a
```

**📸 Captura 1: directorios creados e IP del servidor BACKUP**

<img width="717" height="113" alt="image" src="https://github.com/user-attachments/assets/c56dc0dc-22ec-4f6d-9443-023c357966d7" />


## 3. Instalación y configuración de Restic (pasos 3 a 6)

En el servidor WEB instalo Restic y configuro el acceso SSH con una clave dedicada para que la copia pueda ejecutarse sin intervención manual. La IP 10.10.10.40 es un ejemplo y se sustituirá por la real.

```bash
sudo -i
apt update
apt install restic openssh-client -y
restic version
ssh-keygen -t ed25519
ssh-copy-id backup@10.10.10.40
ssh backup@10.10.10.40
exit
mkdir -p /root/.restic
chmod 700 /root/.restic
nano /root/.restic/password
chmod 600 /root/.restic/password
ls -l /root/.restic/password
```

La contraseña queda protegida con permisos 600 y no se incluye en el script ni en GitHub. Se guarda otra copia de la contraseña en un lugar seguro independiente.

**📸 Captura 2: permisos 600 del archivo de contraseña (sin mostrar su contenido)**

> [Insertar captura 2 aquí]

Inicializo el repositorio cifrado en el servidor BACKUP.

```bash
export RESTIC_REPOSITORY=sftp:backup@10.10.10.40:/srv/backups/web
export RESTIC_PASSWORD_FILE=/root/.restic/password
restic init
```

**📸 Captura 3: resultado de restic init**

> [Insertar captura 3 aquí]

## 4. Primera copia e incremental (pasos 7 a 11)

Compruebo las rutas reales de la web y creo un archivo de prueba que podré eliminar sin afectar a la aplicación.

```bash
ls /var/www/
ls /etc/nginx/
ls /opt/
mkdir -p /var/www/html/backup-test
echo "PhishGuard - Prueba de recuperacion" > /var/www/html/backup-test/prueba.txt
cat /var/www/html/backup-test/prueba.txt
restic backup /var/www/html /etc/nginx
restic snapshots
```

Si Flask está en otro directorio, añadiré esa misma ruta a todas las copias y al script.

**📸 Captura 4: salida de la primera copia completa**

> [Insertar captura 4 aquí]

Modifico el archivo para comprobar que Restic no necesita volver a almacenar todos los datos.

```bash
echo "Segunda version de PhishGuard" >> /var/www/html/backup-test/prueba.txt
restic backup /var/www/html /etc/nginx
```

**📸 Captura 5: segunda copia incremental, mostrando Added to the repository**

> [Insertar captura 5 aquí]

Compararé la cantidad de datos añadidos en ambas ejecuciones para comprobar la deduplicación.

```bash
restic snapshots
```

**📸 Captura 6 (obligatoria): listado de los dos snapshots**

> [Insertar captura 6 aquí]

## 5. Automatización y retención (pasos 12 a 16)

Creo el archivo /usr/local/bin/proyecto-backup.sh con el siguiente contenido:

```bash
#!/bin/bash
set -euo pipefail

export RESTIC_REPOSITORY="sftp:backup@10.10.10.40:/srv/backups/web"
export RESTIC_PASSWORD_FILE="/root/.restic/password"

echo "Iniciando copia de seguridad"
/usr/bin/restic backup /var/www/html /etc/nginx

echo "Aplicando politica de retencion"
/usr/bin/restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune

echo "Comprobando integridad"
/usr/bin/restic check

echo "Copia de seguridad finalizada correctamente"
```

La política conserva hasta 7 copias diarias, 4 semanales y 6 mensuales según los períodos disponibles. Las copias que coinciden entre períodos no se duplican. 

```bash
chmod 700 /usr/local/bin/proyecto-backup.sh
/usr/local/bin/proyecto-backup.sh
```

**📸 Captura 7: ejecución correcta del script**

> [Insertar captura 7 aquí]

Creo /etc/systemd/system/proyecto-backup.service:

```ini
[Unit]
Description=Copia de seguridad de PhishGuard
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
User=root
ExecStart=/usr/local/bin/proyecto-backup.sh
```

Creo /etc/systemd/system/proyecto-backup.timer:

```ini
[Unit]
Description=Copia diaria de PhishGuard

[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
Unit=proyecto-backup.service

[Install]
WantedBy=timers.target
```

El temporizador ejecuta la copia diariamente a las 02:00. Persistent=true permite recuperar una ejecución pendiente tras un apagado.

```bash
systemctl daemon-reload
systemctl enable --now proyecto-backup.timer
systemctl list-timers --all
```

**📸 Captura 8 (obligatoria): listado de timers con la próxima ejecución**

> [Insertar captura 8 aquí]

```bash
systemctl start proyecto-backup.service
journalctl -u proyecto-backup.service -n 50 --no-pager
```

**📸 Captura 9: logs del servicio mostrando la ejecución correcta**

> [Insertar captura 9 aquí]

## 6. Prueba de recuperación (pasos 17 a 21)

Para simular una pérdida de datos, guardo primero la huella SHA-256 del archivo de prueba y después lo elimino. Antes de hacerlo compruebo que la última copia contiene el archivo y evito ejecutar nuevas copias durante la prueba.

```bash
sha256sum /var/www/html/backup-test/prueba.txt | cut -d ' ' -f1 > /root/prueba.sha256
cat /var/www/html/backup-test/prueba.txt
rm /var/www/html/backup-test/prueba.txt
ls -la /var/www/html/backup-test/
```

**📸 Captura 10: directorio vacío después de eliminar el archivo**

> [Insertar captura 10 aquí]

Restauro la copia en un directorio temporal para no sobrescribir los datos de producción.

```bash
mkdir -m 700 /tmp/restore_test
restic restore latest --target /tmp/restore_test/
ls -l /tmp/restore_test/var/www/html/backup-test/
cat /tmp/restore_test/var/www/html/backup-test/prueba.txt
sha256sum /tmp/restore_test/var/www/html/backup-test/prueba.txt | cut -d ' ' -f1 > /root/restaurado.sha256
diff /root/prueba.sha256 /root/restaurado.sha256 && echo "INTEGRIDAD CORRECTA"
```

Si aparece INTEGRIDAD CORRECTA, el archivo recuperado tiene exactamente el mismo contenido que antes de borrarlo.

**📸 Captura 11 (obligatoria): archivo recuperado en /tmp/restore_test/, contenido y comprobación SHA-256**

> [Insertar captura 11 aquí]

Finalmente compruebo que el repositorio no presenta errores.

```bash
restic check --read-data
```

**📸 Captura 12: comprobación de integridad del repositorio**

> [Insertar captura 12 aquí]

Resultado de la restauración: [Completar después de realizar la prueba]

## 7. Copias de MySQL y DNS (pasos 22 y 23)

En las máquinas que tengan estos servicios instalados repetiré la configuración de Restic y SSH, utilizando repositorios separados.

Para MySQL utilizo una exportación SQL en lugar de copiar directamente los archivos de una base de datos en funcionamiento.

```bash
export RESTIC_REPOSITORY=sftp:backup@10.10.10.40:/srv/backups/bbdd
export RESTIC_PASSWORD_FILE=/root/.restic/password
restic init
umask 077
mkdir -p /var/backups/mysql
mysqldump -u root -p --single-transaction --all-databases --routines --events > /var/backups/mysql/phishguard.sql
chmod 600 /var/backups/mysql/phishguard.sql
restic backup /var/backups/mysql /etc/mysql
```

Para automatizar la exportación utilizaré autenticación local o un archivo /root/.my.cnf protegido con permisos 600, sin publicar las credenciales. Adaptaré el script y los timers anteriores. La exportación debe finalizar correctamente antes de iniciar Restic.

Para DNS y DHCP, si utilizamos dnsmasq:

```bash
export RESTIC_REPOSITORY=sftp:backup@10.10.10.40:/srv/backups/dns
export RESTIC_PASSWORD_FILE=/root/.restic/password
restic init
restic backup /etc/dnsmasq.conf /etc/dnsmasq.d
```

Reutilizaré el servicio y el temporizador con el script adaptado a sus rutas.

Estado de estos servicios y copias: [Completar según lo realmente desplegado]

## 8. Copia externa y cumplimiento del 3-2-1 (paso 24)

En el servidor BACKUP conectaré un USB físico con almacenamiento independiente. Primero identifico el dispositivo mediante lsblk; /dev/sdb1 es solo un ejemplo. Debe estar previamente formateado.

```bash
lsblk -f
mkdir -p /mnt/usb
mount /dev/sdb1 /mnt/usb
mountpoint /mnt/usb
apt install restic -y
restic -r /mnt/usb/phishguard init
restic -r /mnt/usb/phishguard backup /srv/backups
restic -r /mnt/usb/phishguard snapshots
restic -r /mnt/usb/phishguard check --read-data
```

La copia se realiza sin escrituras ni purgados simultáneos en los repositorios de origen. Se conserva de forma segura la contraseña del USB y la de cada repositorio original. En las siguientes semanas se reutiliza el repositorio del USB sin repetir init.

**📸 Captura 13: snapshot almacenado en el dispositivo externo**

> [Insertar captura 13 aquí]

```bash
umount /mnt/usb
```

Una vez desmontado, desconecto el USB y lo guardo fuera de sitio. Para recuperar los datos desde ese USB, primero se restauran los repositorios originales en una ubicación aislada y después se abren con sus respectivas contraseñas.

## 9. Conclusión

Con esta configuración pretendo tener las copias de seguridad cifradas, automatizadas y separadas de los servicios originales. La prueba de restauración permite comprobar si los datos se pueden recuperar realmente y la copia externa protege frente a la pérdida del servidor.

Resultado final: [Completar tras realizar las pruebas, indicando los problemas encontrados y si se ha cumplido realmente la estrategia 3-2-1]

La parte opcional de LUKS2 no se incluye en esta práctica. Los archivos de configuración y scripts deberán entregarse también como archivos independientes si lo pide el profesor. No se subirán contraseñas, claves privadas ni bases de datos reales a GitHub.
