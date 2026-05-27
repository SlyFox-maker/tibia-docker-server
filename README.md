# Tibia Docker Server Base

Docker container for running Tibia servers easily.

The most important requirement is that your game server (for example TFS) contains build files such as:

- `Makefile`
- `cmake`
- `CMakeLists.txt`

If your server does not include compiled binaries, you should first compile the server inside the `otserv` folder.

---

# Configuration

Main environment configuration is located in:

```bash
.env
```

This file contains database settings and other environment variables.

More configuration options may be added later.

---

# Installing Other Server Versions

To use another Tibia server version:

1. Put your server files inside the `otserv` folder
2. Make sure the server includes:
   - `Makefile`
   - `cmake`
   - `CMakeLists.txt`

The container will use those files to build the server automatically.

---

# Game Configuration

Game settings can be configured in:

```bash
otserv/config.lua
```

There you can configure:
- Database connection
- Server settings
- Rates
- IP
- Other game-related configurations

---

# Goal of This Repository

The goal of this repository is to create a reusable Docker base for different Tibia server versions.

In the future, different server versions may be added if needed.

---

# Development Rules

If you want to contribute, please create a separate development branch first.

Branch naming format:

```bash
version_dev
```

Example:

```bash
79_dev
```

Please avoid committing directly to the main branch.
