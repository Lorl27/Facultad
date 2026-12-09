
# Alias en Bash

Un **alias** es un nombre corto que representa un comando. Sirve para ahorrar escritura al
ejecutar comandos frecuentes.

## Crear un alias temporal

Un alias temporal solo está disponible durante la sesión actual de Bash.

```bash
alias nombre='comando'
```

Por ejemplo, para que `ll` ejecute `ls -la`:

```bash
alias ll='ls -la'
```

Desde ese momento, al escribir `ll` se ejecutará `ls -la`.

## Crear un alias permanente

Para cargar el alias cada vez que se inicia una sesión interactiva de Bash, agrégalo al archivo
`~/.bashrc`:

```bash
echo "alias ll='ls -la'" >> ~/.bashrc
```

- `echo` genera la línea `alias ll='ls -la'`.
- `>> ~/.bashrc` agrega esa línea al final del archivo.

> **Importante:** utiliza `>>` y no `>`. El operador `>>` agrega contenido, mientras que `>`
> sobrescribe el archivo.

Para aplicar los cambios inmediatamente, sin iniciar una nueva sesión, ejecuta:

```bash
source ~/.bashrc
```

Este comando lee y ejecuta el contenido de `~/.bashrc` en la sesión actual.

## Consultar y eliminar alias

Para listar los alias definidos en la sesión actual:

```bash
alias
```

Para eliminar un alias de la sesión actual, utiliza `unalias`:

```bash
unalias ll
```

Si el alias también está definido en `~/.bashrc`, elimina de ese archivo la línea correspondiente
para evitar que vuelva a cargarse en futuras sesiones.