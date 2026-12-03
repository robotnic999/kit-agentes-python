---
name: migraciones-sqlite
description: Úsala al agregar o cambiar tablas, columnas o vistas de una base SQLite que ya tiene datos guardados - migración que se puede repetir, sin perder datos, con su test sobre una base vieja.
---

# Migraciones en SQLite

Cambiar el formato de datos ya guardados está en "Preguntá antes" de `docs/equipo.md`: la migración tiene que estar
en el plan aprobado. Esta skill dice cómo hacerla sin romper una base que ya está en uso.

## Reglas

- **Se puede repetir:** la creación de tablas corre en cada arranque. Tablas con `CREATE TABLE IF NOT EXISTS`;
  columnas nuevas solo si faltan, mirando `PRAGMA table_info(Tabla)`; vistas con `DROP VIEW IF EXISTS` y
  `CREATE VIEW`.
- **Solo agregar:** `ALTER TABLE ... ADD COLUMN`. Una columna nueva es `NULL` o tiene `DEFAULT`, para que las filas
  viejas sigan valiendo. Borrar o renombrar columnas, cambiar tipos o rehacer una tabla es otra cosa: frená y
  proponelo con su ADR.
- **Una base nueva y una vieja terminan iguales:** la columna va en el `CREATE TABLE` y también en la lista de
  columnas a agregar.
- **Datos para completar** (sembrar valores, calcular una columna desde otras): en la misma función, solo para
  las filas que les falta, y dentro de una transacción.
- Anotá al lado de cada columna de qué spec y RF sale (`# 003 RF-3: ...`).

## Test (antes del código)

Un test por migración, en `tests/`:

1. Armá en `tmp_path` una base con el esquema **anterior** y una fila con datos.
2. Apuntá el módulo a esa base con `monkeypatch` (nunca a la base real del usuario).
3. Corré la creación de tablas **dos veces**.
4. Comprobá que la columna existe, que la fila vieja conserva sus datos y que la nueva columna tiene el valor
   esperado (`NULL`, el `DEFAULT` o lo calculado).
5. Comprobá que una base nueva sale con el mismo esquema.

## Antes de subir

- Pedile al usuario un respaldo de la base real (o confirmá que el respaldo automático del día está hecho).
- Actualizá la sección **Datos** de `CLAUDE.md` con lo nuevo.
- Nunca pruebes una migración contra la base real del usuario.
