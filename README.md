# Instrucciones de Despliegue en GitHub Pages (Subida Directa)

Este directorio contiene los archivos listos para producción de **SIGNUM Intelligent**. Sigue estos sencillos pasos para subirlos y desplegarlos en GitHub de forma gratuita:

---

## Método 1: Subida Manual desde la Web de GitHub (Drag & Drop)

1. **Crear el Repositorio:**
   * Entra a tu cuenta de GitHub y crea un nuevo repositorio llamado **`SIGNUM`** (puedes ponerle cualquier nombre, pero es preferible que sea público).
   * Deja desmarcada la opción de inicializar con un `README` o `.gitignore`.

2. **Subir los Archivos:**
   * En la pantalla del repositorio vacío, haz clic en el enlace **"uploading an existing file"** (subir un archivo existente).
   * Abre tu explorador de archivos local en la carpeta `dist/` (donde está este archivo `README.md`).
   * Selecciona **todos** los archivos y carpetas dentro de `dist/` (es decir: `index.html`, `favicon.svg`, `icons.svg` y la carpeta `assets/`) y arrástralos a la ventana del navegador en GitHub.
   * Espera a que se carguen los archivos y haz clic en **"Commit changes"** (Confirmar cambios).

3. **Activar GitHub Pages:**
   * Ve a la pestaña **Settings** (Configuración) en el menú superior del repositorio en GitHub.
   * En la barra lateral izquierda, haz clic en **Pages**.
   * En la sección **Build and deployment** $\rightarrow$ **Source**, asegúrate de que esté seleccionado **"Deploy from a branch"**.
   * En **Branch**, selecciona **`main`** (o la rama correspondiente) y la carpeta `/ (root)` y haz clic en **Save** (Guardar).
   * ¡Listo! En unos 2 minutos, GitHub te dará el enlace de tu aplicación desplegada (por ejemplo: `https://tu-usuario.github.io/SIGNUM/`).

---

## Método 2: Despliegue rápido usando Git (Línea de Comandos)

Si prefieres usar la terminal, puedes desplegar los archivos en una rama limpia usando los siguientes comandos en la terminal desde el directorio raíz de SIGNUM:

```bash
# 1. Compilar el proyecto (ya lo hemos hecho, genera la carpeta dist)
npm run build

# 2. Inicializar git en la carpeta dist y empujar a una rama especial
cd dist
git init
git add -A
git commit -m "Despliegue de producción SIGNUM"

# 3. Empujar a tu repositorio (reemplaza con tu URL de GitHub)
git branch -M main
git remote add origin https://github.com/TU_USUARIO/SIGNUM.git
git push -f origin main
```
Luego activas GitHub Pages desde los **Settings** seleccionando la rama `main`.
