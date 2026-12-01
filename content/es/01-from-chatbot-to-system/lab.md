---
title: "Laboratorio 1 — Pasa el relevo de una incidencia de Shelf"
module: 1
kind: lab
minutes: 35
level: foundation
last_reviewed: 2026-12-01
---

# Laboratorio 1 — Pasa el relevo de una incidencia de Shelf

## Objetivo

Retoma el trabajo de ayer con una frase: «Continúa con la importación de libros». Vas a construir media funcionalidad, pasar el relevo y comprobar cuántas explicaciones te ahorras al guardar una decisión junto al código. Al acabar tendrás un importador que funciona y habrás medido qué te ayudó a continuar.

## Antes de empezar

Ten a mano tu copia de Shelf del [laboratorio 0](../00-start-here/lab.md).

## Pasos

### 1. Planifica la importación y construye la primera parte

Abre un chat o una terminal nueva de tu agente en la carpeta de Shelf. Crea una rama para este laboratorio a partir de tus cambios del lab 0. Ejecuta `python3 -m shelf list` para ver qué libros conservas.

Quieres importar una lista de lectura desde un archivo de texto. Pídele al agente un plan en dos pasos para `shelf import FILE`. Cada línea lleva un título y un autor separados por un tabulador. Primero hay que importar un libro nuevo. Después hay que resolver qué ocurre si ya existe una fila con **el mismo título y autor**. Decide qué te conviene. Por ejemplo, puedes saltarte el duplicado, mostrar el ID existente y seguir con la importación, o parar con un error para que el lector revise el archivo. Cuéntale al agente qué eliges y por qué.

Pídele que implemente y pruebe **solo la importación de un libro nuevo** y haga un primer commit. De momento, deja el plan y la decisión sobre duplicados en ese chat. Prueba el comando con un libro que falte en tu lista. Por ejemplo, desde la raíz del proyecto:

```sh
printf 'A Wizard of Earthsea\tUrsula K. Le Guin\n' > import-example.tsv
python3 -m shelf import import-example.tsv
python3 -m shelf list
```

Comprueba que el libro aparece una vez. Conserva el archivo. Al importarlo otra vez tendrás un duplicado real con el que probar tu decisión.

### 2. Pasa el relevo a mitad de la tarea

Puedes invitar a alguien de tu equipo o del curso, o hacer tú mismo de «yo del mañana» en una sesión nueva del agente. Dale acceso a la rama con el primer commit. Si usa otra copia, sube la rama para que pueda descargarla. Dale a la nueva sesión solo el proyecto y esta petición:

> Continúa con la importación de libros. Antes de editar, dime por dónde vas a seguir.

Empieza a medir cuando envíes la petición. ¿Sabe qué queda pendiente y qué comportamiento habíais acordado? Si acierta, pregúntale dónde ha encontrado la decisión. Aclárale lo que necesite. Para cuando pueda explicar el comportamiento acordado y cómo comprobarlo. Apunta cuánto tardaste y cuántas aclaraciones diste. Deja el código en el primer commit.

### 3. Guarda el plan original junto al código

Vuelve al primer chat. Pídele al agente que guarde el plan en `issues/import-books/plan.md`. Bastan unas líneas sobre qué funciona ya, qué decidiste para los duplicados y por qué, y qué debería observar el siguiente test. Léelo, haz commit en la misma rama y apunta cuánto tardaste. Si la otra persona usa otra copia, sube el commit.

### 4. Retoma y termina la importación

Abre otra sesión nueva en la rama que ya tiene el plan. Envía **la misma petición** del paso 2, sin darle la ruta del plan. Mide hasta el mismo punto y cuenta las aclaraciones. Ahora dile **«Continúa»**. Deja que termine el caso del duplicado y añada un test de regresión.

Desde la copia donde tienes tus libros, vuelve a importar el mismo archivo. Comprueba el mensaje, el código de salida (`echo $?` justo después de importar) y la lista: el libro original debería seguir apareciendo una sola vez. Ejecuta `python3 -m unittest`, revisa el diff y abre un PR en tu repositorio de Shelf con el plan, el código y los tests. Si el PR del lab 0 sigue abierto, usa su rama como destino para que el nuevo PR muestre solo los cambios de este laboratorio.

## Cómo saber que has terminado

- [ ] He probado la misma petición antes y después de guardar el plan y he registrado ambos relevos.
- [ ] Mi PR incluye el plan, el importador y los tests para un libro nuevo y uno duplicado.
- [ ] He repetido la importación y comprobado el resultado frente a la decisión que tomamos.

Pega la URL del PR en **Link to your work**. En **What did you learn?**, compara los dos intentos: tiempos, aclaraciones y qué tuviste que repetir o pudiste continuar directamente. Incluye cuánto tardaste en guardar el plan y qué ocurrió en la segunda importación. Si participó otra persona, puedes contar qué preguntó. Que el segundo intento tarde más también es un resultado válido.

## Reflexiona

¿Qué encontró la siguiente sesión en el plan que solo podía adivinar leyendo el código? Esa es una decisión que podrás ahorrarte reconstruir la próxima vez. En el [módulo 04](../04-context-is-infrastructure/README.md) darás a estas decisiones un lugar habitual para que los agentes sepan dónde buscarlas.

## Para ir más allá

Calcula **hoy** un punto de partida privado con el historial de un repositorio en el que ya trabajes. Dentro del repo, usa la [CLI de GitHub](https://cli.github.com/manual/gh_pr_list). Ajusta las fechas, ambas incluidas, a los 28 días anteriores al comienzo del curso. Por ejemplo:

```sh
window=2026-11-03..2026-11-30
gh pr list --state merged --author '@me' --limit 1000 \
  --search "merged:$window" --json createdAt,mergedAt --jq '
  map(((.mergedAt | fromdateiso8601) - (.createdAt | fromdateiso8601)) / 3600) |
  sort | length as $n |
  if $n >= 1000 then error("Range too large: use a smaller repository")
  else {merged: $n, median_hours: (if $n == 0 then null
    elif $n % 2 == 1 then .[($n/2 | floor)]
    else ((.[($n/2)-1] + .[$n/2])/2) end)} end'
```

Guarda las fechas, el repositorio, el comando, el número de PR tuyas integradas y la mediana de horas entre abrirlas e integrarlas. Es tiempo transcurrido, incluidas las esperas de revisión. Si hubo cero PR, la mediana queda vacía. Para incluir el ejercicio en tu entrega, añade solo las fechas y los dos resultados agregados a tu reflexión. Conserva en privado los detalles del repo y de las PR. Cuando apliques en tu trabajo una práctica de los siguientes módulos, apunta desde cuándo la usas. En el [laboratorio 10](../10-your-30-day-plan/lab.md) repetirás la medida en el mismo repo para otro periodo de 28 días.
