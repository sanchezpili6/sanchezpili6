# Mover KOF a kof.sanchezpili.com y poner la página personal en sanchezpili.com

Cómo está el droplet hoy (`ubuntu-s-1vcpu-2gb-nyc3`, Ubuntu, usuario `root`):

- **nginx en el host** escucha 80 y 443. Solo tiene un sitio: `/etc/nginx/sites-enabled/kof`, con `server_name sanchezpili.com www.sanchezpili.com` y el certificado `/etc/letsencrypt/live/sanchezpili.com/`.
- **KOF corre en Docker** (`/opt/kof`, docker compose). `kof-frontend-1` publica `127.0.0.1:3000` y su propio nginx manda `/api/` al contenedor `kof-backend-1` (uvicorn, puerto 8000 interno).
- Para mover KOF **solo cambia el nginx del host**; los contenedores no se tocan.

Reemplaza `TU_IP` por la **Public IPv4** del droplet (la que da `dig +short sanchezpili.com`).

## 0. ¿KOF tiene el dominio escrito en el código? (revisado: no)

Revisado en el repo de KOF: el frontend llama a la API con la ruta relativa `/api` y el backend no tiene el dominio en CORS (solo localhost, que no aplica porque todo es mismo origen). **No hay que reconstruir los contenedores.**

Dos consecuencias del cambio de dominio:

- La sesión de KOF se guarda en `localStorage`, que es por dominio. En `kof.sanchezpili.com` tu papá tendrá que **iniciar sesión una vez más**.
- Las rutas viejas de la app (`/dof`, `/profile`, `/login`) y `/api/...` redirigen al subdominio desde `sanchezpili.com.conf`. La raíz `/` ya no, porque ahí vive la página personal.

## 1. DNS: crear el subdominio

En Namecheap → Domain List → `sanchezpili.com` → Advanced DNS (hecho el 2026-12-02):

| Tipo | Nombre | Valor | TTL |
| --- | --- | --- | --- |
| A | `kof` | TU_IP | 3600 |
| A | `www` | TU_IP | 3600 (si no existe ya) |

Opcional, para Funga y Looms más adelante: un registro `A` con nombre `*` → TU_IP.

Desde tu Mac, espera a que los dos respondan con TU_IP antes de seguir (certbot falla si no):

```bash
dig +short kof.sanchezpili.com
dig +short www.sanchezpili.com
```

## 2. Subir los archivos

Desde tu Mac, en la raíz del repo `sanchezpili6`. Solo se sube el contenido de `site/` (sin `deploy/`); el `README.md` y `cv/` se quedan fuera:

```bash
ssh root@TU_IP 'mkdir -p /var/www/sanchezpili'
rsync -av --delete --exclude deploy --exclude .DS_Store site/ root@TU_IP:/var/www/sanchezpili/
scp site/deploy/sanchezpili.com.conf site/deploy/kof.sanchezpili.com.conf root@TU_IP:/tmp/
```

Esto todavía no cambia nada de lo que está en línea.

## 3. Cambiar nginx (KOF se cae ~1 minuto, hasta el paso 4)

En el droplet. Primero el respaldo, **fuera** de `sites-enabled` para que nginx no lo cargue:

```bash
readlink -f /etc/nginx/sites-enabled/kof        # debe decir /etc/nginx/sites-available/kof
cp /etc/nginx/sites-available/kof /root/kof.nginx.bak
```

Reemplaza la config de KOF y activa la de la página:

```bash
mv /tmp/kof.sanchezpili.com.conf /etc/nginx/sites-available/kof
mv /tmp/sanchezpili.com.conf /etc/nginx/sites-available/sanchezpili.com
ln -s /etc/nginx/sites-available/sanchezpili.com /etc/nginx/sites-enabled/
nginx -t && systemctl reload nginx
```

`nginx -t` debe decir `syntax is ok` y `test is successful`. Si falla, no recarga y lo que está en línea sigue igual; ve a "Si algo sale mal".

Comprueba por HTTP (todavía sin certificado):

```bash
curl -sI -H "Host: kof.sanchezpili.com" http://127.0.0.1 | head -1     # 200
curl -sI -H "Host: sanchezpili.com" http://127.0.0.1 | head -1         # 200
```

## 4. Certificados HTTPS

Amplía el certificado que ya existe para que también cubra `kof`:

```bash
certbot --nginx --cert-name sanchezpili.com -d sanchezpili.com -d www.sanchezpili.com -d kof.sanchezpili.com
```

Si pregunta, elige redirigir HTTP → HTTPS. Certbot agrega los bloques 443 a los dos archivos y recarga nginx.

Comprueba que la renovación automática sigue bien:

```bash
certbot renew --dry-run
```

## 5. Verificar

- https://sanchezpili.com → página personal
- https://www.sanchezpili.com → página personal
- https://kof.sanchezpili.com → KOF igual que antes (prueba convertir un PDF/epub y el DOF)
- Los botones de descarga del CV bajan los PDFs
- https://sanchezpili.com/dof redirige a `https://kof.sanchezpili.com/dof` (igual `/api/...`)

Luego: actualiza el marcador de la Kobo de tu papá a `https://kof.sanchezpili.com`.

## Si algo sale mal

En el droplet, esto deja KOF exactamente como estaba (el certificado ampliado sigue sirviendo para `sanchezpili.com`):

```bash
rm /etc/nginx/sites-enabled/sanchezpili.com
cp /root/kof.nginx.bak /etc/nginx/sites-available/kof
nginx -t && systemctl reload nginx
```

## 6. Despliegue automático (GitHub Actions)

Con esto, cada push a `main` que cambie algo en `site/` (fuera de `site/deploy/`) sube el sitio solo. El workflow está en `.github/workflows/deploy-site.yml`. Hazlo **después** de que los pasos 1–5 funcionen.

Las configs de nginx no se despliegan solas: si cambias un `.conf`, aplícalo a mano como en el paso 3.

### 6.1 En el droplet: usuario que solo puede escribir el sitio

```bash
adduser --disabled-password --gecos "" deploy
chown -R deploy:deploy /var/www/sanchezpili
install -d -m 700 -o deploy -g deploy /home/deploy/.ssh
which rsync || apt-get install -y rsync
```

### 6.2 En tu Mac: llave solo para el deploy

```bash
ssh-keygen -t ed25519 -f ~/.ssh/sanchezpili_deploy -C "github-actions-deploy" -N ""
```

Pasa la llave **pública** al usuario `deploy`:

```bash
cat ~/.ssh/sanchezpili_deploy.pub | ssh root@104.236.198.124 'cat >> /home/deploy/.ssh/authorized_keys && chown deploy:deploy /home/deploy/.ssh/authorized_keys && chmod 600 /home/deploy/.ssh/authorized_keys'
```

Pruébala (debe entrar sin pedir contraseña):

```bash
ssh -i ~/.ssh/sanchezpili_deploy deploy@104.236.198.124 'ls /var/www/sanchezpili'
```

### 6.3 En GitHub: tres secrets

Repo `sanchezpili6` → Settings → Secrets and variables → Actions → New repository secret:

| Nombre | Valor |
| --- | --- |
| `DEPLOY_HOST` | `104.236.198.124` |
| `DEPLOY_KEY` | todo el contenido de `~/.ssh/sanchezpili_deploy` (la **privada**, incluidas las líneas `BEGIN`/`END`) |
| `DEPLOY_KNOWN_HOSTS` | la salida de `ssh-keyscan -t ed25519 104.236.198.124` |

Para copiar la llave privada sin abrirla: `pbcopy < ~/.ssh/sanchezpili_deploy`. Nunca la subas al repo.

### 6.4 Probar

GitHub → Actions → **Deploy site** → Run workflow. Debe terminar en verde y mostrar `sanchezpili.com: 200`.

### Qué revisa el workflow

- Que `site/cv/*.pdf` sea idéntico a `cv/*.pdf`. Si regeneraste el CV y olvidaste copiarlo a `site/cv/`, falla antes de subir nada.
- Que después de subir, `https://sanchezpili.com/` y el PDF del CV respondan 200.
