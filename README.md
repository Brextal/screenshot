# screenshot

Editor minimalista de capturas de pantalla para Wayland (Hyprland, Sway, etc.). Hecho con Python, tkinter y Pillow.

## Requisitos

- Python 3.10+
- `pillow` (`pip install Pillow`)
- `tkinter` (viene con Python en la mayoria de distros)
- Herramientas de Wayland:
  - [grim](https://github.com/emersion/grim) — capturas de pantalla
  - [slurp](https://github.com/emersion/slurp) — seleccionar region
  - [wl-clipboard](https://github.com/bugaevc/wl-clipboard) — copiar al portapapeles (`wl-copy`)

### Instalacion de dependencias

```bash
# Arch
sudo pacman -S python-pillow grim slurp wl-clipboard

# Debian/Ubuntu
sudo apt install python3-pil grim slurp wl-clipboard
```

## Instalacion

```bash
git clone https://github.com/Brextal/screenshot.git
cd screenshot
chmod +x screenshot
cp screenshot ~/.local/bin/
```

### (Opcional) Instalar el icono y el .desktop

```bash
mkdir -p ~/.local/share/icons/hicolor/128x128/apps
cp icon.png ~/.local/share/icons/hicolor/128x128/apps/screenshot.png
cp screenshot.desktop ~/.local/share/applications/
```

## Uso

```bash
~/.local/bin/screenshot
```

### Atajos de teclado

| Tecla | Accion |
|-------|--------|
| `Ctrl+O` | Abrir imagen desde disco |
| `Ctrl+S` | Guardar imagen |
| `Ctrl+C` | Copiar al portapapeles |
| `R` | Rotar 90 a la derecha |
| `Shift+R` | Rotar 90 a la izquierda |
| `Escape` | Cancelar modo crop |
| Click derecho | Cancelar modo crop |

### Funcionalidades

- **Abrir** — cualquier imagen (PNG, JPG, BMP, WebP, TIFF, GIF)
- **Pantalla completa** — captura toda la pantalla con `grim`
- **Region** — seleccionar una zona con `slurp` y capturar solo eso
- **Cortar** — hacer click en "Cortar", dibujar un rectangulo sobre la imagen, soltar el mouse
- **Rotar** — 90 grados en cualquier direccion
- **Copiar** — copia la imagen actual al portapapeles de Wayland (listo para Ctrl+V)
- **Guardar** — exportar a PNG, JPG o BMP
