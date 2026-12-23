<div align="center">

# 🛠️ Jobcreator — VI:MP

### El creador de trabajos todo‑en‑uno para servidores de **GTA VI Multiplayer (VI:MP)**

Crea empresas, bandas y servicios **sin tocar una línea de código**: rangos y sueldos, tiendas, garajes, almacenes, bancos, rutas, recolección, fabricación y mucho más. Todo desde un panel de administración elegante, con **marcadores tipo holograma** fijos en el mundo.

![Versión](https://img.shields.io/badge/versión-1.0.0-7c3aed)
![VI:MP](https://img.shields.io/badge/VI%3AMP-0.3.6%2B-38bdf8)
![Idiomas](https://img.shields.io/badge/idiomas-7-22c55e)
![Licencia](https://img.shields.io/badge/licencia-MIT-eab308)

🇪🇸 Español · 🇷🇴 Română · 🇫🇷 Français · 🇩🇪 Deutsch · 🇧🇷 Português · 🇬🇷 Ελληνικά · 🇮🇹 Italiano

<img src="images/panel.jpg" width="820" alt="Panel del creador de trabajos">

</div>

---

## ℹ️ Información

**Jobcreator** es un recurso completo para crear y gestionar trabajos en tu servidor VI:MP desde dentro del juego. Abres el panel con un comando, pones puntos donde estás y en segundos tienes una comisaría, un taller, un 24/7 o una banda funcionando. Todo se guarda al momento en la base de datos (oxmysql/SQLite) y no necesitas editar archivos ni reiniciar.

Los puntos no usan los típicos marcadores 3D que giran con la cámara: aquí son **hologramas fijos**, con una placa y un anillo en el suelo, que se quedan quietos en su sitio y solo aparecen cuando te acercas.

<div align="center">
<img src="images/hologramas.jpg" width="820" alt="Marcadores tipo holograma">
</div>

---

## ✨ Características

- **Panel de administración completo** (`/jobcreator`): trabajos, puntos, objetos, jugadores, historial e importar/exportar.
- **Trabajos y bandas** con rangos, sueldos por rango, fondos de empresa, matrícula de los coches, icono, descripción y plantilla máxima.
- **15 tipos de punto** listos para usar (ver abajo), cada uno con sus propias opciones.
- **Marcadores holograma** fijos en el mundo: estilo (holograma, placa, anillo, icono o ninguno), color, tamaño, altura, distancia a la que se ven y orientación.
- **Control de acceso por punto**: solo para el trabajo dueño, rango mínimo, hay que estar de servicio, **horario de apertura**, objeto necesario, precio por usarlo y espera entre usos.
- **Economía integrada**: banco con cuentas, transferencias, cajeros, facturas y nóminas automáticas.
- **Garajes** de trabajo, particulares, concesionario y depósito.
- **Tiendas y mercados** con existencias, precios configurables y ventas que van a la empresa.
- **Recolección y fabricación** con herramientas, probabilidades, recetas y farmeo automático.
- **Rutas de reparto y líneas de bus** con paradas y pagos por parada.
- **Menú de empleado (F6)**: fichar, acciones de policía (esposar, cachear, facturar, depósito), vestuario con uniformes por rango.
- **Objetos propios** para tiendas, recetas y recolección, creados desde el panel.
- **GPS y guía** hasta los puntos y las paradas.
- **7 idiomas** incluidos y editables (ver abajo).
- **Importar / exportar** un trabajo completo (con sus puntos y objetos) entre servidores.

---

## 🧩 Tipos de punto

<div align="center">
<img src="images/tipos-de-punto.jpg" width="820" alt="Tipos de punto">
</div>

| | Tipo | Para qué sirve |
|---|---|---|
| 🕘 | **Fichar** | Entrar y salir de servicio |
| 💼 | **Menú de jefe** | Gestionar fondos, plantilla y rangos |
| 📦 | **Almacén** | Guardado compartido o taquilla personal |
| 👔 | **Vestuario** | Uniformes por rango |
| 🚗 | **Garaje** | De trabajo, particular, concesionario o depósito |
| 🛒 | **Tienda** | Venta de objetos con existencias |
| 💱 | **Mercado** | Comprar objetos a precio variable |
| 🌿 | **Recolección** | Farmeo con herramienta y probabilidad |
| 🛠 | **Fabricar** | Recetas y procesos |
| 📮 | **Ruta de reparto** | Paradas y pago por entrega |
| 🚌 | **Línea de bus** | Ruta de pasajeros |
| 🏦 | **Banco** | Ingresar, sacar y transferir |
| 🏧 | **Cajero** | Operaciones rápidas |
| 🚪 | **Puerta / teletransporte** | Entrada y salida |
| 🔧 | **Taller** | Reparar y tunear vehículos |

---

## 🪧 Editor de puntos

Cada punto tiene cuatro pestañas: **General**, **Holograma**, **Acceso** y **Qué hace**, con vista previa en vivo del holograma.

<div align="center">
<img src="images/editor-holograma.jpg" width="410" alt="Editor de holograma"> <img src="images/editor-acceso.jpg" width="410" alt="Control de acceso">
</div>

## 💼 Menú de empleado y jefe

<div align="center">
<img src="images/menu-jefe.jpg" width="410" alt="Menú de jefe"> <img src="images/tienda.jpg" width="410" alt="Tienda">
</div>

---

## 🌍 Idiomas

Jobcreator viene traducido a **7 idiomas**. Para cambiarlo, edita una sola línea en `config.lua`:

```lua
Config.Locale = 'es'   -- es, ro, fr, de, pt-br, gr, it
```

| Código | Idioma |
|---|---|
| `es` | 🇪🇸 Español |
| `ro` | 🇷🇴 Română |
| `fr` | 🇫🇷 Français |
| `de` | 🇩🇪 Deutsch |
| `pt-br` | 🇧🇷 Português (BR) |
| `gr` | 🇬🇷 Ελληνικά |
| `it` | 🇮🇹 Italiano |

Todas las traducciones están en **`web/lang.js`**. Puedes editarlas o añadir tu propio idioma sin tocar nada más.

<div align="center">
<img src="images/idioma-italiano.jpg" width="410" alt="Italiano"> <img src="images/idioma-aleman.jpg" width="410" alt="Deutsch">
</div>

---

## 📥 Instalación

1. Descarga **`Jobcreator.zip`** de este repositorio, descomprímelo y copia la carpeta **`Jobcreator`** en `server/resources` (puedes renombrarla a `trabajos` si prefieres).
2. Asegúrate de tener **oxmysql** y un recurso de **inventario** que exponga `addItem`, `removeItem`, `getCount`, `addMoney`, `removeMoney`.
3. Añade en tu `server.cfg`, **después** de oxmysql y del inventario:

   ```cfg
   ensure Jobcreator
   ```

4. Entra al juego y abre el panel con **`/jobcreator`** (necesitas el permiso `vimp.admin`).

> Las tablas de la base de datos (`tc_players`, `tc_bank`, `tc_store`, `tc_members`) se crean solas.

---

## ⚙️ Configuración

Lo principal está en **`config.lua`**:

| Opción | Qué hace |
|---|---|
| `Config.Locale` | Idioma del recurso |
| `Config.AdminAce` | Permiso para abrir el creador (`vimp.admin`) |
| `Config.SalaryMinutes` | Cada cuántos minutos se cobra el sueldo |
| `Config.BossCanEditSalaries` | Si los jefes pueden cambiar sueldos (por defecto, no) |
| `Config.Holograms` | Marcadores holograma (`true`) o los clásicos (`false`) |
| `Config.HoloDistance` | Distancia a la que empiezan a verse |
| `Config.StartBank` | Saldo inicial del banco |

---

## 🎮 Comandos

| Comando | Quién | Para qué |
|---|---|---|
| `/jobcreator` | Admin | Abrir el panel del creador |
| `F6` | Empleado | Menú del trabajo activo |

---

## 📜 Licencia y créditos

Publicado bajo licencia **MIT** — úsalo, modifícalo y compártelo libremente.

- Datos de vehículos y nombres de iconos extraídos de las referencias públicas de VI:MP / rage.tools.
- Hecho con ❤️ para la comunidad de **VI:MP**.

> Las capturas usan un fondo negro para enseñar la interfaz; en el juego los hologramas se ven sobre el mundo.
