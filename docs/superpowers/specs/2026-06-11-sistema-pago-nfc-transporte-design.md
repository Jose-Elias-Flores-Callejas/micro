# Sistema de Pago NFC para Transporte Público - Santa Cruz

## Resumen

Sistema de pago electrónico para micros en Santa Cruz usando tarjetas NFC como identificador único, con saldo centralizado en servidor. PoC para licitación pública con 2 teléfonos Android simulando micros, 1 tarjeta NFC, servidor en laptop y dashboard en tiempo real.

## Arquitectura General

```
App Conductor (RN) ──┐                        ┌── Dashboard Web (React)
  (NFC + WiFi)        │                        │
                      ├── WiFi ───▶ Backend ───┤
                      │            (Rust)      │
App Conductor (RN) ──┘            PostgreSQL    │
  (NFC + WiFi)                                  └── App Pasajero (RN)
                                                    (saldo, QR, bloquear)
```

### Componentes

1. **Backend (Rust + Axum + PostgreSQL)**
   - Corre en laptop del presentador
   - API REST: `POST /pay`, `GET /card/:uid`, `POST /block`, `POST /top-up`, `GET /transactions/:uid`
   - WebSocket para dashboard en tiempo real
   - Lógica de tarifas, control de 3 viajes offline, lista negra distribuida

2. **App Conductor (React Native)**
   - Pantalla principal: lector NFC + selector de tarifa (General Bs 3, Adulto Mayor Bs 2, Estudiante Bs 1, Niño Bs 0.50)
   - Tapa tarjeta → lee UID → envía `POST /pay` → muestra resultado
   - Cache local de lista negra (tarjetas bloqueadas)

3. **App Pasajero (React Native)**
   - Saldo actual
   - Historial de viajes
   - QR único de la tarjeta para recargas
   - Botón "Bloquear tarjeta"

4. **Dashboard Web (React)**
   - Transacciones en vivo vía WebSocket
   - Saldo actual de la tarjeta
   - Botón de recarga real (la recarga se registra en el historial de transacciones)
   - Estado de conexión de cada micro

## Flujo de Pago (Online)

```
1. Conductor selecciona tarifa (ej: General - Bs 3)
2. Pasajero acerca tarjeta NFC
3. App lee UID de la tarjeta
4. App envía POST /pay { card_uid, amount, micro_id }
5. Backend verifica:
   a. ¿Tarjeta bloqueada? → 403 "Tarjeta bloqueada"
   b. ¿Saldo suficiente? → descuenta, 200 OK
   c. ¿Saldo insuficiente? → 402 "Saldo insuficiente"
6. App muestra resultado al conductor
```

## Flujo Offline

```
1. Micro no tiene internet
2. App verifica en cache local: ¿tarjeta en lista negra?
   - Sí → rechaza con "Tarjeta bloqueada"
   - No → acepta, guarda transacción en cola local
3. Cuando vuelve internet:
   a. Envía todas las transacciones pendientes
   b. Servidor procesa cada una:
      - Saldo suficiente → descuenta normal
      - Saldo insuficiente → incrementa contador offline_sin_saldo
   c. Si contador == 3 → servidor agrega a lista negra global
   d. Servidor envía lista negra actualizada a TODOS los micros
```

## Reglas de Bloqueo

| Evento | Acción |
|--------|--------|
| 3 viajes offline sin saldo | Servidor bloquea tarjeta + distribuye lista negra |
| Intento con tarjeta bloqueada | Rechazado (incluso offline, por cache local) |
| Usuario recarga | Servidor desbloquea + distribuye actualización |
| Usuario bloquea manualmente | Mismo flujo que bloqueo por deuda |

## Tarifas

| Tipo | Monto |
|------|-------|
| General | Bs 3.00 |
| Adulto Mayor | Bs 2.00 |
| Estudiante | Bs 1.00 |
| Niño | Bs 0.50 |

## Demo - Setup Físico

| Elemento | Cantidad | Rol |
|----------|----------|-----|
| Tarjeta NFC | 1 | Identificador único del pasajero demo |
| Teléfono Android (NFC) | 2 | Simulan Micro 1 y Micro 2 |
| Laptop | 1 | Corre backend + dashboard |
| Red WiFi | 1 | Todos los dispositivos conectados |

## Flujo de la Demo

1. Dashboard proyectado en pantalla
2. App pasajero muestra saldo: Bs 20
3. Micro 1 tapa tarjeta (General Bs 3) → dashboard: "Micro 1: -Bs 3"
4. App pasajero: saldo Bs 17
5. Micro 2 tapa tarjeta (Estudiante Bs 1) → saldo Bs 16
6. Recarga Bs 10 → saldo Bs 26
7. Bloqueo manual → intento fallido → "Tarjeta bloqueada"
8. Desbloqueo → funciona
9. Demo offline: desconectar WiFi, 3 viajes sin saldo, reconectar, ver bloqueo automático
10. Recargar → ver desbloqueo automático

## API

### `POST /pay`
```json
{ "card_uid": "04:AB:CD:EF:12:34", "fare": "general", "micro_id": 1 }
```
→ `200 OK { "status": "approved", "balance": 17.0 }`
→ `402 { "status": "insufficient", "balance": 2.0, "fare": 3.0 }`
→ `403 { "status": "blocked", "reason": "Tarjeta bloqueada" }`

### `GET /card/:uid`
→ `200 { "balance": 20.0, "blocked": false, "offline_trips": 0 }`

### `POST /block`
```json
{ "card_uid": "04:AB:CD:EF:12:34" }
```
→ `200 { "status": "blocked" }`

### `POST /top-up`
```json
{ "card_uid": "04:AB:CD:EF:12:34", "amount": 10.0 }
```
→ `200 { "balance": 27.0 }`

### `GET /transactions/:uid`
→ `200 [{ "micro_id": 1, "fare": "general", "amount": 3.0, "timestamp": "...", "online": true }]`

## Stack Tecnológico

| Capa | Tecnología |
|------|-----------|
| Backend | Rust (Axum) |
| Base de datos | PostgreSQL |
| App Conductor | React Native |
| App Pasajero | React Native |
| Dashboard | React + Vite |
| Comunicación | REST + WebSocket |

## Entregables de la Demo

- [ ] Código del backend Rust
- [ ] App Conductor (APK para instalar en los 2 teléfonos)
- [ ] App Pasajero (APK)
- [ ] Dashboard web (responsive para proyector)
- [ ] Script de migración PostgreSQL (schema + seed data)
- [ ] README con instrucciones de setup
