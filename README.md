# 📊 RappiPlus: de datos a decisiones de negocio

Análisis end-to-end del servicio de suscripción **RappiPlus** para evaluar si cumple su objetivo de aumentar la frecuencia de compra y el valor por usuario. El proyecto recorre todo el ciclo de un analista de datos: limpieza, KPIs financieros, funnel de conversión, retención por cohortes, test A/B y un dashboard ejecutivo en Power BI.

> Proyecto final del bootcamp de Análisis de Datos (TripleTen / Practicum).

---

## 🎯 Preguntas de negocio

| # | Pregunta | Herramienta | Resultado |
|---|---|---|---|
| 1 | ¿Podemos confiar en los datos? | Python (pandas) | 3 datasets limpios |
| 2 | ¿Estamos ganando dinero? | Python (pandas) | KPIs de revenue, costo y profit |
| 3 | ¿Dónde se pierden los usuarios? | SQL (PostgreSQL) | Funnel de conversión |
| 4 | ¿Los usuarios regresan? | SQL (PostgreSQL) | Retención por cohortes |
| 5 | ¿Los cambios generan impacto? | Python (SciPy) | Test A/B de proporciones |
| 6 | ¿Cómo lo comunicamos? | Power BI | Dashboard interactivo |

---

## 🗂️ Datos

- `rappiplus_orders_raw.csv`: 25,100 pedidos (ene–jun 2025)
- `rappiplus_catalog.csv`: costo unitario y proveedor de 7 productos
- `rappiplus_marketing_spend.csv`: inversión diaria por país y canal
- Tablas SQL `events`, `users`, `user_activity`: comportamiento y actividad de usuarios
- `experiment_checkout_ui.csv`: experimento A/B sobre la UI del checkout (10,000 usuarios)

---

## 🔍 Hallazgos principales

### 1. Calidad de datos
Se encontraron y corrigieron 100 pedidos duplicados, 80 registros sin producto, cantidad o precio, 14 cantidades imposibles (negativas o de 10,000–20,000 unidades, que inflaban el revenue de un solo pedido hasta 8.8M), países escritos de varias formas, categorías inconsistentes con el catálogo y 101 campañas sin canal, este último recuperado a partir del ID de campaña. Resultado: **24,906 pedidos limpios** (se eliminó solo el 0.8%).

### 2. Rentabilidad
| KPI | Valor |
|---|---|
| Revenue | $9.61M |
| Costo de productos | $3.83M |
| Gasto en marketing | $2.87M |
| **Profit neto** | **$2.91M (margen 30.3%)** |
| Ticket promedio | $385.85 |

- ✅ El negocio **es rentable** y estable mes a mes.
- 🔴 **Laptop-Gaming-16GB se vende por debajo de su costo**, con un profit de −$93.6K (margen −8.6%).
- **paid_search** es el único canal con ROI mayor a 1 (1.13); social y organic quedan en 0.96.

### 3. Funnel de conversión
`first_visit → select_item → add_to_cart → begin_checkout → add_payment_info → purchase`
- Conversión final: **80.0%** (de 7,796 visitantes, 6,240 compran).
- 🔴 **Mayor fuga: al ingresar el método de pago**, donde se pierde el 13.3% de los usuarios (958 personas) que ya habían iniciado el checkout.

### 4. Retención por cohortes
- Retención estable de **alrededor de 42%** en las semanas 1 a 3, en todas las cohortes.
- 🟢 **Los usuarios de pago retienen 1.7 veces más que los free** (cerca de 60% frente a 35%), lo que respalda el valor de RappiPlus.

### 5. Test A/B: nueva UI del checkout
- Control 15.69% vs. tratamiento 16.29% (+0.6 pts).
- Prueba Z de dos proporciones: **p-value = 0.42 > 0.05**, por lo que **no hay efecto significativo**.
- Recomendación: no implementar la nueva UI; probar un cambio enfocado en el paso de pago y en la experiencia mobile, que convierte menos que desktop (13–14% vs. 18%).

---

## 💡 Recomendaciones de negocio
1. Revisar el precio o el costo de **Laptop-Gaming-16GB**.
2. Reasignar presupuesto de social y organic hacia **paid_search**.
3. Simplificar el **paso de pago** (más métodos de pago, tarjetas guardadas, costos visibles antes del checkout).
4. Impulsar la conversión de usuarios **free a RappiPlus**, por ejemplo con pruebas gratuitas, ya que la suscripción casi duplica la retención.
5. Mejorar la experiencia de compra en **mobile**.

---

## 📈 Dashboard (Power BI)
- **Overview ejecutivo:** KPIs, evolución mensual, acumulado YTD y revenue vs. profit por producto.
- **Detalle (drill-through):** pedidos por producto con profit en formato condicional (rojo/verde) y filtros sincronizados por fecha, categoría y país.

🔗 **[Ver dashboard](https://drive.google.com/file/d/1jR6BvBleIK8VI0AbTcRQ-HsbrpoyHlGp/view?usp=sharing)**

---

## 🛠️ Herramientas
`Python` · `pandas` · `NumPy` · `SciPy` · `Matplotlib` · `SQL (PostgreSQL)` · `SQLAlchemy` · `Power BI (DAX, Power Query)` · `Jupyter Notebook`

## 📁 Estructura del repositorio
```
├── RappiPlus_Proyecto_Final.ipynb   # Análisis completo (pasos 1–5)
├── data/
│   ├── orders_clean.csv
│   ├── catalog_clean.csv
│   └── marketing_clean.csv
├── dashboard/
│   └── RappiPlus_Dashboard.pbix
└── README.md
```
