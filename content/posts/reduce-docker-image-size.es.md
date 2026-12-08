---
title: "Cómo reducir el tamaño de tu imagen de Docker de 1,4 GB a 216 MB"
slug: "reducir-tamano-imagen-docker"
description: "Seis cambios sencillos en tu Dockerfile para que una aplicación de Node pase de ocupar 1,4 GB a 216 MB, con las mismas funcionalidades."
summary: "Seis cambios sencillos en tu Dockerfile para que una aplicación de Node pase de ocupar 1,4 GB a 216 MB, con las mismas funcionalidades."
date: 2026-11-23T19:49:40+01:00
draft: false
tags: ["docker", "devops"]
---

{{< youtube UDv-hER9rGo >}}

Estás desarrollando una aplicación y quieres que se ejecute igual en tu ordenador, en el de tu compañero y en el servidor de producción. Decides usar Docker, encuentras que hay una imagen oficial de Node, y como tu aplicación es JavaScript, perfecto. Haces tu primer `docker build` y ves que la imagen ocupa **1,4 GB**. Eso es una locura.

Vamos a ver cómo bajarla hasta **216 MB** (6,5 veces menos) sin perder ninguna funcionalidad. Uso Node porque es lo que tenía a mano, pero casi todos los trucos valen para cualquier lenguaje.

La aplicación de ejemplo es una API con Express, SQLite y Zod, escrita en TypeScript y con un módulo nativo (`better-sqlite3`), que suele dar guerra con Docker. Tienes todo el código [en GitHub](https://github.com/arturo-source/youtube-resources/tree/main/docker-image-size), con una carpeta por cada paso, así que puedes comparar cualquiera con la anterior usando `diff -r`.

## Primero, medir

Antes de tocar nada hay que saber qué estamos arreglando. Construye la imagen y mira cuánto ocupa:

```sh
docker build -t app:antes .
docker image ls app
```

Y si quieres saber **dónde** está el tamaño, `docker history` te enseña cada capa de la imagen y lo que pesa:

```sh
docker history app:antes
```

Fíjate en que las primeras capas, las de abajo, son la imagen de Node, y casi todo lo demás son unos 700 MB de herramientas que mi aplicación ni toca. Y luego hay unos 140 MB que son de mi imagen. Mi código no pesa 140 MB, ni de lejos, así que algo está fallando.

Para que te hagas una idea, este es el Dockerfile del que partimos, con todo lo que se suele hacer sin pensar:

```dockerfile
FROM node:26
WORKDIR /app
COPY . .
RUN apt-get update && apt-get install -y curl
RUN npm install
RUN npm run build
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

## 1. Cambiar la imagen base

Lo primero que hago es ir a la página de la imagen en Docker Hub. Hay mucha gente que no sabe que casi todas las imágenes oficiales tienen variantes: la normal (`node:26`), la `slim` y la `alpine`.

La normal está basada en Debian, con un montón de paquetes que sirven para casi cualquier cosa. La `slim` también está basada en Debian, pero le han borrado todo lo que no es necesario para correr Node. Y la `alpine` está basada en Alpine Linux, que es otra distribución completamente distinta, y con ventajas e inconvenientes que veremos al final.

El cambio es una línea:

```dockerfile
FROM node:26-slim
```

Con solo añadir `-slim` pasamos de **1,4 GB a 420 MB**. Gratis. Y si usas Python u otro lenguaje, mira si su imagen tiene también la versión slim, normalmente sí.

Si vuelves a hacer `docker history` verás que los 700 MB de antes ya no existen.

## 2. El .dockerignore (y una sorpresa)

Ahora tenemos un problema. Si abres un contenedor y haces un `cat` del `.env`:

```sh
docker run --rm app:antes cat .env
```

verás que **tu `.env` está dentro de la imagen**, con todas tus contraseñas. Esto es un problema de seguridad, porque cualquiera que tenga la imagen puede leerlo. Es el `COPY . .` del Dockerfile, que copia absolutamente todo lo que hay en la carpeta: el `node_modules` de tu ordenador, el `.git`, los logs...

Igual que en Git tienes un `.gitignore` para no publicar tu `.env` o tus dependencias, en Docker tienes un `.dockerignore`. Es un fichero que va junto al Dockerfile, sin nada más que configurar:

```
node_modules
dist
.git
.env
*.log
logs
README.md
```

Construyes de nuevo y... sorpresa, **la imagen ahora ocupa más: 457 MB** (antes 420). ¿Te lo esperabas? Y este post va de que ocupe menos.

Lo bueno es que el `.env` ya no está dentro de la imagen. Y además el contexto de build (lo que Docker envía antes de empezar) ha pasado de 132 MB a 0,14 MB, así que los builds arrancan antes. Pero el tamaño es otra historia, y para entenderlo hay que mirar otra vez `docker history`.

Lo que pasa es que antes el `node_modules` venía copiado de mi ordenador, y `npm install` no tenía casi nada que descargar. Ahora el `COPY` ya no lo trae, y el `npm install` descarga las dependencias dentro de la imagen, **más la caché de npm**, que se queda guardada en `/root/.npm`. Y no solo eso: está instalando también las `devDependencies` (TypeScript, ESLint, Vitest...), que en producción no hacen falta para nada. Es decir, por querer ahorrarte el `node_modules` ahora tienes dos cosas: el `node_modules` y la caché de npm.

Hay dos soluciones, y las dos merecen la pena.

## 3. Multi-stage build

Multi-stage significa que el Dockerfile tiene más de un `FROM`. La primera etapa compila la aplicación, y la segunda es la imagen final, que solo copia el resultado de la primera. Todo lo que se quede en la primera etapa, **no viaja a la imagen final**.

```dockerfile
FROM node:26-slim AS build
WORKDIR /app
COPY . .
RUN npm install --ignore-scripts
RUN npm run build

FROM node:26-slim
WORKDIR /app
RUN apt-get update && apt-get install -y curl
COPY package*.json ./
RUN npm ci --ignore-scripts --omit=dev
COPY --from=build /app/dist ./dist
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

Fíjate en tres cosas:

- La primera etapa se llama `build` (con `AS build`), para poder referirnos a ella luego.
- En la etapa final instalamos las dependencias con `--omit=dev`. Esto no es de Docker sino de npm: no instala TypeScript ni nada que solo sirva para compilar, porque la aplicación en producción no lo usa.
- Con `COPY --from=build` copiamos solo la carpeta `dist` de la etapa anterior, que es donde está la aplicación ya construida.

Resultado: **343 MB**. Si haces `docker history` verás que el `COPY . .` que ocupaba 140 MB ya no existe en la imagen final, y que el `npm install` pasa de 180 MB a unos 60 MB.

Una nota sobre `--ignore-scripts`: sin el `node_modules` de mi ordenador, `npm install` intentaba compilar `better-sqlite3`, y la imagen slim no trae ni Python ni g++. Como el módulo ya trae binarios precompilados, no hace falta compilar nada y por eso lo desactivo.

## 4. Instalar y limpiar en la misma capa

El siguiente truco es de nuevo no instalar cosas que no necesitas. Ya hemos visto que con `--omit=dev` no se instalan las herramientas de desarrollo, pero hay más: mi aplicación necesita `curl` en el contenedor, así que lo instalo con `apt`.

Cuando haces `apt install`, muchas veces se instala algo más aparte de lo que pedías. Con `--no-install-recommends` le dices que no instale nada más que lo estrictamente necesario para que `curl` funcione. Y además hay que borrar las listas de paquetes que `apt update` ha descargado, porque no sirven de nada una vez instalado todo, y la aplicación va a funcionar exactamente igual sin ellas.

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
```

Y aquí viene lo importante: **todo esto tiene que ir en el mismo `RUN`**, unido con `&&`. Si lo separas en dos `RUN`, el segundo borrará las listas, sí, pero Docker funciona por capas.

Cada línea de tu Dockerfile es una capa, como las de una cebolla, y vas construyendo sobre ellas. Si en una capa instalas algo y en la siguiente lo borras, no quitas lo anterior, solo lo tapas: la capa que lo descargó sigue ahí pesando lo mismo, y cuantas más capas añades, más grande se vuelve la cebolla. Por eso hay que borrar en la misma capa donde se crea.

Con este cambio la imagen baja a **316 MB**, y la capa de `apt` pasa de unos 54 MB a unos 13 MB.

## 5. Ordenar las capas y cachear npm (extra)

Este paso casi no reduce la imagen (14 MB), pero lo pongo porque es de los que más se agradecen: hace que tus builds sean mucho más rápidas, y tus pipelines de GitHub te lo van a agradecer.

Hasta ahora hacíamos `COPY . .`, es decir, "cópiame todo lo que hay en mi directorio". El problema es que cada vez que cambias una línea de código, Docker invalida esa capa y todas las siguientes, incluido el `npm install`. Lo que hacemos es copiar primero solo el `package.json`, que es lo que describe las dependencias y cambia mucho menos que tu código. Así, mientras no toques las dependencias, el `npm ci` sale de la caché de Docker, y el código, que es lo que más cambia, va al final.

Además le añadimos esa cosa rara que pone `--mount=type=cache`:

```dockerfile
FROM node:26-slim AS build
WORKDIR /app
COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --ignore-scripts
COPY tsconfig.json ./
COPY src ./src
RUN npm run build
```

Con esto le decimos a Docker que guarde la caché de npm en **tu máquina** (o en la máquina donde corran tus pipelines), y no en la imagen. Si usaras Python sería la caché de pip, y funciona igual con cualquier gestor de paquetes. Esa caché ya no se queda dentro de la imagen, y además sirve para que la siguiente build sea más rápida si cambias el `package.json` para añadir una dependencia.

En mi caso, al editar una línea de código el rebuild pasó de unos 10 s a unos 2 s, y al tocar las dependencias de unos 12 s a unos 4 s. La imagen baja a **302 MB**.

## 6. Distroless

Y el paso final para que la imagen sea lo más pequeña posible, sin que la aplicación pierda funcionalidad, es usar una imagen que no tenga casi nada.

Existe una imagen reservada de Docker que se llama `scratch`, que no tiene absolutamente nada. Podrías hacer `FROM scratch` y ejecutar lo que quieras encima. El problema es que es bastante probable que algo falle: por ejemplo, si tu aplicación hace una llamada HTTPS a otro servicio, no tendrás los certificados que necesita el sistema para comprobar que la conexión es de fiar.

Por eso Google proporciona unas imágenes llamadas **distroless**. Son algo parecido a `scratch`, pero con lo estrictamente necesario para que funcione tu aplicación (en este caso Node, los certificados y poco más), y están basadas en Debian 13. Volvemos a aprovechar el multi-stage, pero ahora con tres etapas:

```dockerfile
FROM node:26-slim AS build
WORKDIR /app
COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --ignore-scripts
COPY tsconfig.json ./
COPY src ./src
RUN npm run build

FROM node:26-slim AS deps
WORKDIR /app
COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --ignore-scripts --omit=dev

FROM gcr.io/distroless/nodejs26-debian13
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
EXPOSE 3000
CMD ["dist/index.js"]
```

La primera etapa compila (como antes), la segunda instala solo las dependencias de producción, y la final coge la imagen distroless y copia el `node_modules` y la aplicación construida. Ni rastro de `apt`, ni de TypeScript, ni de la caché de npm.

Resultado: **216 MB**, de los cuales unos 178 son de la propia imagen base de distroless. Seis veces y media menos que el 1,4 GB del principio.

Eso sí, tiene un precio. Como solo contiene lo necesario para correr la aplicación, **no tiene shell**. Si ahora intentas abrir una con `docker exec -it app sh`, no puedes. Por eso se llama distroless. Tampoco puedes hacer un `HEALTHCHECK` con `curl`, porque `curl` ya no está.

Si necesitas una shell para depurar, Google también proporciona la misma imagen con la etiqueta `:debug`, que sí viene con shell:

```dockerfile
FROM gcr.io/distroless/nodejs26-debian13:debug
```

## Extra: ¿y Alpine?

Antes te dije que volveríamos a Alpine. Es el mismo multi-stage del paso 3, pero usando `node:26-alpine` en todas las etapas (y `apk add --no-cache curl` en vez de `apt`).

El resultado es **224 MB**: más de cien megas menos que con Debian slim (343 MB), y solo 8 MB más que distroless. Y a cambio sí tienes una shell para depurar la aplicación si la necesitas.

Cambiar de Debian a Alpine suena muy tentador, y yo te recomiendo que lo pruebes con tu aplicación. Pero a veces da problemas, sobre todo con conectores de bases de datos, con librerías de inteligencia artificial o para manipular imágenes. La razón es que Alpine utiliza una librería de C distinta (`musl` en vez de `glibc`), y muchas dependencias están pensadas para funcionar con Debian. Me pasó incluso con este ejemplo: con la versión 11 de `better-sqlite3` la aplicación fallaba al arrancar con un `fcntl64: symbol not found`, porque el binario era el de glibc. Con la 13, que ya trae binarios para musl, funciona. Aun así, nunca está de más probar: puedes llegar a ahorrarte unos ~100MB.

## Resumen

| Paso | Tamaño |
| --- | --- |
| 0. Punto de partida (`node:26`, `COPY . .`) | 1,4 GB (1399,2 MB) |
| 1. Base `node:26-slim` | 420 MB |
| 2. `.dockerignore` | 457 MB |
| 3. Multi-stage | 343 MB |
| 4. Limpiar `apt` en la misma capa | 316 MB |
| 5. Orden de capas y caché de npm (extra) | 302 MB |
| 6. Distroless | 216 MB |
| Extra: Alpine + multi-stage | 224 MB |

Son 1399,2 MB contra 216,1 MB, un 84,6 % menos. Todas las medidas son con `--no-cache`, con Docker 29.9.2 y Node 26, y puedes reproducirlas con el script `medir.sh` del repositorio, que además comprueba que la API sigue respondiendo en cada paso.

Si solo vas a hacer una cosa de todo esto, que sea cambiar a `-slim` y añadir un `.dockerignore`. Son dos minutos y, aunque el segundo no baje el tamaño, evita que subas tus contraseñas a un registro público. El resto ya depende de cuánto te importe cada megabyte.
