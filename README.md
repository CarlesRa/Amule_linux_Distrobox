# 📦 aMule en Distrobox - Guía completa

> Guía paso a paso para instalar y configurar aMule dentro de un contenedor Distrobox (Fedora), con reenvío de puertos, configuración de Kad y optimización de descargas.

---

# 📋 Índice

1. Requisitos previos
2. Crear el contenedor Distrobox
3. Instalar dependencias
4. Ejecutar aMule
5. Configurar el router (reenvío de puertos)
6. Configurar aMule
7. Conectar Kad
8. Configurar la carpeta de descargas
9. Exportar aMule al sistema anfitrión
10. Consejos para ganar crédito
11. Solución de problemas
12. Comandos útiles
13. Estado final esperado
14. Notas adicionales
15. Resumen

---

# Requisitos previos

- Distrobox instalado (Fedora, Ubuntu, Arch, etc.).
- Podman o Docker.
- Acceso al router para abrir puertos (recomendado).
- Conexión a Internet.

---

# 1. Crear el contenedor Distrobox

```bash
# Crear el contenedor
distrobox-create --name fedora --image fedora:latest

# Entrar al contenedor
distrobox-enter fedora
```

---

# 2. Instalar dependencias

Dentro del contenedor:

```bash
# Actualizar repositorios
sudo dnf update -y

# Instalar FUSE
sudo dnf install -y fuse fuse-libs

# Bibliotecas gráficas
sudo dnf install -y \
fontconfig \
freetype \
libX11 \
libXext \
libXrender \
libpng \
libjpeg-turbo \
gtk3 \
gtk2

# Soporte para iconos e imágenes
sudo dnf install -y \
gdk-pixbuf2 \
gdk-pixbuf2-devel \
librsvg2 \
adwaita-icon-theme

# Regenerar caché
sudo gdk-pixbuf-query-loaders-64 --update-cache

# Herramientas opcionales
sudo dnf install -y wget curl nc
```

---

# 3. Ejecutar aMule

```bash
# Descargar AppImage
wget https://github.com/amule-project/amule/releases/latest/download/aMule-3.0.1-Linux-x64.AppImage \
-O ~/Downloads/aMule-3.0.1-Linux-x64.AppImage

# Dar permisos
chmod +x ~/Downloads/aMule-3.0.1-Linux-x64.AppImage

# Ejecutar
~/Downloads/aMule-3.0.1-Linux-x64.AppImage
```

---

# 4. Configurar el router (reenvío de puertos)

## 4.1 Averiguar la IP

```bash
ip addr show
```

Busca la IP del equipo (ejemplo: `192.168.1.143`).

---

## 4.2 Acceder al router

Abre:

```
http://192.168.1.1
```

Inicia sesión con tus credenciales.

---

## 4.3 Crear las reglas

| Regla | Puerto externo | Puerto interno | Protocolo |
|--------|---------------|---------------|-----------|
| aMule TCP | 4662 | 4662 | TCP |
| aMule UDP | 4672 | 4672 | UDP |

IP interna:

```
192.168.1.143
```

(Sustituye por la tuya.)

---

## 4.4 Verificar puertos

```bash
nc -zv 192.168.1.143 4662
nc -zuv 192.168.1.143 4672
```

---

# 5. Configurar aMule

## Preferences → Connection

| Opción | Valor |
|---------|-------|
| Download | 0 |
| Upload | 0 |
| Slot Allocation | 10 |
| Standard TCP Port | 4662 |
| UDP Server Port | 4665 |
| Kad UDP Port | 4672 |
| Enable UPnP | Activado |
| Max Sources/File | 300 |
| Max Connections | 500 |
| Kademlia | Activado |
| ED2K | Activado |

---

## Preferences → Servers

| Opción | Valor |
|---------|-------|
| Auto-update server list | Activado |
| URL | http://upd.emule-security.org/server.met |
| Remove dead server | 3 intentos |
| Priority System | Activado |

Pulsa **Apply** y reinicia aMule.

---

# 6. Conectar Kad

En la pestaña **Kad**:

```
Bootstrap
↓
From ED2K Server
```

Espera entre 1 y 3 minutos.

Estado esperado:

```
eD2k: Connected | Kad: OK
```

o

```
eD2k: Connected | Kad: Firewalled
```

Ambos son válidos.

---

# 7. Configurar la carpeta de descargas

Crear carpetas:

```bash
mkdir -p ~/Downloads/aMule/temp
```

En:

```
Preferences → Directories
```

Configura:

```
Incoming:
/home/carlesra/Downloads/aMule/

Temp:
/home/carlesra/Downloads/aMule/temp/
```

Pulsa **Apply**.

---

# 8. Exportar aMule al sistema anfitrión

```bash
distrobox-export --app ~/Downloads/aMule-3.0.1-Linux-x64.AppImage
```

Si fuese necesario:

```bash
find /usr/share/applications ~/.local/share/applications -name "*amule*.desktop"

distrobox-export --app /ruta/al/amule.desktop
```

---

# 9. Consejos para ganar crédito

## Compartir archivos

```
Shared Files
↓
Add Folder
↓
~/Downloads/aMule/
```

Marca:

```
Share all files in this folder
```

---

## Mantén aMule abierto

Cuanto más tiempo esté funcionando, más crédito acumulas.

---

## Subidas ilimitadas

```
Preferences
↓
Connection
↓
Upload = 0
```

---

## Comparte archivos populares

- Distribuciones Linux
- Software libre
- Contenido con muchas fuentes

---

## Activar Power Sharing

```
Preferences
↓
Extended
↓
Enable Power Sharing
```

---

# 10. Solución de problemas

## Falta libfontconfig

```bash
sudo dnf install fontconfig freetype
```

---

## Falta canberra-gtk-module

```bash
sudo dnf install gtk3 gtk2
```

---

## Error gdk-pixbuf

```bash
sudo dnf install gdk-pixbuf2 gdk-pixbuf2-devel librsvg2 adwaita-icon-theme

sudo gdk-pixbuf-query-loaders-64 --update-cache
```

---

## LowID

Normalmente significa CGNAT.

No impide descargar.

Utiliza Kad para obtener mejores resultados.

---

## Kad no conecta

Desde:

```
Kad
↓
Bootstrap
↓
From URL
```

Introduce:

```
http://upd.emule-security.org/nodes.dat
```

O manualmente:

```bash
cd ~/.aMule

wget http://upd.emule-security.org/nodes.dat
```

---

## No aparecen los archivos

Comprueba:

```bash
ls -la ~/Downloads/aMule/
```

---

## No aparece en el menú

```bash
distrobox-export --app ~/Downloads/aMule-3.0.1-Linux-x64.AppImage --delete

distrobox-export --app ~/Downloads/aMule-3.0.1-Linux-x64.AppImage
```

---

# 11. Comandos útiles

| Acción | Comando |
|--------|----------|
| Entrar | `distrobox-enter fedora` |
| Salir | `exit` |
| Contenedores | `distrobox-list` |
| Ejecutar aMule | `~/Downloads/aMule-3.0.1-Linux-x64.AppImage` |
| Ver descargas | `ls -la ~/Downloads/aMule/` |
| Ver puertos | `nc -zv 192.168.1.143 4662` |
| Actualizar Kad | `cd ~/.aMule && wget http://upd.emule-security.org/nodes.dat` |

---

# 12. Estado final esperado

| Elemento | Estado |
|----------|--------|
| aMule | Ejecutándose |
| Kad | OK o Firewalled |
| Puertos | Abiertos |
| Descargas | Configuradas |
| Créditos | Acumulando |
| Velocidad | Alta |

---

# 13. Notas adicionales

- LowID no impide descargar.
- Kad suele funcionar mejor que ED2K.
- Cuanto más compartes, más crédito obtienes.
- Las descargas aparecerán automáticamente en el anfitrión si usas `~/Downloads`.

---

# 🎯 Resumen

1. Crear el contenedor Distrobox.
2. Instalar dependencias.
3. Descargar y ejecutar aMule.
4. Abrir los puertos 4662/TCP y 4672/UDP.
5. Configurar la conexión y los servidores.
6. Conectar Kad.
7. Configurar la carpeta `~/Downloads/aMule/`.
8. Exportar aMule al sistema anfitrión.
9. Compartir archivos para ganar crédito.
10. ¡Disfrutar de las descargas!

---

## 🚀 ¡Listo!

Con esta configuración tendrás aMule funcionando dentro de Distrobox con Kad, puertos abiertos, descargas optimizadas y acceso a los archivos desde el sistema anfitrión.
