---
title: "Cómo Iniciar un Proyecto de Programación en 4Geeks"
subtitle: "Crea tu propia copia de un proyecto, ábrela en tu ordenador o en Codespaces y comprueba que funciona antes de empezar a programar."
tags: ["4geeks", "codespaces"]
authors: ["alesanchezr"]

---

Todos los proyectos de 4Geeks empiezan igual: consigues **tu propia copia** del código, la abres y compruebas que funciona. Esta lección explica cada paso.

> 👉 Las instrucciones de tu proyecto siempre van primero. Si dicen algo distinto, síguelas.

## Antes de empezar

Solo tienes que hacer esto una vez en tu ordenador:

1. Crea una cuenta en [GitHub](https://github.com/signup).
2. Instala [Git](https://git-scm.com/downloads). En Windows incluye **Git Bash**, una terminal que puedes usar en lugar de PowerShell. Los comandos de esta lección funcionan en las dos.
3. Instala un editor de código, como [VS Code](https://code.visualstudio.com/) o [Cursor](https://cursor.com/).
4. Abre una terminal y dile a Git quién eres. Usa tu nombre y el correo de tu cuenta de GitHub:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Estos dos comandos no muestran nada cuando funcionan.

5. [Conecta tu ordenador con GitHub](https://4geeks.com/es/lesson/conecta-tu-ordenador-con-github) con una llave SSH o con GitHub CLI. Sin esto puedes descargar proyectos, pero no puedes subir tus cambios: GitHub no acepta tu contraseña en la terminal.

Cada proyecto puede necesitar también sus propias herramientas, como [uv](https://docs.astral.sh/uv/getting-started/installation/) para Python o [Node.js](https://nodejs.org) para JavaScript. Sus instrucciones dicen cuáles.

## 1) ¿Cómo empieza tu proyecto?

Lee las instrucciones de tu proyecto y busca tu caso:

| Tu proyecto... | Qué hacer |
| -------------- | --------- |
| Empieza desde una plantilla | [Crea un repositorio desde la plantilla](#2-crea-tu-propia-copia) |
| Tiene código ya escrito, en otro repositorio | [Crea un fork](#2-crea-tu-propia-copia) |
| Continúa un repositorio que ya tienes | [Abre tu repositorio](#3-abre-tu-repositorio) y después [crea una rama](#4-si-continúas-un-proyecto-crea-una-rama) |

## 2) Crea tu propia copia

No puedes guardar tus cambios en los repositorios de 4Geeks. Por eso necesitas una copia en **tu propio perfil de GitHub**.

> Las imágenes de esta lección están simplificadas. La página de GitHub puede verse un poco distinta, pero los nombres de los botones son los mismos.

### Si es una plantilla

Una plantilla tiene un botón que dice `Use this template`. Puedes ver [la lista de plantillas de 4Geeks](https://github.com/4GeeksAcademy/Templates-Boilerplates).

![Un repositorio plantilla con el botón Use this template](https://raw.githubusercontent.com/breatheco-de/knowledge-base/main/images/template.png)

Haz clic en `Use this template` y después en `Create a new repository`. Si las instrucciones de tu proyecto tienen un enlace directo a la plantilla, llegarás directamente a este formulario:

![Formulario para crear un repositorio, con tu perfil como propietario](https://raw.githubusercontent.com/breatheco-de/knowledge-base/main/images/choose-your-profile-template.png)

1. En **Owner**, elige **tu propio perfil**.
2. Escribe un nombre para tu repositorio, como `my-project`.
3. Selecciona **Public**, para que quien revise tu proyecto pueda ver tu código.
4. Haz clic en `Create repository`.

### Si no es una plantilla

Abre el repositorio del proyecto y haz clic en `Fork`, en la esquina superior derecha:

![Formulario para crear un fork, con tu perfil como propietario](https://raw.githubusercontent.com/breatheco-de/knowledge-base/main/images/choose-your-profile-fork.png)

1. En **Owner**, elige **tu propio perfil**.
2. Deja el nombre o escribe otro.
3. Haz clic en `Create fork`.

En los dos casos, mira la dirección de la página cuando termines. Debe tener **tu nombre de usuario**: `https://github.com/your-username/my-project`.

## 3) Abre tu repositorio

Tienes dos opciones:

- **En tu ordenador (recomendado).** Aprendes a usar las mismas herramientas que en un trabajo y no tienes un límite de horas.
- **En Codespaces.** Es un ordenador en la nube que usas desde el navegador. Te ayuda si no puedes instalar programas en el tuyo.

### En tu ordenador (recomendado)

**Primero, copia la URL de tu repositorio.** Haz clic en `<> Code`, elige la pestaña `Local` y copia la dirección. Elige `SSH` si conectaste tu ordenador con una llave SSH, o `HTTPS` si usaste GitHub CLI:

![Botón Code, pestaña Local, opción SSH y botón para copiar la URL](https://raw.githubusercontent.com/breatheco-de/knowledge-base/main/images/copy-repository-url.png)

**Después, descárgalo.** Abre una terminal, ve con `cd` a la carpeta donde guardas tus proyectos y ejecuta este comando con tu URL:

```bash
git clone <your-repository-url>
```

Verás algo parecido a esto. Los números pueden ser distintos:

```text
Cloning into 'my-project'...
remote: Enumerating objects: 25, done.
Receiving objects: 100% (25/25), done.
```

**Por último, abre la carpeta en tu editor.** Elige _File → Open Folder_ y selecciona la carpeta que Git acaba de crear. A partir de ahora, usa la terminal de tu editor: se abre en la carpeta del proyecto.

> 💡 Hay un atajo desde la terminal: entra en la carpeta con `cd my-project` y escribe `code .` para VS Code o `cursor .` para Cursor. Si no se encuentra el comando, abre la carpeta desde el menú.

> 👉 ¿Git te pide usuario y contraseña, o ves `Permission denied (publickey)`? Todavía tienes que [conectar tu ordenador con GitHub](https://4geeks.com/es/lesson/conecta-tu-ordenador-con-github).

Si necesitas más detalles, lee [cómo clonar un repositorio de GitHub](https://4geeks.com/es/how-to/como-clonar-un-repositorio-de-github).

### En Codespaces

Haz clic en `<> Code`, elige la pestaña `Codespaces` y haz clic en `Create codespace on main`:

![Botón Code, pestaña Codespaces y botón Create codespace on main](https://raw.githubusercontent.com/breatheco-de/knowledge-base/main/images/create-your-codespace.png)

Se abre una pestaña nueva con un editor y una terminal. La primera vez puede tardar unos minutos.

> ⚠️ Tu cuenta de GitHub incluye un número limitado de horas gratis al mes. Detén tu codespace cuando termines: puedes verlos todos en [github.com/codespaces](https://github.com/codespaces).

Si necesitas más detalles, lee [cómo usar GitHub Codespaces](https://4geeks.com/es/lesson/como-usar-los-codespaces-de-github).

## 4) Si continúas un proyecto, crea una rama

Sáltate este paso si acabas de crear tu copia.

Cuando un proyecto continúa otro, trabajas en una **rama**. Así, `main` conserva la versión que funciona. Las instrucciones de tu proyecto dicen el nombre de la rama:

```bash
git switch main
git pull
git switch -c <branch-name>
```

La última línea que ves debe parecerse a esta:

```text
Switched to a new branch 'feature/my-change'
```

> ⚠️ Si el Pull Request del proyecto anterior sigue abierto, únelo a `main` antes de ejecutar estos comandos. Si no, sus cambios no estarán en tu rama nueva.

## 5) Comprueba que funciona

Antes de escribir código:

1. Instala lo que piden las instrucciones de tu proyecto.
2. Ejecuta el proyecto con el comando que te dan.
3. Compara lo que ves con la salida de ejemplo de las instrucciones.

Si es igual, ¡ya puedes empezar a programar! Si no lo es, arréglalo ahora: es mucho más fácil encontrar un problema antes de cambiar nada.

| Lo que ves | Causa probable |
| ---------- | -------------- |
| No se encuentra `git` | Git no está instalado, o tienes que cerrar la terminal y abrirla de nuevo |
| `Repository not found` | La URL tiene un error, o el repositorio es privado y no has iniciado sesión |
| Git no acepta tu contraseña, o `Permission denied (publickey)` | Tu ordenador no está conectado con tu cuenta. [Conéctalo con GitHub](https://4geeks.com/es/lesson/conecta-tu-ordenador-con-github) |
| No puedes subir tus cambios, con el error `403` | Clonaste el repositorio de 4Geeks y no tu copia. Vuelve al paso 2 |
| El programa no encuentra sus archivos | Tu terminal está en otra carpeta. Abre la carpeta del proyecto en tu editor |

---

## Legacy: si perteneces a la organización 4GeeksAcademy

> ⚠️ **Probablemente no necesitas esta sección.** Hoy, tanto las plantillas como los forks se crean en tu propio perfil. Solo está aquí para los estudiantes que ya trabajan dentro de la organización `4GeeksAcademy` en GitHub.

Antes, los estudiantes creaban sus repositorios dentro de la organización para usar sus horas de Codespaces. Si es tu caso, estas son las diferencias:

**1. El propietario.** Cuando crees el repositorio, elige `4GeeksAcademy` en **Owner**. Empieza el nombre con tu usuario de GitHub, como `githubusername-my-project-name`, porque todos los estudiantes comparten el mismo espacio:

![Elige 4GeeksAcademy como propietario](https://user-images.githubusercontent.com/109599459/230991453-38566874-f844-4027-9e7d-3662c7548c66.png)

**2. La visibilidad.** Selecciona `Public` y haz clic en el botón para crear el repositorio:

![Selecciona Public y crea el repositorio](https://user-images.githubusercontent.com/109599459/230991967-9c08afca-1355-41a5-8a12-0464b98d7bbd.png)

**3. La estrella.** Tu repositorio no está en tu perfil, así que haz clic en `Star` para encontrarlo después:

![Botón Star del repositorio](https://user-images.githubusercontent.com/109599459/230993816-8f404028-b109-40d5-a47c-e149ae6c17ae.png)

Para ver tus repositorios con estrella, haz clic en tu foto de perfil y elige la opción de tus estrellas:

![Opción Your stars en el menú del perfil](https://user-images.githubusercontent.com/109599459/230994342-567b1526-c1fb-4d05-b108-f6f3ec4d4208.png)

El resto de los pasos son iguales: vuelve a [abrir tu repositorio](#3-abre-tu-repositorio).
