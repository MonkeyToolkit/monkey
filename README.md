# 🐒 Monkey

**A lightweight CLI for orchestrating TypeScript workspaces, from single
projects to full monorepos.**

------------------------------------------------------------------------

## ✨ Overview

`monkey` is a fast, minimal orchestration tool for running tasks across
TypeScript projects.

It works with: - single-project repositories - multi-project
workspaces - full monorepos

Each project defines its own targets (like `build`, `lint`, `test`), and
`monkey` executes them across projects with dependency awareness.

------------------------------------------------------------------------

## 🚀 Features

-   ⚡ **Run targets across projects**
-   🧠 **Dependency-aware execution**
-   🧩 **Works with single or multiple projects**
-   🏗️ **Project scaffolding (apps and libraries)**
-   🪶 **Lightweight and minimal configuration**

------------------------------------------------------------------------

## 📦 Installation

``` bash
npm install -D @monkeytools/monkey
```

------------------------------------------------------------------------

## 🧠 Core Concept

Projects define **targets**:

``` json
{
  "name": "my-app",
  "targets": {
    "build": {
      "command": "tsc -p tsconfig.json"
    },
    "lint": {
      "command": "eslint ."
    }
  }
}
```

Then run them across projects:

``` bash
monkey build my-app my-lib
monkey lint my-app
```

`monkey` handles execution order based on project dependencies.

------------------------------------------------------------------------

## 🛠️ Commands

### Run targets

``` bash
monkey <target> <projects...>
```

Examples:

``` bash
monkey build app-1 app-2 lib-1
monkey lint my-app
monkey test my-lib
```

------------------------------------------------------------------------

### Create projects

``` bash
monkey create app <name>
monkey create lib <name>
```

This will: - generate project structure - configure TypeScript - create
starter source files

------------------------------------------------------------------------

## 🧩 Workspace Model

`monkey` operates on a **workspace**:

-   one root
-   shared dependencies
-   multiple projects

You can structure your workspace however you want:

-   single repo (classic monorepo)
-   git submodules (polyrepo-style)
-   even a single project

------------------------------------------------------------------------

## 🧱 Philosophy

-   **Simple over complex**
-   **Explicit over magic**
-   **Fast over feature-heavy**

`monkey` focuses on doing a few things well: - running tasks - managing
execution order - scaffolding projects

------------------------------------------------------------------------

## 🔥 Example

``` bash
monkey build api web ui
```

Runs `build` across all projects, respecting dependencies.

------------------------------------------------------------------------

## 👤 Author

Maverik Minett <maverik.minett@gmail.com>

## 📄 License

MIT
