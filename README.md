# Registro de Ventas en Solana

Proyecto final del bootcamp **Solana Engineering Track — Advanced** de [WayLearn](https://waylearn.gitbook.io/solana-engineering-track-advanced).

- **Participante:** Cristian Uriel Recendiz Urbina
- **Ruta elegida:** Solana Advanced
- **Repositorio:** [github.com/Cristian-WTF/RegistroVentas_SOLANA](https://github.com/Cristian-WTF/RegistroVentas_SOLANA)
- **Red:** Solana Devnet
- **Program ID:** [Csvtxy884pbTbDjWVtVAC1agj5UYfAoysQ5ihJ2RJxTy](https://www.google.com/search?q=https://explorer.solana.com/address/Csvtxy884pbTbDjWVtVAC1agj5UYfAoysQ5ihJ2RJxTy%3Fcluster%3Ddevnet)

## Descripción y propósito

Aplicación descentralizada (dApp) en **Solana Devnet** para gestionar el registro de ventas de un negocio mediante cuentas PDA (*Program Derived Addresses*) independientes y jerárquicas:

- **Registro:** `["registro", nombre_negocio, owner]`
- **Cliente:** `["cliente", registro, id_cliente]`
- **Venta:** `["venta", cliente, sku]`

Cada operación de escritura valida la autoridad del negocio (`has_one = owner`) y mantiene sincronizados los índices de clientes y ventas activas. El frontend se ejecuta de forma local conectado a Devnet y consume el cliente TypeScript generado automáticamente con **Codama** a partir del `idl.json` del despliegue.

## Tecnologías utilizadas

- **Programa on-chain:** Rust y Anchor (compilado y desplegado en [Solana Playground](https://beta.solpg.io/))
- **Generación de cliente:** [Codama](https://github.com/codama-idl/codama) (`@codama/nodes-from-anchor` y `@codama/renderers-js`)
- **Frontend:** React, TypeScript, Vite, `@solana/kit`, `@solana/web3.js` y Solana Wallet Adapter (Phantom en Devnet)
- **Pruebas:** `node:test` + `tsx` y verificación de contrato IDL (`npm run verificar`)

## Baja condicionada y mejoras funcionales implementadas

### 1. Baja condicionada de clientes (`eliminar_cliente` — Día 5)
- Se implementó la instrucción `eliminar_cliente` con el contexto `EliminarCliente` (`close = owner`).
- Antes de cerrar la cuenta del cliente, el programa exige on-chain que no tenga ventas activas (`cliente.compras == 0 && cliente.historial.is_empty()`).
- Si el cliente aún tiene ventas activas, Anchor revierte la transacción con el error personalizado `ClienteConVentas` y conserva intacta la cuenta. Si no tiene ventas, elimina su PDA de `registro.clientes`, cierra la cuenta y devuelve la renta (*rent*) al `owner`.

### 2. Mejora funcional propia: Renombrar cliente (`renombrar_cliente`)
- Se añadió la instrucción `renombrar_cliente` (contexto `ModificarCliente`) para actualizar el nombre de un cliente existente sin cerrar su cuenta ni perder su historial de ventas.
- Se integró la pestaña **Renombrar cliente** en el panel de **Operaciones** del frontend y su acción correspondiente en `src/solana/acciones.ts`.

### 3. Mejora funcional propia: Validaciones estrictas de negocio on-chain
- **Nombres, SKU y descripción obligatorios:** se rechazan cadenas vacías o de solo espacios (`NombreVacio`, `SkuInvalido`, `DescripcionVacia`) y se controlan los límites de longitud (`NombreMuyLargo`, `DescripcionMuyLarga`).
- **Rango válido de montos:** tanto en `registrar_venta` como en `cambiar_monto` se exige `monto > 0` (`MontoInvalido`) y un importe máximo permitido de `100,000` (`MontoExcedeMaximo`), reflejado también en `src/solana/validaciones.ts` y en los formularios de la interfaz.
- **Límites de capacidad:** se validan los topes de `10` clientes por negocio (`LimiteClientesAlcanzado`) y `10` ventas activas por cliente (`LimiteVentasAlcanzado`).
- **Compatibilidad de generación de cliente en Windows:** se actualizó `scripts/generar-cliente.mjs` para invocar la API de Codama directamente desde Node y evitar el fallo del cargador ESM con rutas `C:\` en Windows.

## Estructura del repositorio

- `programa/src/lib.rs` — Código fuente del programa Anchor desplegado en Devnet.
- `idl.json` — IDL exportado desde Solana Playground con el Program ID propio.
- `clients/js/` — Cliente TypeScript generado con Codama.
- `src/` — Aplicación web en React + TypeScript conectada a Devnet.
- `tests/integracion-cliente.test.ts` — Pruebas automatizadas de PDAs, serialización de instrucciones (`registrar_venta`, `cambiar_monto`, `renombrar_cliente`, `eliminar_cliente`), validaciones y traducción de errores.
- `scripts/` — Scripts de importación de IDL, generación de cliente y verificación de contrato.
- `evidencias/` — Capturas de pantalla del despliegue y pruebas en Devnet.

## Instalación y ejecución local

### Requisitos previos
- Node.js 22 o superior
- Extensión de wallet compatible con Solana (por ejemplo, Phantom) configurada en **Solana Devnet** con SOL de prueba

### Pasos
```powershell
npm.cmd ci
npm.cmd run verificar
npm.cmd run dev
```

*(Si aparece un error de sincronización de dependencias, ejecuta `npm.cmd install` en lugar de `npm.cmd ci`.)*

Abrir en el navegador: `http://localhost:5173/`

## Resultados de las pruebas

### Verificación automatizada (`npm.cmd run verificar`)
- `tsc -b` (comprobación de tipos TypeScript): **Aprobado**
- `npm test` (PDAs, discriminadores y roles de `renombrar_cliente` y `eliminar_cliente`, límites de `MONTO_MAXIMO` y traducción de errores personalizados): **Aprobado**
- `comprobar:idl` (`Contrato coherente: IDL, Program ID y cliente generado`): **Aprobado**
- `vite build` (compilación de producción): **Aprobado**

### Pruebas funcionales en Devnet

| Prueba | Resultado esperado | Estado |
|---|---|---|
| Crear negocio | Registro PDA creado y visible | Aprobado |
| Crear cliente | Cliente registrado con ID secuencial | Aprobado |
| Renombrar cliente *(mejora propia)* | Nombre actualizado sin alterar ID ni historial | Aprobado |
| Registrar venta | Venta guardada y vinculada al cliente | Aprobado |
| Consultar registro | Datos del negocio, clientes y ventas visibles | Aprobado |
| Modificar importe | Monto de venta actualizado | Aprobado |
| Validar importe > 100,000 / vacío *(mejora propia)* | Operación bloqueada / rechazada | Aprobado |
| Eliminar cliente con ventas | Operación rechazada (`ClienteConVentas`) | Aprobado |
| Devolver venta | Venta eliminada y cuenta cerrada | Aprobado |
| Eliminar cliente sin ventas | Cliente eliminado y cuenta cerrada | Aprobado |

## Transacciones verificables en Solana Explorer (Devnet)

- **Programa desplegado (historial completo):** [Ver programa en Solana Explorer](https://www.google.com/search?q=https://explorer.solana.com/address/Csvtxy884pbTbDjWVtVAC1agj5UYfAoysQ5ihJ2RJxTy%3Fcluster%3Ddevnet)
- **Wallet de pruebas (historial completo de operaciones):** [Ver transacciones en Solana Explorer](https://www.google.com/search?q=https://explorer.solana.com/address/GHKHJymrkMUpQWPmAs9sEdFQhNpp9nwABT4FbbFVz2cq%3Fcluster%3Ddevnet)

### Muestra de transacciones ejecutadas en Devnet

| # | Firma (abreviada) | Enlace en Solana Explorer |
|---|---|---|
| 1 | `2eRErQ...RdYPZM` | [Ver transacción 1](https://explorer.solana.com/tx/2eRErQpSXMGsQwAkt5QXvhcknA3VvY5sm3szuh4UcEM8PWhnr6kuPbR6Pvwd9iHcskFJ7j6yDpMrAzG5N5RdYPZM?cluster=devnet) |
| 2 | `3fmUyM...Bf7EYc` | [Ver transacción 2](https://explorer.solana.com/tx/3fmUyMaKxk16BryQEG4oKM7B2aygn5uuZECgXbk9VTt1KsVYgDTDYziJzKgxny7G8vMnkzYE8oxxxLh6ffBf7EYc?cluster=devnet) |
| 3 | `1RgggK...kbaBik` | [Ver transacción 3](https://explorer.solana.com/tx/1RgggKGKtBhcZCXAabKZvkKc2pKdkeKAhQX5gKiYNnotUzHxPrKkSh2AiLgnZGC8KxQ96DWWuGFGDhko9kbaBik?cluster=devnet) |
| 4 | `2acYXx...UneTms` | [Ver transacción 4](https://explorer.solana.com/tx/2acYXxr3X26NNuodzGK6cyUE4VXPVhqjGVBkNx3Xbwcbb7qMmcRUGZJMWaSv37mofnQSiQS7BorKXpYkMgUneTms?cluster=devnet) |
| 5 | `5mBo9T...oSP5Yu` | [Ver transacción 5](https://explorer.solana.com/tx/5mBo9THjwxrES3ehPCPsV5zf9mvA6LfiMJTUEt3WkkbUNpCxovbTTRp7P5V5QxkrpLUPsiC46Tdx7uwxVsoSP5Yu?cluster=devnet) |

