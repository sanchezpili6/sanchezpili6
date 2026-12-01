# Mover KOF a kof.sanchezpili.com y poner la página personal en sanchezpili.com

Estos pasos suponen que el droplet usa **nginx**. Si KOF corre con otra cosa (Caddy, Apache, Docker con su propio proxy), avísame y los adapto.

Reemplaza `TU_IP` por la IP del droplet y `usuario` por tu usuario de SSH.

## 1. DNS: crear el subdominio

Donde administras el dominio (DigitalOcean → Networking → Domains, o tu registrador):

| Tipo | Nombre | Valor | TTL |
| --- | --- | --- | --- |
| A | `kof` | TU_IP | 3600 |
| A | `www` | TU_IP | 3600 (si no existe ya) |

Opcional, para Funga y Looms más adelante: un registro `A` con nombre `*` → TU_IP. Así cualquier subdominio nuevo apunta al droplet sin volver a tocar el DNS.

Comprueba que ya resuelve (puede tardar unos minutos):

```bash
dig +short kof.sanchezpili.com
```

## 2. Pasar KOF a su subdominio

Entra al droplet y busca la configuración actual:

```bash
ssh usuario@TU_IP
ls /etc/nginx/sites-enabled/
grep -rn "server_name" /etc/nginx/sites-enabled/
```

Abre el archivo que tiene `server_name sanchezpili.com` (es el de KOF) y respáldalo antes de cambiar nada:

```bash
sudo cp /etc/nginx/sites-available/ARCHIVO_DE_KOF /etc/nginx/sites-available/ARCHIVO_DE_KOF.bak
sudo nano /etc/nginx/sites-available/ARCHIVO_DE_KOF
```

Cambia **solo** las líneas `server_name` (puede haber dos: la del puerto 80 y la del 443):

```nginx
server_name kof.sanchezpili.com;
```

Si certbot ya había agregado líneas `ssl_certificate` para sanchezpili.com, déjalas por ahora; el paso 4 las actualiza.

## 3. Subir la página personal

Desde tu computadora, en la raíz del repo `sanchezpili6`. Solo se sube el contenido de `site/`, sin `deploy/`; el `README.md` y `cv/` se quedan fuera:

```bash
ssh usuario@TU_IP 'sudo mkdir -p /var/www/sanchezpili && sudo chown $USER /var/www/sanchezpili'
rsync -av --delete --exclude deploy --exclude .DS_Store site/ usuario@TU_IP:/var/www/sanchezpili/
scp site/deploy/sanchezpili.com.conf usuario@TU_IP:/tmp/
```

(Las comillas simples en el primer comando hacen que `$USER` sea tu usuario en el droplet, no el de tu Mac.)

En el droplet:

```bash
sudo mv /tmp/sanchezpili.com.conf /etc/nginx/sites-available/sanchezpili.com
sudo ln -s /etc/nginx/sites-available/sanchezpili.com /etc/nginx/sites-enabled/
sudo nginx -t          # debe decir "syntax is ok"
sudo systemctl reload nginx
```

## 4. Certificados HTTPS

```bash
sudo certbot --nginx -d sanchezpili.com -d www.sanchezpili.com -d kof.sanchezpili.com
```

Elige la opción de redirigir HTTP → HTTPS.

## 5. Verificar

- https://sanchezpili.com → página personal
- https://kof.sanchezpili.com → KOF funcionando igual que antes (prueba la conversión de PDF y el DOF)
- Los botones de descarga del CV bajan los PDFs

**Importante:** avísale a tu papá de la nueva dirección o, mejor, actualiza el marcador en su Kobo. Si quieres, se puede dejar una redirección de rutas viejas de KOF hacia el subdominio. Para eso dime qué rutas usa (por ejemplo `/dof`, `/convertir`).

## Si algo sale mal

```bash
sudo cp /etc/nginx/sites-available/ARCHIVO_DE_KOF.bak /etc/nginx/sites-available/ARCHIVO_DE_KOF
sudo rm /etc/nginx/sites-enabled/sanchezpili.com
sudo nginx -t && sudo systemctl reload nginx
```

Con eso KOF vuelve a quedar como estaba.
