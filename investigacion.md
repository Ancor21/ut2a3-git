# Investigación: cortafuegos desactivado

**Nombre y apellidos:** Ancor Perez Newland

## Problema detectado
El cortafuegos del servidor estaba desactivado (`firewall=no`) y no se sabía cuándo se produjo el cambio.

## Comandos de Git utilizados en la investigación
- `git log --oneline`
- `git show 0ea57a0`
- `git diff ca4cc8b 0ea57a0`
- `git diff f38e60f 0ea57a0`
- `git diff 0ea57a0 HEAD`
- `git show ca4cc8b:servidor.conf`

## Commit que introdujo el error
- Identificador: `0ea57a0`
- Mensaje: "Actualizacion de seguridad"

## Cómo lo localicé
Con `git log --oneline` vi la lista de commits y el mensaje "Actualizacion de seguridad" era sospechoso. Con `git show 0ea57a0` comprobé que ese commit cambió `firewall=si` por `firewall=no`. Con `git diff` entre el commit anterior (`ca4cc8b`) y ese commit confirmé que es el primero donde el cortafuegos aparece desactivado, ya que en el commit anterior todavía tenía `firewall=si`.

## Recuperación de una versión anterior
Comando: `git checkout ca4cc8b -- servidor.conf`

- **¿Qué versión del archivo he recuperado?** La del commit "Cambio de puerto" (`ca4cc8b`), la última anterior al error, con `firewall=si`.
- **¿Se han perdido temporalmente las modificaciones posteriores?** Sí. En el archivo de trabajo desaparecieron `index=inicio.html` y `max_conexiones=100`, porque esa versión antigua no los incluye.
- **¿Han desaparecido los commits posteriores del historial?** No. `git log` sigue mostrando todos los commits; solo cambió el contenido del archivo en el directorio de trabajo y en el área de staging.
- **¿Por qué no conviene usar esta versión antigua como solución definitiva?** Porque se perderían cambios válidos (la página `inicio.html` y el límite de 100 conexiones). Lo correcto es corregir solo la línea del cortafuegos.

## Cambios que debían conservarse
- Puerto 8080
- Página principal `inicio.html`
- Límite de 100 conexiones (`max_conexiones=100`)

## Solución definitiva
Restaurar la versión más reciente (`HEAD`) con `git restore --source=HEAD --staged --worktree servidor.conf`, cambiar únicamente `firewall=no` por `firewall=si` y registrar el cambio con el commit "Correccion de configuracion de seguridad".

## Utilidad de Git en archivos de configuración
Git guarda el historial completo de cambios: permite saber qué se cambió y cuándo, comparar versiones, recuperar una versión anterior y corregir errores puntuales sin perder el resto de modificaciones válidas.
