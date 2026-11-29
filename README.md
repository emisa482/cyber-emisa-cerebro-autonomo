# Cyber Emisa — Cerebro Autónomo


**Hackathon 30X · Reto Mycelium — "Comienza con tu segundo cerebro"**

Equipo: **Cyber emisa** · Autor: Leopoldo Hernández Ayala, fundador de Emisa Refacciones (Campeche, México)


> "Finalmente yo deseo que el negocio trabaje para mí, no yo para él."


## El problema


Emisa Refacciones fabrica refacciones de PVC para electrodomésticos y vende en TikTok Shop, Mercado Libre, Walmart y eBay. Leopoldo lleva el negocio solo: 
publica productos, cotiza por WhatsApp, registra gastos, atiende al SAT, busca clientes y lleva el control de pedidos. Cada tarea esperaba una indicación suya. 
El negocio dependía de él todo el día.


## La idea


**Un segundo cerebro que trabaja solo.** Los agentes ya están programados por fecha, por regla y por evento: hacen sus tareas sin que haya que estar dándoles 
indicaciones. El cerebro recibe una tarea, sabe cuándo le toca y la hace. Leopoldo da las ideas y las reglas; el cerebro las traduce en trabajo.


## Los 7 agentes


| Agente | Qué hace | Cuándo trabaja solo |
|---|---|---|
| **Marketing** | Publica 300 productos en TikTok Shop | Diario, 04:43 |
| **Buscador** | Busca clientes mayoristas (México, EE. UU., Centroamérica) | Diario, 07:00 |
| **Cotizador WhatsApp** | Cotiza por nombre de producto, sin descuentos | 24/7 |
| **Control de Gastos** | Registra tickets al recibir la foto | Al llegar cada ticket |
| **Contador** | Avisa de provisionales SAT (día 17) y anual (abril) | Por fecha fiscal |
| **Control de Pedidos** | Registra las ventas del día en el libro | Diario, 21:00 |
| **Precios (Bolt)** | Calcula el precio correcto de cada producto para que la ganancia neta sea el 50% | Al publicar o cambiar precios |


## El cerebro local: NVIDIA Nemotron 3.5 Bolt


El cerebro ya no depende de pagarle a Google por cada respuesta. Corre en la propia computadora de Emisa con **NVIDIA Nemotron 3.5 Bolt** (modelo abierto, licencia OpenMDW-1.1), servido localmente con Ollama. La versión E4B cabe en 4 GB y corre en una PC normal; la versión 74B corre en una DGX Spark o una RTX 5090.

El agente de **Precios** usa Bolt para resolver el problema más caro del negocio: el precio. Toma el costo real del producto, aplica la regla de Emisa (el neto después de comisiones, envío e impuestos debe ser 1.5× el costo) y ajusta el precio por canal (Mercado Libre, TikTok, Walmart). Así ningún producto se vende perdiendo dinero, y no se paga por cada cálculo: el modelo es local y gratis después de la computadora.


## Arquitectura


Conocimiento (catálogo, precios, proveedores, reglas) → Cerebro autónomo (7 agentes programados por fecha y regla, con Bolt local) → Canales (TikTok Shop, Mercado Libre, 
Walmart, eBay, WhatsApp).


- **Conocimiento:** el catálogo maestro de Emisa (más de 9,000 productos), la regla de precios (la ganancia neta debe ser el 50% después de comisiones), los 
proveedores (Rosan, LLYR, Casa Montoya) y las reglas del negocio (sin descuentos, el envío lo paga el cliente, surtido no es enviado).

- **Cerebro:** cada agente tiene su horario y sus reglas. No espera órdenes: a las 07:00 el Buscador ya está buscando clientes; a las 04:43 el de Marketing ya 
está subiendo el lote de TikTok. El agente de Precios corre sobre Nemotron 3.5 Bolt en local, sin costo por consulta.

- **Canales:** el trabajo del cerebro llega a TikTok, Mercado Libre, Walmart, eBay y WhatsApp sin que Leopoldo tenga que estar en cada uno.


## Flujos (ejemplo de un día, 27 nov 2026)


- **07:43** — Buscador: encuentra prospectos mayoristas.
- **08:30** — Cerebro: revisa WhatsApp y el acceso a la cuenta.
- **09:00** — Contador: reintenta la facturación pendiente.
- **04:43** — Marketing: sube el lote de 300 productos a TikTok.
- **21:00** — Control de Pedidos: registra las ventas del día.


Órdenes de Leopoldo ese día: **0**. El cerebro trabajando solo.


## Demo


Demo interactivo del cerebro (prototipo web):

https://muse.ai/s/cyber-emisa-cerebro-autonomo-axi6xixhxlft1xew/gi3xVnDspnGMPGH_7C8t0i4UySFF125mtsv88VQ7DuU


El demo muestra el pulso del cerebro, los 7 agentes con su horario, la línea de tiempo del día y la sección "Sin indicaciones".


## Estado


Prototipo funcional para el Hackathon 30X (26 nov – 2 dic 2026). Los agentes de n8n ya existen y se están reconstruyendo sobre esta arquitectura: el cerebro 
autónomo es el paso que los une y los deja trabajar solos. Nemotron 3.5 Bolt (E4B, 4 GB) ya se probó como cerebro local para el agente de Precios.


## Licencia


Proyecto presentado en el Hackathon 30X. Todos los derechos reservados a Emisa Refacciones / Leopoldo Hernández Ayala.
