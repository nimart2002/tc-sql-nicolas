# Team Challenge SQL — Nicolás Martínez

Práctica obligatoria de SQL y bases de datos, con dos partes independientes:

| # | Qué es | Dónde está |
|---|--------|------------|
| 1 | Investigación del caso *SQL Murder Mystery* | `parte_1_sql_murder_mystery/investigacion.ipynb` |
| 2 | Diseño e implementación en BigQuery de un modelo de datos normalizado (3NF) para un e-commerce ficticio (**NovaTech**) | `parte_2_modelo_bigquery/` |

## Parte 1 — SQL Murder Mystery

Investigación de un asesinato ficticio en *SQL City* usando consultas SQL sobre la base de datos SQLite proporcionada por el bootcamp (`data/sql-murder-mystery.db`, no incluida en este repo por ser material del curso).

**Resumen de la investigación:** a partir del informe de la escena del crimen (dos testigos: uno en Northwestern Dr, otro —Annabel— en Franklin Ave), sus entrevistas llevaron a un sospechoso con carnet de gimnasio "Get Fit Now" (prefijo `48Z`, socio gold, check-in el 9 de enero). Ese sospechoso, **Jeremy Bowers**, confesó haber sido contratado por una mujer pelirroja, de entre 1,65-1,70m, con un Tesla Model S, que asistió 3 veces al "SQL Symphony Concert" en diciembre de 2017 — identificada como **Miranda Priestly**, la verdadera autora intelectual del crimen.

Todas las queries usadas están documentadas paso a paso en el notebook.

## Parte 2 — Modelo de datos NovaTech (BigQuery)

### Modelo de datos

7 tablas normalizadas hasta 3NF: `customers`, `categories`, `products`, `orders`, `order_items`, `payments`, `reviews`.

Diagrama ER completo en [`parte_2_modelo_bigquery/docs/er_diagram.png`](./parte_2_modelo_bigquery/docs/er_diagram.png).

**Decisiones de normalización clave:**
- `order_items.unit_price` se guarda en el momento de la compra (no se lee de `products.sale_price`, que cambia con el tiempo) — evita falsear ingresos históricos si el precio de un producto cambia.
- `customers.country` va directo en la tabla (sin tabla `countries` aparte): no hay dependencia transitiva, ya que ningún otro atributo de `customers` depende de `country`.
- `orders` **no** guarda `customer_name`: hacerlo violaría 3NF (dependencia transitiva `order_id → customer_id → customer_name`).
- La relación pedidos↔productos es **N:M**, resuelta con la tabla intermedia `order_items` (un pedido tiene varios productos, un producto aparece en varios pedidos, y cada línea tiene su propio precio/cantidad).

### Datos generados

Datos sintéticos (`Faker`, semilla fija = reproducibles) cargados en BigQuery:

| Tabla | Registros |
|---|---|
| `categories` | 7 |
| `products` | 70 |
| `customers` | 500 |
| `orders` | 2.000 |
| `order_items` | 4.325 (media 2,16 por pedido) |
| `payments` | 2.000 |
| `reviews` | 865 (34,9% de los `order_items` entregados) |

### Queries de verificación

6 queries analíticas (`parte_2_modelo_bigquery/notebooks/03_queries_verification.ipynb`): ingresos mensuales, top 10 productos más vendidos, clientes por país, tiempo medio de entrega por país, margen/rentabilidad por categoría, y valoración media por categoría.

## Instalación

```bash
git clone <url-de-este-repo>
cd tc-sql-nicolas
python -m venv venv
source venv/Scripts/activate   # Git Bash en Windows; venv\Scripts\Activate.ps1 en PowerShell
pip install -r requirements.txt
cp .env.example .env           # rellenar con tu proyecto GCP y ruta a la clave de servicio
```

### Configuración de Google Cloud (solo necesaria para la Parte 2)

1. Crear un proyecto en [Google Cloud Console](https://console.cloud.google.com/) y activar la **BigQuery API**.
2. Crear una cuenta de servicio con rol **BigQuery Admin** y descargar su clave JSON.
3. Guardar la clave en `credentials/` (ignorado por git) y rellenar `.env`:
   ```
   GCP_PROJECT_ID=tu-proyecto-gcp
   BQ_DATASET_ID=tu_empresa
   GOOGLE_APPLICATION_CREDENTIALS=/ruta/absoluta/a/credentials/tu-clave.json
   ```

## Ejecución

1. **Parte 1**: abrir `parte_1_sql_murder_mystery/investigacion.ipynb` y ejecutar las celdas en orden (requiere `data/sql-murder-mystery.db` del repo del bootcamp).
2. **Parte 2**, en orden:
   - `parte_2_modelo_bigquery/notebooks/01_setup_bigquery.ipynb` — crea el dataset y las 7 tablas.
   - `parte_2_modelo_bigquery/notebooks/02_generate_data.ipynb` — genera y carga los datos sintéticos.
   - `parte_2_modelo_bigquery/notebooks/03_queries_verification.ipynb` — ejecuta las queries analíticas.

## Estructura del repositorio

```text
tc-sql-nicolas/
├── parte_1_sql_murder_mystery/
│   └── investigacion.ipynb
├── parte_2_modelo_bigquery/
│   ├── docs/
│   │   └── er_diagram.png
│   └── notebooks/
│       ├── 01_setup_bigquery.ipynb
│       ├── 02_generate_data.ipynb
│       └── 03_queries_verification.ipynb
├── .env.example
├── .gitignore
├── README.md
└── requirements.txt
```
