---
title: "How to reduce your Docker image size from 1.4 GB to 216 MB"
description: "Six simple changes to your Dockerfile to take a Node app from 1.4 GB down to 216 MB, with the same features."
summary: "Six simple changes to your Dockerfile to take a Node app from 1.4 GB down to 216 MB, with the same features."
date: 2026-11-23T19:49:42+01:00
draft: false
tags: ["docker", "devops"]
---

{{< youtube UDv-hER9rGo >}}

You're developing an app and you want it to run the same on your computer, on your teammate's, and on the production server. You decide to use Docker, you find an official Node image, and since your app is JavaScript, perfect. You run your first `docker build` and the image takes up **1.4 GB**. That's crazy.

Let's see how to bring it down to **216 MB** (6.5 times smaller) without losing any functionality. I use Node because it's what I had at hand, but almost every trick works for any language.

The example app is an API with Express, SQLite and Zod, written in TypeScript and with a native module (`better-sqlite3`), which usually gives trouble with Docker. You have all the code [on GitHub](https://github.com/arturo-source/youtube-resources/tree/main/docker-image-size), with one folder per step, so you can compare any of them with the previous one using `diff -r`.

## First, measure

Before touching anything you need to know what you're fixing. Build the image and check how big it is:

```sh
docker build -t app:before .
docker image ls app
```

And if you want to know **where** the size comes from, `docker history` shows every layer of the image and how much it weighs:

```sh
docker history app:before
```

Notice that the first layers, the ones at the bottom, are the Node image, and almost everything else is about 700 MB of tools that my app doesn't even touch. Then there are about 140 MB that come from my own image. My code doesn't weigh 140 MB, not even close, so something is wrong.

To give you an idea, this is the Dockerfile we start with, with everything people usually do without thinking:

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

## 1. Change the base image

The first thing I do is go to the image's page on Docker Hub. Many people don't know that almost every official image has variants: the regular one (`node:26`), the `slim` one and the `alpine` one.

The regular one is based on Debian, with a lot of packages that are useful for almost anything. The `slim` one is also based on Debian, but they've deleted everything that isn't needed to run Node. And the `alpine` one is based on Alpine Linux, which is a completely different distribution, with pros and cons that we'll see at the end.

The change is one line:

```dockerfile
FROM node:26-slim
```

Just by adding `-slim` we go from **1.4 GB to 420 MB**. For free. And if you use Python or another language, check if its image has a slim version too, it usually does.

If you run `docker history` again you'll see that the 700 MB from before are gone.

## 2. The .dockerignore (and a surprise)

Now we have a problem. If you open a container and `cat` the `.env`:

```sh
docker run --rm app:before cat .env
```

you'll see that **your `.env` is inside the image**, with all your passwords. This is a security problem, because anyone who gets the image can read it. It's the `COPY . .` in the Dockerfile, which copies absolutely everything in the folder: your computer's `node_modules`, the `.git`, the logs...

Just like in Git you have a `.gitignore` to avoid publishing your `.env` or your dependencies, in Docker you have a `.dockerignore`. It's a file that goes next to the Dockerfile, nothing else to configure:

```
node_modules
dist
.git
.env
*.log
logs
README.md
```

You build again and... surprise, **the image is now bigger: 457 MB** (it was 420). Did you expect that? And this post is about making it smaller.

The good news is that the `.env` is no longer inside the image. Also, the build context (what Docker sends before starting) went from 132 MB to 0.14 MB, so builds start sooner. But the size is another story, and to understand it we need to look at `docker history` again.

What happens is that before, the `node_modules` came copied from my computer, and `npm install` had almost nothing to download. Now the `COPY` doesn't bring it, and `npm install` downloads the dependencies inside the image, **plus the npm cache**, which stays saved in `/root/.npm`. And that's not all: it also installs the `devDependencies` (TypeScript, ESLint, Vitest...), which you don't need at all in production. In other words, by trying to save yourself the `node_modules`, now you have two things: the `node_modules` and the npm cache.

There are two solutions, and both are worth it.

## 3. Multi-stage build

Multi-stage means the Dockerfile has more than one `FROM`. The first stage builds the app, and the second one is the final image, which only copies the result of the first. Everything that stays in the first stage **doesn't travel to the final image**.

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

Notice three things:

- The first stage is called `build` (with `AS build`), so we can refer to it later.
- In the final stage we install the dependencies with `--omit=dev`. This isn't a Docker thing but an npm one: it doesn't install TypeScript or anything that's only needed to compile, because the app doesn't use it in production.
- With `COPY --from=build` we copy only the `dist` folder from the previous stage, which is where the built app is.

Result: **343 MB**. If you run `docker history` you'll see that the `COPY . .` that took 140 MB doesn't exist in the final image, and that `npm install` goes from 180 MB to about 60 MB.

A note about `--ignore-scripts`: without my computer's `node_modules`, `npm install` tried to compile `better-sqlite3`, and the slim image has neither Python nor g++. Since the module already ships precompiled binaries, nothing needs to be compiled, so I disable it.

## 4. Install and clean in the same layer

The next trick is, again, not installing things you don't need. We've seen that `--omit=dev` skips the development tools, but there's more: my app needs `curl` in the container, so I install it with `apt`.

When you run `apt install`, it often installs something extra besides what you asked for. With `--no-install-recommends` you tell it not to install anything more than what's strictly needed for `curl` to work. You also have to delete the package lists that `apt update` downloaded, because they're useless once everything is installed, and the app will work exactly the same without them.

```dockerfile
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*
```

And here comes the important part: **all of this has to go in the same `RUN`**, joined with `&&`. If you split it into two `RUN`s, the second one will delete the lists, yes, but Docker works in layers.

Every line of your Dockerfile is a layer, like the ones of an onion, and you build on top of them. If in one layer you install something and in the next one you delete it, you're not removing the previous one, only covering it: the layer that downloaded it is still there weighing the same, and the more layers you add, the bigger the onion gets. That's why you have to delete in the same layer where it's created.

With this change the image goes down to **316 MB**, and the `apt` layer goes from about 54 MB to about 13 MB.

## 5. Order your layers and cache npm (extra)

This step barely reduces the image (14 MB), but I include it because it's one of the most appreciated: it makes your builds a lot faster, and your GitHub pipelines will thank you.

So far we were doing `COPY . .`, which is "copy everything in my directory". The problem is that every time you change a line of code, Docker invalidates that layer and all the following ones, including `npm install`. What we do is copy only the `package.json` first, which describes the dependencies and changes much less than your code. That way, as long as you don't touch the dependencies, `npm ci` comes from Docker's cache, and the code, which is what changes the most, goes last.

We also add that weird thing that says `--mount=type=cache`:

```dockerfile
FROM node:26-slim AS build
WORKDIR /app
COPY package*.json ./
RUN --mount=type=cache,target=/root/.npm npm ci --ignore-scripts
COPY tsconfig.json ./
COPY src ./src
RUN npm run build
```

With this we tell Docker to keep the npm cache on **your machine** (or on the machine running your pipelines), not in the image. If you used Python it would be pip's cache, and it works the same with any package manager. That cache no longer stays inside the image, and it also makes the next build faster if you change the `package.json` to add a dependency.

In my case, editing one line of code took the rebuild from about 10 s to about 2 s, and touching the dependencies from about 12 s to about 4 s. The image goes down to **302 MB**.

## 6. Distroless

And the final step to make the image as small as possible, without the app losing any functionality, is to use an image that has almost nothing in it.

There's a reserved Docker image called `scratch`, which has absolutely nothing. You could do `FROM scratch` and run whatever you want on top. The problem is that something is likely to fail: for example, if your app makes an HTTPS call to another service, you won't have the certificates the system needs to check that the connection can be trusted.

That's why Google provides images called **distroless**. They're something similar to `scratch`, but with what's strictly necessary for your app to work (in this case Node, the certificates and little else), and they're based on Debian 13. We take advantage of multi-stage again, but now with three stages:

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

The first stage builds (like before), the second one installs only the production dependencies, and the final one takes the distroless image and copies the `node_modules` and the built app. No trace of `apt`, TypeScript, or the npm cache.

Result: **216 MB**, of which about 178 are the distroless base image itself. Six and a half times smaller than the 1.4 GB we started with.

It has a price, though. Since it only contains what's needed to run the app, **it has no shell**. If you now try to open one with `docker exec -it app sh`, you can't. That's why it's called distroless. You can't do a `HEALTHCHECK` with `curl` either, because `curl` is gone.

If you need a shell to debug, Google also provides the same image with the `:debug` tag, which does come with a shell:

```dockerfile
FROM gcr.io/distroless/nodejs26-debian13:debug
```

## Extra: what about Alpine?

I told you before that we'd come back to Alpine. It's the same multi-stage from step 3, but using `node:26-alpine` in every stage (and `apk add --no-cache curl` instead of `apt`).

The result is **224 MB**: more than a hundred megabytes less than with Debian slim (343 MB), and only 8 MB more than distroless. And in exchange you do get a shell to debug the app if you need it.

Switching from Debian to Alpine sounds very tempting, and I recommend you try it with your app. But sometimes it gives problems, especially with database connectors, AI libraries, or image manipulation. The reason is that Alpine uses a different C library (`musl` instead of `glibc`), and many dependencies are made to work with Debian. It even happened to me with this example: with version 11 of `better-sqlite3` the app crashed on startup with a `fcntl64: symbol not found`, because the binary was the glibc one. With version 13, which already ships binaries for musl, it works. Even so, it's never a bad idea to try: you might save yourself about ~100MB.

## Summary

| Step | Size |
| --- | --- |
| 0. Starting point (`node:26`, `COPY . .`) | 1.4 GB (1399.2 MB) |
| 1. `node:26-slim` base | 420 MB |
| 2. `.dockerignore` | 457 MB |
| 3. Multi-stage | 343 MB |
| 4. Clean `apt` in the same layer | 316 MB |
| 5. Layer order and npm cache (extra) | 302 MB |
| 6. Distroless | 216 MB |
| Extra: Alpine + multi-stage | 224 MB |

That's 1399.2 MB against 216.1 MB, 84.6 % less. All measurements were taken with `--no-cache`, with Docker 29.9.2 and Node 26, and you can reproduce them with the `medir.sh` script in the repository, which also checks that the API still responds at every step.

If you're only going to do one thing from all this, make it switching to `-slim` and adding a `.dockerignore`. It takes two minutes and, even if the second one doesn't make the image smaller, it stops you from pushing your passwords to a public registry. The rest depends on how much you care about every megabyte.
