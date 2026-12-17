# Agenda Players

Calendario compartido del grupo: muestra el turno 7×7 de Carlos (trabajo amarillo, viaje naranjo, descanso verde) y los días en que cada uno está disponible, con notas por día y un resumen de los días en que coincidimos los 4.

App: https://carlosleivalizama.github.io/agenda-players/

## Cómo entrar (amigos)
1. Abre el link en el celular (Chrome en Android, Safari en iPhone).
2. Instálala: Android → menú ⋮ → "Agregar a la pantalla principal" / "Instalar app". iPhone → Compartir → "Agregar a inicio".
3. Abre el ícono, toca "Entrar con Google" con el correo que le diste a Carlos y escribe tus iniciales.

## Técnica
- Página estática (GitHub Pages) + Firebase (proyecto `agenda-players-bc3b7`, plan Spark gratuito): Authentication con Google y Firestore.
- Datos: `marcas/<uid>` = `{ini, dias[], notas{}}`. Cada uno escribe solo su documento; Carlos puede corregir cualquiera.
- Acceso: solo los correos autorizados en las reglas de Firestore (se editan en la consola de Firebase; no se guardan en este repositorio público).
- La configuración de Firebase en `index.html` es pública por diseño (no es una clave secreta); la seguridad está en las reglas.
- Ciclo del turno: ancla miércoles 25-11-2026 = día 1 de trabajo (`ANCLA` y `estado()` en `index.html`).
