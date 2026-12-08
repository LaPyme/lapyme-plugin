# La Pyme para Claude

[La Pyme](https://www.lapyme.com.ar) es el sistema de gestión para pymes argentinas: ventas, facturación electrónica ARCA, compras, stock por depósito, tesorería, contabilidad y reportes. Este plugin conecta Claude con tu cuenta de La Pyme y le enseña a trabajar con ella.

## Qué incluye

- **Servidor MCP de La Pyme** (`https://mcp.lapyme.com.ar/mcp`): las herramientas para leer y registrar ventas, compras, clientes, proveedores, productos, stock, cobranzas, pagos, asientos y reportes de tu organización.
- **Seis skills** que le indican a Claude cómo usar esas herramientas sin adivinar datos.

| Skill | Para qué sirve |
| --- | --- |
| `lapyme-sales-invoicing` | Crear, facturar, devolver o acreditar ventas respetando las reglas de comprobantes de ARCA. |
| `lapyme-business-reporting` | Responder preguntas de negocio y contables eligiendo el reporte, el período y los filtros correctos. |
| `lapyme-inventory-planning` | Analizar la presión de stock y decidir si comprar, transferir entre depósitos o esperar. |
| `lapyme-supplier-cost-updates` | Evaluar y aplicar aumentos de costo de un proveedor sobre los productos afectados. |
| `lapyme-onboarding` | Configurar o migrar una empresa a La Pyme, desde los depósitos y medios de pago hasta el catálogo y el stock inicial. |
| `lapyme-statement-reconciliation` | Revisar e importar extractos, confirmar las resoluciones y consultar el cierre. |

## Cómo empezar

### En Claude

1. Instalá el plugin desde el directorio de Claude.
2. La primera vez que Claude use una herramienta de La Pyme, te va a pedir que inicies sesión con tu cuenta de La Pyme. La conexión usa OAuth: Claude nunca ve tu contraseña.

### En Claude Code

Agregá el marketplace de La Pyme e instalá el plugin:

```text
/plugin marketplace add LaPyme/lapyme-plugin
/plugin install lapyme@lapyme
```

Después, autorizá La Pyme cuando Claude Code te lo pida.

> **Si ya conectaste La Pyme como conector**, en Claude (`Customize > Connectors`) o con `claude mcp add`, el `.mcp.json` del plugin agrega una segunda conexión y Claude ve cada herramienta dos veces. Dejá una sola: quitá el conector o no instales el plugin.

### Qué pedirle

- "¿Cuánto vendí este mes comparado con el mes pasado?"
- "¿Qué productos se van a quedar sin stock en las próximas tres semanas y conviene transferirlos o comprarlos?"
- "Registrá una venta a Juan Pérez de 2 unidades del SKU REM-001 y emití la factura."
- "El proveedor Distribuidora Norte aumentó 8%. Mostrame qué productos afecta y cuánto impacta en el margen."
- "Quiero pasar mi empresa a La Pyme. Ayudame a configurarla."

Necesitás una cuenta de La Pyme. La guía completa está en [docs.lapyme.com.ar](https://docs.lapyme.com.ar/configuracion/integracion-claude-mcp).

## Qué datos envía y a dónde

- El plugin no ejecuta código en tu equipo: no tiene hooks, scripts ni servidores locales.
- El único destino de datos es el servidor MCP de La Pyme en `mcp.lapyme.com.ar`, operado por La Pyme. Claude le envía los pedidos de cada herramienta y recibe los datos de tu organización autenticada.
- Las skills incluyen enlaces al Centro de Ayuda de La Pyme en `docs.lapyme.com.ar` para que Claude te los comparta. El plugin no envía datos a ese sitio.
- Las herramientas de lectura consultan ventas, compras, contactos, productos, stock, tesorería, contabilidad y reportes de tu organización. Los identificadores fiscales y las descargas de comprobantes originales no se exponen por MCP.
- Las herramientas de escritura cambian datos de tu organización. Algunas pueden emitir comprobantes electrónicos ante ARCA o sincronizar stock y precios con los canales de venta que tu organización ya conectó en La Pyme (por ejemplo Mercado Libre, Tiendanube o Shopify).
- El tratamiento de datos se rige por la [política de privacidad](https://www.lapyme.com.ar/privacidad) y los [términos](https://www.lapyme.com.ar/terminos) de La Pyme.

## English

La Pyme is business management software for Argentine small businesses. This plugin connects Claude to the La Pyme MCP server at `https://mcp.lapyme.com.ar/mcp` and adds skills for sales and electronic invoicing (ARCA), business and accounting reports, inventory planning, supplier cost updates, company onboarding, and statement reconciliation.

In Claude Code, run `/plugin marketplace add LaPyme/lapyme-plugin`, then `/plugin install lapyme@lapyme`. If La Pyme is already connected as a Claude connector (Customize > Connectors) or with `claude mcp add`, the plugin's `.mcp.json` adds a second connection and Claude sees every tool twice. Keep only one.

The plugin runs no local code. Its only data destination is the La Pyme MCP server, operated by La Pyme, which you sign in to with your La Pyme account through OAuth. The skills contain links to the La Pyme Help Center at `docs.lapyme.com.ar` for Claude to share; the plugin sends no data there. Read tools return the authenticated organization's sales, purchases, contacts, products, stock, treasury, accounting, and report data. Write tools change that organization's records, and some can issue electronic invoices with ARCA, Argentina's tax agency, or sync stock and prices to sales channels the organization has already connected. Government identifiers and raw document downloads are not exposed. See the [privacy policy](https://www.lapyme.com.ar/privacidad) and [terms](https://www.lapyme.com.ar/terminos).

Support: hola@lapyme.com.ar · [docs.lapyme.com.ar](https://docs.lapyme.com.ar)
