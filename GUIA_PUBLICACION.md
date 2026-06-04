# 📖 Guía Completa: Publicar tu Página en GitHub Pages

Sigue estos pasos para publicar tu plataforma BancaFiel en internet **de forma gratuita**.

---

## 🎯 Opciones de Publicación

### ✅ Opción 1: GitHub Pages (Recomendado - Gratis)
- ✓ Gratis permanentemente
- ✓ Dominio gratuito (.github.io)
- ✓ SSL automático (HTTPS)
- ✓ Fácil de actualizar
- ✓ No requiere backend

### Opción 2: Heroku
- Requiere configuración
- Tier gratuito limitado

### Opción 3: Netlify
- Buena alternativa a GitHub Pages
- Despliegue muy fácil

---

## 📋 OPCIÓN 1: GitHub Pages (PASO A PASO)

### Requisito Previo: Git

Si no tienes Git instalado:
- **Windows:** [git-scm.com](https://git-scm.com/download/win)
- **Mac:** [git-scm.com](https://git-scm.com/download/mac)
- **Linux:** `sudo apt-get install git`

Verifica:
```bash
git --version
```

---

## 🚀 PASOS PARA PUBLICAR

### PASO 1️⃣: Crea una Cuenta en GitHub

Si no tienes:
1. Ve a [github.com](https://github.com)
2. Haz clic en **Sign up**
3. Sigue los pasos
4. Verifica tu email

---

### PASO 2️⃣: Crea un Nuevo Repositorio

1. Inicia sesión en GitHub
2. Ve a [github.com/new](https://github.com/new)
3. Rellena:
   - **Repository name:** `bancafiel-platform`
   - **Description:** `Plataforma digital de créditos para BancaFiel`
   - **Visibility:** **PUBLIC** ✓
   - Deja el resto por defecto
4. Haz clic en **Create repository**

✅ Tu repositorio está creado

---

### PASO 3️⃣: Configura Git Localmente

Abre Terminal (Mac/Linux) o CMD (Windows):

```bash
# Configurar tu nombre (solo la primera vez)
git config --global user.name "Tu Nombre"

# Configurar tu email (solo la primera vez)
git config --global user.email "tu@email.com"
```

---

### PASO 4️⃣: Descarga tu Repositorio

En Terminal/CMD:

```bash
# Reemplaza TU_USUARIO con tu usuario de GitHub
git clone https://github.com/TU_USUARIO/bancafiel-platform.git

# Entra a la carpeta
cd bancafiel-platform
```

---

### PASO 5️⃣: Copia los Archivos

1. Descarga estos archivos:
   - `index.html`
   - `README.md`
   - `LICENSE`
   - `.gitignore`
   - `_config.yml`

2. Copia los archivos a la carpeta `bancafiel-platform` que acabas de crear

3. En Terminal, verifica:
```bash
ls -la
```

Deberías ver los archivos listados.

---

### PASO 6️⃣: Sube los Cambios a GitHub

En Terminal/CMD, en la carpeta del proyecto:

```bash
# Añade todos los archivos
git add .

# Crea un "commit" (descripción de cambios)
git commit -m "Inicial: BancaFiel Platform v1.0"

# Sube los cambios a GitHub
git push origin main
```

✅ Los archivos ahora están en GitHub

---

### PASO 7️⃣: Activa GitHub Pages

1. Ve a tu repositorio en GitHub
2. Haz clic en **Settings** (arriba a la derecha)
3. En el menú izquierdo, busca **Pages**
4. En **Source:**
   - **Branch:** selecciona `main`
   - **Folder:** selecciona `/ (root)`
5. Haz clic en **Save**

GitHub mostrará un mensaje azul:
```
✓ Your site is published at: https://tu-usuario.github.io/bancafiel-platform
```

⏳ Espera 2-3 minutos mientras GitHub construye el sitio.

---

### PASO 8️⃣: ¡Accede a tu Sitio!

Tu página está en:
```
https://TU_USUARIO.github.io/bancafiel-platform
```

**Ejemplo:**
Si tu usuario es "juan", la URL es:
```
https://juan.github.io/bancafiel-platform
```

---

## 🎁 BONUS: Usa un Dominio Personalizado

Si tienes un dominio (ejemplo: `bancafiel.com`):

1. En **Settings → Pages**
2. Busca **Custom domain**
3. Ingresa tu dominio: `bancafiel.com`
4. GitHub te dirá qué registros DNS configurar
5. En tu proveedor de dominio (GoDaddy, Namecheap, etc.), configura los DNS
6. Espera 15-30 minutos

¡Listo! Tu sitio estará en `https://bancafiel.com`

---

## 📝 ACTUALIZAR EL SITIO DESPUÉS

Si haces cambios:

```bash
# En Terminal, en la carpeta del proyecto
git add .
git commit -m "Descripción del cambio"
git push origin main
```

GitHub Pages se actualiza automáticamente en 1-2 minutos.

---

## 🔄 OPCIÓN 2: Netlify (Alternativa)

Si prefieres una alternativa más simple:

1. Ve a [netlify.com](https://netlify.com)
2. **Sign up** con tu cuenta de GitHub
3. **New site from Git** → **Connect to Git**
4. Selecciona tu repositorio
5. Haz clic en **Deploy**

¡Listo! Tu sitio estará en línea.

---

## ✅ CHECKLIST FINAL

- [ ] GitHub account creada
- [ ] Repositorio creado en GitHub
- [ ] Git instalado localmente
- [ ] Archivos descargados
- [ ] Archivos subidos a GitHub (git push)
- [ ] GitHub Pages activado
- [ ] URL visible
- [ ] Sitio funciona en la URL

---

## 🆘 SOLUCIÓN DE PROBLEMAS

### "Permission denied (publickey)"
**Problema:** Git no puede conectarse a GitHub

**Solución:**
```bash
# Genera una SSH key
ssh-keygen -t rsa -b 4096 -C "tu@email.com"

# Sigue los pasos, luego ve a:
# GitHub → Settings → SSH and GPG keys
# Añade tu key pública
```

### "fatal: not a git repository"
**Problema:** No estás en la carpeta correcta

**Solución:**
```bash
cd /ruta/a/bancafiel-platform
git status  # Debe mostrar información del repositorio
```

### El sitio no aparece después de "Push"
**Problema:** Toma 2-3 minutos

**Solución:**
1. Espera 5 minutos
2. Recarga la página (Ctrl+F5)
3. Limpia la caché (Ctrl+Shift+Delete)
4. Verifica que GitHub Pages esté activado en Settings

### Los archivos no se suben
**Problema:** Falta la configuración de Git

**Solución:**
```bash
# Verifica la configuración
git config --list

# Si no aparece user.name y user.email, configura:
git config --global user.name "Tu Nombre"
git config --global user.email "tu@email.com"
```

---

## 📚 RECURSOS ADICIONALES

- [GitHub Pages Documentation](https://pages.github.com/)
- [Git Documentation](https://git-scm.com/doc)
- [Markdown Guide](https://www.markdownguide.org/)

---

## 🎉 ¡LISTO!

Tu página está en línea y accesible desde cualquier lugar del mundo.

**Próximos pasos:**
1. Comparte la URL con tu equipo
2. Sigue desarrollando nuevas features
3. En v2.0, integra un backend real

---

**¿Necesitas ayuda?** Revisa los pasos nuevamente o contacta al equipo técnico.

**Desarrollado con ❤️ para BancaFiel**
