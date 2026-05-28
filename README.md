# Mini proyecto de ejemplo - Modularización_de_proyectos

## Estructura

```
mini_proyecto_ejemplo/
├── config.py    # constantes y patrones
├── prompts.py   # mensajes y plantillas
├── logic.py     # validación y procesamiento
├── state.py     # historial en memoria
├── main.py      # orquestación
└── README.md
```

## Requisitos

- Python 3.10 o superior (por anotaciones `dict | None`).

## Cómo ejecutarlo

Desde esta carpeta:

```bash
cd mini_proyecto_ejemplo
python main.py
```

En Windows (PowerShell o CMD), la misma ruta:

```bash
python main.py
```

## Qué hace la demo

1. Procesa tres registros de prueba (dos válidos, uno inválido).
2. Guarda en historial **solo** los que devuelven `status: ok`.
3. Muestra listado, filtro por tipo `summary`, contadores y últimos 2 registros.

## Experimentar

- Cambia `PRIORIDAD_MAX` en `config.py` y vuelve a ejecutar.
- Edita `MSG_ERROR_INPUT` en `prompts.py` sin tocar `logic.py`.
- Añade un cuarto registro en la lista `casos` de `main.py`.
