# Why Spindly?

Spindly is a **Write once, run anywhere app framework for desktop and mobile** using Go and web technologies.

But already, there are cross-platform app frameworks. Right?

## Scenario 1

You are developing an app in Go, which should work, look and feel the same on mobile and desktop.

## Scenario 2

You already have a web app, and you need to package it into native apps that run on desktop and mobile. You also want to add some native functionality, like file system access which isn't available to web apps. 

## Other solutions

There are frameworks like `Electron`, `Sciter`, and `go-astilectron`. But they only work on desktop platforms. Then we have `Flutter`, `Fyne`, and `Gioui`, where we can't use our beloved HTML and JavaScript web technologies for the frontend. We'll have to rewrite everything using 'their' technologies.

## Spindly

With Spindly, you can write your app using Go, JavaScript/TypeScript, and HTML. You do not need to worry about platform differences, as Spindly is taking care of them. There is only one codebase. To publish your app to Windows, Linux, macOS, Android, and iOS, you just have to run `npm run build`

