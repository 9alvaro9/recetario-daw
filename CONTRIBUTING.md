# Cómo contribuir al recetario

## Normas

- **Nunca trabajes en `main`.** Crea una rama para cada PR:
  - Parte 1: `receta-<tu-usuario>`
  - Parte 2: `indice-<tu-usuario>`
- **Una PR, un cambio.** La receta y su línea en el índice van en PR distintas.
- **Toca solo lo tuyo.** No modifiques ni borres recetas ni líneas de otros compañeros.
- **Mensajes de commit claros**, por ejemplo: `Añado la receta de gazpacho` o `Añado gazpacho al índice`.
- **Sin datos personales.** Firma con tu nombre y las iniciales de tus apellidos.

## Parte 1: tu receta

- Copia [`recetas/_plantilla.txt`](recetas/_plantilla.txt) y rellénala. Tienes un ejemplo en [`recetas/tortilla-de-patatas-profe.txt`](recetas/tortilla-de-patatas-profe.txt).
- Nombre del fichero: el nombre de la receta en **minúsculas, sin tildes ni eñes y con guiones**, seguido de tu usuario y con extensión `.txt`: `recetas/gazpacho-anagarcia.txt`.

## Parte 2: el índice

- Añade **una sola línea** al **final** de [`indice.txt`](indice.txt).
- Formato: `Nombre de la receta | recetas/nombre-del-fichero.txt | @tu-usuario`
- La ruta tiene que coincidir **exactamente** con el nombre de tu fichero.

## Si el profesor pide cambios

No cierres la PR ni abras otra. Haz los cambios en **la misma rama**, haz commit y `git push`: la PR se actualiza sola.

## Si GitHub avisa de conflictos

Sincroniza tu rama con el repositorio original y resuelve el conflicto en local:

```bash
git fetch upstream
git merge upstream/main
# edita indice.txt, deja TODAS las líneas y borra las marcas <<<<<<< ======= >>>>>>>
git add indice.txt
git commit
git push
```
