# 🌮 Quesabirrias El Javi

Sistema web de **ventas, pedidos, clientes, inventario, reportes y empleados** para el negocio *Quesabirrias El Javi*.
Implementa la base de datos de 10 tablas (Actividad 13) y el mapa de navegación de 21 pantallas (Actividad 14).

**Universidad Autónoma de Occidente · Unidad Regional Culiacán · Ingeniería de Software I**

## Integrantes
- Rodrigo De Jesus Rubio Neriz
- Hector Joaquin Gastelum Lopez
- Keysson Ulises Apodaca Estrada
- Sebastian Apodaca Sotelo

**Profesor:** Ana Karina Espinoza

## Tecnologías
- **Backend:** Node.js 18+, Express 5, MySQL 8 (`mysql2`), JWT, helmet, rate-limit.
- **Frontend:** SPA en JavaScript puro (ES modules, sin build), responsive y con modo oscuro.
- **BD:** MySQL 8 (InnoDB, utf8mb4) — `database/schema.sql`.

## Puesta en marcha
```bash
npm install
cp .env.example .env        # edita DB_USER / DB_PASSWORD y define JWT_SECRET
npm run db:setup            # ⚠️ borra y recrea la BD "quesabirrias_el_javi" con datos de prueba
npm start                   # http://localhost:3000
```

### Usuarios de prueba (del script SQL)
| Usuario | Contraseña | Rol |
|---|---|---|
| `javi` | `admin123` | Admin |
| `mferna` | `caja123` | Cajero |
| `csoto` | `cocina123` | Cocina |
| `jarmenta` | `reparto123` | Repartidor |

> Cambia estas contraseñas antes de usar el sistema con datos reales.

## Pantallas (Actividad 14) y permisos por rol
| Módulo | Pantallas | Admin | Cajero | Cocina | Repartidor |
|---|---|---|---|---|---|
| Productos | S03 Categorías, S04 Lista, S05 Receta | Total | Consulta menú | Consulta menú y recetas | — |
| Ventas | S06 Carrito, S07 Cobro, S08 Ticket | Total | Total | — | — |
| Pedidos | S09 Pedidos activos | Total | Registra y cancela | → En preparación | → En camino / Entregada |
| Clientes | S10 Registro, S11 Consulta, S12 Historial | Total | Registro, consulta, historial | — | Consulta (entrega) |
| Inventario | S13 Insumos, S14 Proveedores, S15 Compras y gastos | Total | — | Consulta insumos | — |
| Reportes | S16 Ventas, S17 Top productos, S18 Egresos, S19 Bajo mínimo | Total | — | — | — |
| Empleados | S20 Registro, S21 Consulta y edición | Total | — | — | — |

## Reglas de negocio implementadas
- Los **montos de la venta se calculan en el servidor** con los precios de la BD (el cliente no puede alterarlos).
- Pedidos a **Domicilio/WhatsApp requieren cliente** (Domicilio, además, con dirección). Mostrador = público en general.
- Flujo de estados: `Pendiente → En preparación → En camino → Entregada` (Mostrador omite *En camino*); se puede **Cancelar** antes de entregar.
- Al vender se **descuentan insumos** según las recetas; al cancelar se **regresan**.
- Una **compra de insumo** suma existencias y actualiza el costo unitario; un gasto fijo solo registra el egreso.
- Los empleados **se desactivan, no se borran**; contraseñas nuevas con *scrypt* (las del script SQL usan SHA2-256 y también funcionan).
- Ventas, compras y cambios de estado se ejecutan en **transacciones**.

## API REST (resumen)
Todas bajo `/api`, con `Authorization: Bearer <token>` (excepto login).

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/auth/login` | Inicia sesión `{usuario, password}` |
| CRUD | `/categorias` `/productos` `/clientes` `/proveedores` `/insumos` `/empleados` | Altas, consultas (`?q=`), ediciones y bajas |
| GET/POST/DELETE | `/recetas/:idProducto` · `/recetas` | Receta por producto |
| POST | `/ventas` | Crea venta (carrito + cobro) |
| GET | `/ventas/activas` · `/ventas/:id` · `/ventas/cliente/:id` | Pedidos activos, ticket, historial |
| PATCH | `/ventas/:id/estado` | Cambia el estado del pedido |
| GET/POST | `/compras` | Compras y gastos |
| GET | `/reportes/ventas` `/top-productos` `/egresos` `/insumos-bajo-minimo` `/resumen` | Reportes (`?desde=&hasta=`) |

## Estructura
```
database/schema.sql     Script MySQL (Actividad 13)
src/                    Backend (server, auth, crud genérico, rutas)
public/                 Frontend (index.html, css/, js/)
docs/                   Entregables: navegación, diagrama ER, diccionario de datos, BD lógica
scripts/setup-db.js     Crea la base de datos
```

## Prototipo del frontend (Actividad 15)
https://sites.google.com/view/quesabirriaseljavi-frontendcon/full-page-embed
