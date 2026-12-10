# SILMA — Sistema Libre de Monitoreo de Lluvias de Ayacucho

SILMA publica información meteorológica referencial para Ayacucho. No constituye una alerta oficial ni sustituye a SENAMHI, INDECI o CENEPRED.

## Acceso público

- [Aplicación web](https://silma-app.pages.dev) y [código del frontend](https://github.com/Steve-Smith-CODE/silma-app).
- [Este repositorio integrador](https://github.com/Steve-Smith-CODE/silma) contiene el README y referencias Git a los componentes. No contiene el código privado.
- [SILMA Project](https://github.com/users/Steve-Smith-CODE/projects/1) es privado y requiere autorización.

| Directorio | Repositorio | Visibilidad del código |
| --- | --- | --- |
| `app/` | `Steve-Smith-CODE/silma-app` | Pública |
| `api/` | `Steve-Smith-CODE/silma-api` | Privada |
| `docs/` | `Steve-Smith-CODE/silma-docs` | Privada |

Los tres componentes conservan sus propios historiales. Este repositorio fija un commit de cada uno mediante submódulos; actualizar un submódulo requiere un commit nuevo en el integrador.

## Clonar el contenido público

```bash
git clone https://github.com/Steve-Smith-CODE/silma.git
cd silma
git submodule update --init app
```

La clonación anónima con `--recurse-submodules` no puede descargar `api/` ni `docs/` porque son privados. La aplicación publicada sigue disponible sin acceso a esos repositorios.

## Acceso para desarrolladores autorizados

El responsable debe conceder acceso a `silma-api`, `silma-docs` y al Project. Después, autentica GitHub CLI en tu equipo y configura Git para utilizar esa sesión:

```bash
gh auth login -h github.com
gh auth setup-git
git clone --recurse-submodules https://github.com/Steve-Smith-CODE/silma.git
```

En una copia pública ya existente, ejecuta `git submodule update --init --recursive` después de recibir acceso. Consulta `app/README.md`, `api/README.md` y `docs/operations/installation.md` para desarrollar cada componente. Nunca copies credenciales a Git, a archivos de configuración rastreados ni a issues.

## Seguridad y operación

Los despliegues de Cloudflare usan variables y secretos configurados fuera del código. La API de pronóstico expone datos referenciales de solo lectura; el código del Worker permanece privado. Reporta posibles fugas de credenciales por un canal privado al responsable del proyecto.

Cada submódulo conserva su licencia y sus avisos.
