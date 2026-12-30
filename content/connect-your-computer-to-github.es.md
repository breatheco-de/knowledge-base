---
title: "Conecta tu Ordenador con GitHub"
subtitle: "Configura una llave SSH, o usa GitHub CLI, para clonar, descargar y subir tus proyectos sin problemas."
tags: ["4geeks", "git", "github"]
authors: ["ehiber"]

---

GitHub necesita saber quién eres antes de aceptar tus cambios. **Tu contraseña de GitHub no sirve para esto**: GitHub dejó de aceptarla para Git en 2021. Por eso `git push` puede fallar aunque escribas la contraseña correcta.

En esta lección conectas tu ordenador una sola vez, y después `git clone`, `git pull` y `git push` funcionan en todos tus proyectos.

> 👉 ¿Trabajas en GitHub Codespaces? No necesitas esta lección: ya está conectado con tu cuenta.

## Elige una forma

| Forma | Elígela si... | La URL de tus repositorios |
| ----- | ------------- | -------------------------- |
| [Llave SSH](#opción-1-llave-ssh-recomendada) (recomendada) | Quieres la forma que funciona igual en Windows, macOS y Linux. También usarás llaves SSH para conectarte a servidores | `git@github.com:your-username/my-project.git` |
| [GitHub CLI](#opción-2-github-cli) | Prefieres iniciar sesión desde el navegador y puedes instalar un programa más | `https://github.com/your-username/my-project.git` |

Solo necesitas una de las dos. En Windows, Git también puede abrir el navegador por sí mismo la primera vez que usas una URL HTTPS. Si te funciona, ya tienes la conexión hecha.

## Opción 1: Llave SSH (recomendada)

Una llave SSH es una pareja de archivos. Funcionan como un candado y su llave:

- **La llave pública** (`id_ed25519.pub`) es el candado. Se la das a GitHub.
- **La llave privada** (`id_ed25519`) es la que lo abre. Nunca sale de tu ordenador.

> ⚠️ **Nunca compartas la llave privada.** No la envíes, no la pegues en un chat y no la añadas a un repositorio. La que copias siempre termina en `.pub`.

Los comandos son los mismos en Git Bash, PowerShell, macOS y Linux.

### 1. Comprueba si ya tienes una llave

```bash
ls ~/.ssh/*.pub
```

- Si ves `id_ed25519.pub`, ya tienes una llave. **Ve al paso 3**, para no reemplazarla.
- Si ves un error que dice que el archivo o la ruta no existe, no tienes ninguna. Continúa con el paso 2.

### 2. Crea la llave

Usa el correo de tu cuenta de GitHub:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Te pregunta tres cosas:

1. **Dónde guardarla.** Pulsa `Enter` para aceptar el lugar que propone.
2. **Una frase de contraseña** (_passphrase_). Es una contraseña para la llave, y te protege si alguien usa tu ordenador. Mientras la escribes no ves nada en la pantalla: es normal. También puedes pulsar `Enter` para dejarla vacía, pero es menos seguro.
3. **La misma frase otra vez.**

Al final verás algo parecido a esto:

```text
Your identification has been saved in /home/you/.ssh/id_ed25519
Your public key has been saved in /home/you/.ssh/id_ed25519.pub
```

> ⚠️ Si pregunta `Overwrite (y/n)?`, escribe `n`. Ya tienes una llave, y reemplazarla rompería aquello para lo que la usas.

### 3. Añade la llave pública a GitHub

Muestra la llave **pública**:

```bash
cat ~/.ssh/id_ed25519.pub
```

Es una sola línea. Cópiala completa, desde `ssh-ed25519` hasta tu correo:

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... you@example.com
```

Después abre [github.com/settings/ssh/new](https://github.com/settings/ssh/new). También puedes llegar desde tu foto de perfil, en _Settings → SSH and GPG keys → New SSH key_:

![Formulario para añadir una llave SSH en GitHub](https://raw.githubusercontent.com/breatheco-de/knowledge-base/main/images/add-ssh-key.png)

1. En **Title**, escribe un nombre para tu ordenador, como `My laptop`.
2. Deja **Key type** en `Authentication Key`.
3. Pega la línea en **Key**.
4. Haz clic en `Add SSH key`. GitHub puede pedirte que confirmes tu identidad.

> La imagen está simplificada. La página de GitHub puede verse un poco distinta.

### 4. Prueba la conexión

```bash
ssh -T git@github.com
```

La primera vez pregunta si confías en GitHub:

```text
The authenticity of host 'github.com' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

Compara la huella (_fingerprint_) con [las que publica GitHub](https://docs.github.com/es/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints). Si es la misma, escribe `yes`. Si tu llave tiene una frase de contraseña, escríbela también. La conexión funciona cuando ves tu nombre de usuario:

```text
Hi your-username! You've successfully authenticated, but GitHub does not provide shell access.
```

Parece un error, pero no lo es. Solo significa que GitHub sabe quién eres.

### 5. Usa la URL de SSH

**En un proyecto nuevo**, haz clic en `<> Code`, y elige `Local` y después `SSH`. La URL empieza por `git@github.com`:

```bash
git clone git@github.com:your-username/my-project.git
```

**En un proyecto que ya clonaste con HTTPS**, no tienes que clonarlo otra vez. Cambia su URL desde la carpeta del proyecto:

```bash
git remote set-url origin git@github.com:your-username/my-project.git
git remote -v
```

El segundo comando muestra la URL nueva dos veces:

```text
origin  git@github.com:your-username/my-project.git (fetch)
origin  git@github.com:your-username/my-project.git (push)
```

> 💡 Si tienes que escribir tu frase de contraseña demasiadas veces, lee [cómo guardarla en tu ordenador](https://docs.github.com/es/authentication/connecting-to-github-with-ssh/working-with-ssh-key-passphrases).

## Opción 2: GitHub CLI

GitHub CLI es un programa que se llama `gh`. Solo lo usas para iniciar sesión: después sigues usando los comandos normales de Git, como `git push`.

1. [Instala GitHub CLI](https://cli.github.com/), cierra la terminal y ábrela de nuevo.
2. Inicia sesión:

```bash
gh auth login
```

3. Responde a sus preguntas. Muévete con las flechas y pulsa `Enter`:

| Pregunta | Tu respuesta |
| -------- | ------------ |
| Where do you use GitHub? | `GitHub.com` |
| What is your preferred protocol for Git operations? | `HTTPS` |
| Authenticate Git with your GitHub credentials? | `Yes`. **Esta es la importante**: sin ella, `gh` funciona pero `git push` no |
| How would you like to authenticate? | `Login with a web browser` |

4. Copia el código que aparece y pégalo en la página que se abre en el navegador.
5. Comprueba que ha funcionado:

```bash
gh auth status
```

```text
✓ Logged in to github.com account your-username
```

¿Iniciaste sesión hace tiempo y `git push` sigue sin funcionar? Ejecuta este comando. No muestra nada cuando funciona:

```bash
gh auth setup-git
```

Ahora clona tus repositorios con la URL que empieza por `https://`.

## Problemas comunes

| Lo que ves | Qué significa | Qué hacer |
| ---------- | ------------- | --------- |
| `Password authentication is not supported for Git operations` | Escribiste tu contraseña de GitHub | Sigue una de las dos opciones de esta lección |
| `Permission denied (publickey)` | GitHub no reconoce tu llave | Comprueba que añadiste el archivo `.pub` de **este** ordenador a **tu** cuenta |
| `Permission to ... denied to ...`, con el error `403` | Has iniciado sesión, pero esa cuenta no puede escribir en el repositorio | Mira el nombre de usuario del mensaje. Si no es el tuyo, borra la cuenta de GitHub guardada: en Windows, en el _Administrador de credenciales_; en macOS, en _Acceso a Llaveros_. Si es el tuyo, clonaste un repositorio que no es tu copia |
| `Repository not found` | La URL tiene un error, o el repositorio es privado y tu cuenta no puede verlo | Copia otra vez la URL desde el botón `<> Code` |
| `Connection timed out` con SSH | Tu red bloquea SSH, como hacen algunas oficinas y universidades | [Usa SSH a través del puerto HTTPS](https://docs.github.com/es/authentication/troubleshooting-ssh/using-ssh-over-the-https-port) o elige GitHub CLI |
| `git push` sigue pidiendo un nombre de usuario después de configurar SSH | El proyecto todavía tiene la URL HTTPS | Cámbiala con `git remote set-url`, en el [paso 5](#5-usa-la-url-de-ssh) |

> ⚠️ ¿Compartiste tu llave privada por error? Bórrala en [github.com/settings/keys](https://github.com/settings/keys) y crea otra. No basta con borrar el mensaje.

## Siguiente paso

Ya puedes trabajar: continúa con [cómo iniciar un proyecto](https://4geeks.com/es/lesson/como-comenzar-un-proyecto-de-codificacion).
