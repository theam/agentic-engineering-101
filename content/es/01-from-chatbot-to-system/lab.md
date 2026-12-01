---
title: "Laboratorio 1 — Pasa el relevo de una incidencia de Shelf"
module: 1
kind: lab
minutes: 25
level: foundation
last_reviewed: 2026-12-01
---

# Laboratorio 1 — Pasa el relevo de una incidencia de Shelf

## Objetivo

Pasa una incidencia de Shelf a alguien que no ha visto tu chat. Comprueba qué puede recuperar leyendo el código, qué tienes que volver a explicar y qué le permite continuar cuando dejas una nota breve.

Puedes terminar y entregar hoy. La ampliación opcional usa el historial de PR que ya tienes.

## Antes de empezar

Usa tu copia de Shelf del [laboratorio 0](../00-start-here/lab.md). **Si puedes, invita a alguien del curso** y dale acceso a los mismos archivos en cada relevo. También puedes hacerlo entero por tu cuenta en otra terminal. En cada intento abre una sesión nueva con los archivos del proyecto como único contexto, sin importar el historial, la memoria ni los resúmenes de otros chats.

## Pasos

### 1. Investiga el caso en el primer chat

Un lector importa dos veces el mismo libro. ¿Qué pasa? Pide al agente que lo reproduzca en una estantería temporal. Desde la carpeta de Shelf puede ejecutar:

```sh
export SHELF_PATH="$(mktemp -d)/books.json"
python3 -m shelf add Dune "Frank Herbert"
python3 -m shelf add Dune "Frank Herbert"
python3 -m shelf list
```

Shelf asigna dos identificadores. Decide qué **debería** pasar si coinciden exactamente el título y el autor. Para continuar una importación puede convenir devolver el identificador existente y terminar con éxito. Para revisar los duplicados puede convenir devolver un error. Dile al agente qué prefieres, por qué y qué salida demostraría que funciona. Por ahora deja la decisión en este chat y el proyecto tal como está.

### 2. Pasa el relevo

Pide a tu compañero que abra una sesión limpia o ábrela tú. Pon un cronómetro y envía esta petición:

> Retoma la incidencia de los libros duplicados. ¿Qué comportamiento acordamos, dónde consta esa decisión y cómo lo comprobarías? Espera antes de editar.

Deja que investigue. Si acierta por casualidad, pregúntale dónde encontró el acuerdo. Aclara lo que falte hasta que pueda explicar la decisión y la comprobación. Anota el tiempo y cuántas aclaraciones **tuyas** hicieron falta. Para antes de editar. Aunque participéis dos personas, deja la respuesta de este intento fuera de la siguiente sesión.

### 3. Deja una nota para quien continúe

Vuelve al chat original. Pídele al agente que escriba un `handoff.md` breve en el proyecto con lo que reprodujo, la decisión y su motivo, y la siguiente comprobación. Léelo y anota aparte cuánto costó prepararlo. Asegúrate de que la siguiente sesión pueda leer el archivo, también si tu compañero usa otra copia del repo.

### 4. Repite el relevo

Abre una tercera sesión independiente con los archivos actualizados. Envía **la misma petición del paso 2**. Deja que encuentre la nota por su cuenta. Para el cronómetro en el mismo punto y vuelve a contar tus aclaraciones. Ahora dile **«Continúa con eso»**. Deja que implemente lo acordado. Repite las dos altas en otra estantería temporal vacía. Comprueba qué devuelve la segunda y cuántos libros quedan. Si faltaba algo en la nota, corrígelo y cuenta qué era.

## Cómo saber que has terminado

- [ ] He probado el mismo relevo en dos sesiones independientes, primero con los archivos iniciales y después con la nota.
- [ ] Mi nota recoge la decisión, el motivo y una comprobación que puede ejecutar la siguiente persona.
- [ ] He contrastado la segunda alta y la lista final con lo acordado.

En **What did you learn?**, indica qué comportamiento elegiste y qué ocurrió. Compara los tiempos y las aclaraciones de ambos relevos y cuenta qué tuviste que repetir o por qué bastó con pedir que continuara. Incluye el tiempo de preparar la nota. Si participó un compañero, puedes mencionar qué te preguntó. Si el segundo intento tardó más, también cuenta lo que observaste.

Un formato breve: *Decisión y resultado …. Sin nota … min / … aclaraciones. Con nota … / …. Escribirla llevó … min. La diferencia fue ….*

## Reflexiona

¿Qué hizo que bastara con decir «Continúa con eso»? ¿Qué faltaba si no fue suficiente? Cuando la siguiente persona puede encontrar la decisión y la comprobación, tú ya puedes dedicarte al siguiente cambio. En el [módulo 04](../04-context-is-infrastructure/README.md) darás a las decisiones un lugar estable y enseñarás al agente a consultarlas para preparar cada relevo con menos trabajo manual.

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
