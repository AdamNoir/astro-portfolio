---
title: Cambiar Iconos Snap
date: 2026-12-07
description: Guia para cambiar iconos de Snap
---

 
## El concepto base: los archivos `.desktop`
 
Cada app que aparece en el menú de GNOME, en el dock o en Actividades tiene un archivo `.desktop`. Es un archivo de texto plano (siguiendo el estándar freedesktop.org) que le dice al escritorio:
 
- cómo se llama la app (`Name=`)
- qué comando ejecutar (`Exec=`)
- qué ícono mostrar (`Icon=`)
- en qué categorías aparece (`Categories=`)
 
Un ejemplo típico de Snap:
 
```ini
[Desktop Entry]
Name=Spotify
Exec=env BAMF_DESKTOP_FILE_HINT=/var/lib/snapd/desktop/applications/spotify_spotify.desktop /snap/bin/spotify %U
Icon=/snap/spotify/current/meta/gui/icon.png
Type=Application
Categories=Audio;Music;
```
 
GNOME no "inventa" nada: lee estos archivos y construye el menú con ellos. Si cambias el `.desktop`, cambias lo que GNOME muestra.
 
## Paso 1: Buscar el archivo
 
```bash
ls /var/lib/snapd/desktop/applications/ | grep -i nombre
```
 
- `ls` lista los archivos de esa carpeta. Ahí es donde **snapd** deja los `.desktop` de todos los Snap instalados.
- `|` (pipe) toma esa lista y se la pasa al siguiente comando.
- `grep -i nombre` filtra las líneas que contengan "nombre". El `-i` ignora mayúsculas y minúsculas.
 
Es solo una búsqueda para encontrar el nombre exacto del archivo. Los Snap suelen llamarse `app_app.desktop` (por eso en el ejemplo aparece `nombre_nombre.desktop`: el formato es `nombreDelSnap_nombreDeLaApp.desktop`).
 
## Paso 2: Copiarlo a tu usuario
 
```bash
mkdir -p ~/.local/share/applications
cp /var/lib/snapd/desktop/applications/nombre_nombre.desktop ~/.local/share/applications/
```
 
- `mkdir -p` crea la carpeta si no existe. El `-p` evita error si ya existe y crea carpetas intermedias si hacen falta.
- `~` es tu carpeta personal (`/home/tu_usuario`).
- `cp` copia el archivo original a tu carpeta de usuario.
 
### La clave de todo: la prioridad de carpetas
 
Linux busca los `.desktop` en varias ubicaciones, en este orden de prioridad:
 
| Prioridad | Ruta | Quién la controla |
|---|---|---|
| 1 (más alta) | `~/.local/share/applications/` | **Tú** |
| 2 | `/usr/local/share/applications/` | Administrador |
| 3 | `/usr/share/applications/` | Paquetes APT |
| 3 | `/var/lib/snapd/desktop/applications/` | Snapd |
 
Cuando dos archivos tienen **el mismo nombre**, gana el de mayor prioridad. Al copiar con el mismo nombre a tu carpeta de usuario, tu versión **tapa** a la original.
 
Ventajas de hacerlo así:
 
- **No necesitas `sudo`**: no tocas archivos del sistema.
- **Sobrevive a actualizaciones**: cuando snapd actualiza la app, regenera su `.desktop` en `/var/lib/snapd/...`, pero el tuyo sigue ganando.
- **Es reversible**: si borras tu copia, vuelve a verse el ícono original.
 
## Paso 3: Editar la línea `Icon=`
 
```bash
nano ~/.local/share/applications/nombre_nombre.desktop
```
 
`nano` es un editor de texto en terminal. Ahí cambias la línea:
 
```ini
# Antes
Icon=/snap/spotify/current/meta/gui/icon.png
 
# Después
Icon=/home/fernando/Imágenes/iconos/spotify.svg
```
 
`Icon=` acepta dos formas:
 
1. **Nombre** (`Icon=spotify`): GNOME lo busca en el tema de íconos activo.
2. **Ruta absoluta** (`Icon=/ruta/archivo.svg`): usa ese archivo directamente, ignorando el tema.
 
Por eso el tema de íconos no cambiaba los Snap: ellos usan ruta absoluta apuntando dentro de su propio paquete, así que el tema ni siquiera se consulta. Al poner tu propia ruta, tú decides qué archivo se usa.
 
## Por qué funcionó
 
1. Los Snap usan ruta absoluta en `Icon=`, por lo que el tema los ignora.
2. Copiaste el `.desktop` a una carpeta con mayor prioridad.
3. Cambiaste `Icon=` a tu ícono.
4. GNOME vigila esa carpeta y detecta el cambio, por eso normalmente se actualiza solo (a veces sin necesidad de `update-desktop-database`).

- **No modifiques el original** en `/var/lib/snapd/...`: se sobrescribe en cada actualización y necesitarías `sudo`.
- **Para revertir**: `rm ~/.local/share/applications/nombre_nombre.desktop`.
- **Formato del ícono**: SVG es lo mejor porque escala sin perder calidad; si usas PNG, que sea de 256×256 o mayor.
- **Cambio en el menú pero no en el dock**: puede ser el `StartupWMClass=`, que es lo que usa GNOME para asociar la ventana abierta con su `.desktop`.
 