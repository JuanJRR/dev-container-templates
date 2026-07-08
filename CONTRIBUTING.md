# Guía de contribución

¡Gracias por tu interés en contribuir a este proyecto! Esta guía explica cómo configurar tu entorno, el flujo de trabajo esperado y las convenciones que usamos.

## Tabla de contenidos

- [Configuración inicial](#configuración-inicial)
- [Configurar plantilla de commits](#configurar-plantilla-de-commits)
- [Flujo de trabajo (branching)](#flujo-de-trabajo-branching)
- [Convención de commits](#convención-de-commits)
- [Pull Requests](#pull-requests)
- [Reportar issues](#reportar-issues)
- [Estilo de código](#estilo-de-código)
- [Firma de commits (opcional pero recomendado)](#firma-de-commits-opcional-pero-recomendado)
- [Código de conducta](#código-de-conducta)

---

## Configuración inicial

1. Haz un fork del repositorio (si no tienes acceso de escritura directo).
2. Clona tu fork localmente:

   ```bash
   git clone git@github.com:JuanJRR/dev-container-templates.git
   cd dev-container-template
   ```

3. Agrega el repositorio original como remoto `upstream` para mantenerte sincronizado:

   ```bash
   git remote add upstream git@github.com:JuanJRR/dev-container-templates.git
   git remote -v
   ```

4. Instala las dependencias del proyecto según corresponda (ver README).

## Configurar plantilla de commits

```bash
git config commit.template .github/.gitmessage
```

Esto hace que `git commit` (sin `-m`) abra tu editor con la plantilla predefinida como guía para redactar el mensaje.

> Si quieres que aplique a todos tus repositorios locales, usa `git config --global commit.template ~/.gitmessage` y coloca la plantilla en tu home.

## Flujo de trabajo (branching)

Usamos **GitHub Flow**: `main` siempre debe estar en estado desplegable.

1. Sincroniza tu rama `main` local:

   ```bash
   git checkout main
   git pull upstream main
   ```

2. Crea una rama descriptiva a partir de `main`:

   ```bash
   git checkout -b tipo/descripcion-breve
   ```

   Prefijos sugeridos: `feat/`, `fix/`, `docs/`, `refactor/`, `test/`, `chore/`.

   Ejemplo: `feat/login-oauth`, `fix/error-timeout-api`.

3. Trabaja en commits pequeños y atómicos.
4. Sube tu rama y abre un Pull Request contra `main`.

**No hagas commits directamente sobre `main`.** Si `main` tiene protección de rama (recomendado), esto se rechazará automáticamente.

## Convención de commits

Seguimos [Conventional Commits](https://www.conventionalcommits.org/es/):

```
<tipo>(<alcance opcional>): <descripción breve en imperativo>

[cuerpo opcional explicando el porqué, no el qué]

[footer opcional: BREAKING CHANGE, Closes #123]
```

**Tipos permitidos:**

| Tipo       | Uso                                                         |
|------------|--------------------------------------------------------------|
| `feat`     | Nueva funcionalidad                                          |
| `fix`      | Corrección de bug                                            |
| `docs`     | Cambios solo en documentación                                |
| `style`    | Formato, espacios, punto y coma (sin cambios de lógica)      |
| `refactor` | Cambio de código que no corrige bug ni añade funcionalidad   |
| `test`     | Agregar o corregir pruebas                                   |
| `chore`    | Tareas de mantenimiento (build, dependencias, config)        |
| `perf`     | Mejora de rendimiento                                        |
| `ci`       | Cambios en integración continua                              |

**Ejemplo:**

```
feat(auth): agregar soporte para login con GitHub

Se integra OAuth de GitHub como proveedor adicional.
Closes #42
```

## Pull Requests

- Un PR debe resolver **una sola cosa** (feature, fix o mejora concreta). Evita PRs mixtos.
- Título del PR siguiendo la misma convención que los commits.
- Descripción clara: qué cambia, por qué, y cómo probarlo.
- Vincula el issue relacionado con `Closes #<número>` si aplica.
- Asegúrate de que los checks de CI pasen antes de solicitar revisión.
- Responde a los comentarios de revisión con commits adicionales (evita `git push --force` sobre ramas compartidas salvo que sea tu propia rama de PR y lo comuniques).
- Una vez aprobado, el mantenedor hará el merge (por defecto: *squash and merge*, para mantener el historial de `main` limpio).

### Actualizar tu rama con los últimos cambios de `main`

Opción recomendada (evita reescribir historial si el PR ya tiene revisiones):

```bash
git checkout tu-rama
git fetch upstream
git merge upstream/main
```

Alternativa (historial más limpio, pero reescribe commits — solo en ramas propias, no compartidas):

```bash
git fetch upstream
git rebase upstream/main
```

## Reportar issues

- Verifica que el issue no exista ya.
- Usa las plantillas de issue si están disponibles (`.github/ISSUE_TEMPLATE/`).
- Incluye: pasos para reproducir, comportamiento esperado vs. actual, versión/entorno.
- Para vulnerabilidades de seguridad, **no abras un issue público**; consulta [`SECURITY.md`](./SECURITY.md) si existe, o repórtalo de forma privada mediante GitHub Security Advisories.

## Firma de commits (opcional pero recomendado)

Para verificar la autoría de tus commits, puedes firmarlos con GPG o SSH:

```bash
git config commit.gpgsign true
git config user.signingkey <tu-key-id>
```

Consulta la [documentación de GitHub sobre commits verificados](https://docs.github.com/en/authentication/managing-commit-signature-verification) para más detalles.

## Código de conducta

Al participar en este proyecto, aceptas cumplir con nuestro [Código de Conducta](./CODE_OF_CONDUCT.md) (si existe en el repositorio). Sé respetuoso y constructivo en issues, PRs y discusiones.

---

¿Dudas? Abre una discusión con la etiqueta `question` o contacta a los mantenedores.
