# 💎 Joyería — Base de datos SQL (proyecto de portfolio)

Base de datos relacional para gestionar una joyería: catálogo, stock, clientes y ventas.
Incluye esquema, vistas, triggers y 20 consultas analíticas (joins, CTEs, window functions).

> **Aviso:** el catálogo de productos (códigos, descripciones y precios de lista) proviene de una lista de precios real.
> **Los clientes, ventas, costos y stock son 100 % ficticios**, generados al azar con una semilla fija (reproducible).
> Los emails usan el dominio `example.com` y los teléfonos son inventados.

## Contenido

```
joyeria.db                    Base SQLite ya lista para abrir
data/stock_original.csv       Lista de precios original (52 artículos)
sql/01_schema.sql             Tablas, claves, índices y triggers
sql/02_datos.sql              Datos (catálogo real + clientes y ventas ficticios)
sql/03_vistas.sql             Vistas reutilizables
sql/04_consultas.sql          20 consultas de ejemplo
scripts/generar_datos.py      Regenera sql/02_datos.sql
scripts/crear_db.py           Reconstruye joyeria.db desde los .sql
scripts/ejecutar_consultas.py Ejecuta las consultas y muestra resultados
```

## Modelo de datos

```
categorias 1──* productos 1──* detalle_ventas *──1 ventas *──0..1 clientes
```

| Tabla | Descripción |
|---|---|
| `categorias` | Aros, Anillos, Pulseras, Dijes, Cuffs |
| `productos` | Código, descripción, precio de lista, costo, stock y stock mínimo |
| `clientes` | Datos de contacto, ciudad y canal de origen |
| `ventas` | Cabecera: fecha, canal, método de pago, descuento (cliente opcional = venta de mostrador) |
| `detalle_ventas` | Líneas de cada venta, con el **precio y costo vigentes al momento de vender** |

Decisiones de diseño destacadas:

- **Precio histórico en el detalle:** los precios suben con el tiempo, por eso `detalle_ventas` guarda `precio_unitario` y `costo_unitario` en vez de leerlos siempre de `productos`.
- **Triggers de stock:** insertar o borrar una línea de venta descuenta o repone stock automáticamente; el `CHECK (stock >= 0)` impide vender más de lo que hay.
- **Integridad:** claves foráneas, `CHECK` en estados y valores, `UNIQUE` en código y email, índices en las columnas de join.
- **Limpieza del Excel original:** se unificó `Pulsera`/`Pulseras`, se normalizaron unidades (`8Mm` → `8 mm`), se quitaron espacios sobrantes y se resolvió un código de artículo repetido (el segundo pasó a terminar en `-B`).

## Cómo usarlo

Solo necesitás Python 3 (SQLite viene incluido). Opcionalmente [DB Browser for SQLite](https://sqlitebrowser.org/) para explorar la base con interfaz gráfica.

```bash
# Reconstruir la base desde cero
python3 scripts/crear_db.py

# Ejecutar todas las consultas de ejemplo (o una sola: ... ejecutar_consultas.py 4)
python3 scripts/ejecutar_consultas.py

# Si tenés el cliente sqlite3 instalado
sqlite3 joyeria.db "SELECT * FROM v_ventas_mensuales;"
```

Para generar otro juego de datos al azar, cambiá `random.seed(42)` en `scripts/generar_datos.py` y ejecutá de nuevo los dos scripts.

## Consultas incluidas

| # | Tema | Técnica |
|---|---|---|
| Q1–Q3 | Catálogo, stock crítico, valor del inventario | `GROUP BY`, vistas |
| Q4–Q5 | Facturación mensual, crecimiento y acumulado | `LAG`, `SUM() OVER` |
| Q6–Q8 | Top productos, mejor por categoría, margen | `RANK() OVER (PARTITION BY)` |
| Q9 | Productos sin rotación | `LEFT JOIN ... IS NULL` |
| Q10–Q12 | Canal, método de pago, día de la semana | agregaciones, `strftime` |
| Q13–Q16 | Mejores clientes, inactivos, segmentos, ciudades | `NOT EXISTS`, CTE |
| Q17 | Productos que se compran juntos | self join |
| Q18 | Clasificación ABC de productos | CTE + acumulados |
| Q19 | Estacionalidad (Día de la Madre / Navidad) | `CASE` |
| Q20 | Registrar una venta con transacción | `BEGIN` / `COMMIT`, trigger |

### Ejemplo

```sql
-- Facturación mensual con crecimiento vs. mes anterior
SELECT mes, cant_ventas, facturacion, ganancia,
       ROUND(100.0 * (facturacion - LAG(facturacion) OVER (ORDER BY mes))
             / LAG(facturacion) OVER (ORDER BY mes), 1) AS crecimiento_pct
FROM v_ventas_mensuales
ORDER BY mes;
```

## Posibles mejoras

- Tabla de proveedores y compras para reposición de stock.
- Historial de precios por producto.
- Portar el esquema a MySQL o PostgreSQL.
- Dashboard en Power BI o Metabase conectado a la base.

---
Autor: Emmanuel Soto Claps
