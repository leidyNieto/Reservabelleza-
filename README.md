# ReservaBelleza — MVP

Citas para peluquerías, barberías, uñas, spas y profesionales independientes, por **Telegram** (bot + Mini App).
Una instalación atiende a **un solo negocio**, con su propia base de datos.

La arquitectura, el modelo de datos y las decisiones están en el documento
*ReservaBelleza — Especificación técnica y arquitectura propuesta*. Resumen: monolito modular en Python/FastAPI
sobre PostgreSQL 16; la base garantiza que un profesional nunca tenga dos citas cruzadas
(`EXCLUDE USING gist` sobre el bloque de cada parte de cita).

## Qué incluye el MVP

| Flujo | Dónde |
|---|---|
| F1 Primer Administrador con código de un solo uso; datos, horario, sedes, zonas, reglas | Bot `/configurar <código>` + API |
| F2 Categorías y servicios con precio, «desde», duración, preparación, recargo, condiciones | API (`/docs`) |
| F3 Profesionales: invitación de 48 h, especialidades con precio/duración propios, tramos, bloqueos | API + bot `/start INV…` |
| F4 Registro del cliente con consentimiento y teléfono | Bot |
| F5 Reserva: modalidad → servicios → profesional o «cualquiera» → día → hora → resumen → confirmar | Bot y Mini App |
| F6 Recepción agenda para clientes sin Telegram, sin límite de anticipación | API |
| F7 Confirmación automática o manual; vencimiento a Expirada | Bot (botones) + worker |
| F8 Mis citas, cancelar (plazo 4 h), reprogramar conservando precio y duración | Bot |
| F9 Agenda del día y semanal; llegó, iniciar, finalizar, no asistió (tolerancia 15 min) | Bot `/agenda` + Mini App |
| F10 Recordatorios (día anterior 18:00 y 2 h antes) con «Confirmo» / «Necesito cancelar» | Worker + bot |
| F11 Reporte: atendidas, canceladas, ausencias, ocupación, servicios más pedidos | API `/reports/summary` |

## Mini App por rol

| Rol | Pestañas |
|---|---|
| Cliente | Reservar (para sí mismo) |
| Recepción | Reservar (busca o crea al cliente y agenda por él) · Agenda (día con acciones + semana) |
| Profesional | Agenda (sus citas del día con Llegó / Iniciar / Finalizar / No asistió + semana) |
| Administrador | Lo de Recepción + Administración: resumen y reportes, servicios, personal e invitaciones, reglas |

## Estructura

```
app/
  domain/        reglas puras: motor de franjas (availability.py), tarifas, nombres
  services/      casos de uso: offer (oferta y disponibilidad), booking (citas), admin (config, catálogo, personal, clientes)
  api/           FastAPI: deps (identidad Telegram y roles) + rutas por módulo
  bot/           bot de Telegram (aiogram 3) — cliente delgado de la API
  miniapp/       Mini App (HTML/JS): calendario de reserva y agenda semanal
  worker.py      vencimientos, recordatorios, alertas y envío de la tabla de salida
  models.py      modelo de datos (25 tablas)
  seed_demo.py   negocio de demostración
tests/           37 pruebas: 15 del motor de franjas, 21 de flujos contra PostgreSQL real, 1 del bot
```

## Puesta en marcha (Docker)

1. Crea el bot con @BotFather y copia el token.
2. `cp .env.example .env` y completa `TELEGRAM_BOT_TOKEN`, `BOT_USERNAME`, `BOT_API_TOKEN`, `SETUP_CODE`, `PUBLIC_BASE_URL`.
3. `docker compose up -d --build`
4. Pon un proxy HTTPS (Caddy o Nginx) delante del puerto 8000: la Mini App exige HTTPS.
   En @BotFather configura el *Menu Button* con `https://tu-dominio/app/`.
5. En Telegram, el dueño escribe al bot `/configurar <SETUP_CODE>` y queda como Administrador.
6. Configura el negocio en `https://tu-dominio/docs` (Swagger) o carga la demo: `docker compose exec api python -m app.seed_demo`.
7. Comparte el enlace de reserva (`/enlace` en el bot).

## Desarrollo local sin Docker

```bash
pip install -r requirements.txt
createdb reservabelleza
export DATABASE_URL=postgresql+psycopg://postgres@localhost/reservabelleza SETUP_CODE=DEMO-1 BOT_API_TOKEN=dev ALLOW_DEBUG_AUTH=1
uvicorn app.main:app --reload             # API + Swagger en /docs + Mini App en /app
python -m app.seed_demo                   # datos de demostración
python -m app.worker                      # tareas programadas
TELEGRAM_BOT_TOKEN=... python -m app.bot.main
```

Con `ALLOW_DEBUG_AUTH=1` puedes abrir la Mini App fuera de Telegram:
`http://localhost:8000/app/?debug_tg=9001` (cliente demo) o `?debug_tg=3001#agenda` (recepción).

## Pruebas

```bash
createdb rb_test
TEST_DATABASE_URL=postgresql+psycopg://postgres@localhost/rb_test pytest -q
```

Incluyen: código de un solo uso, rangos de reglas, catálogo con rangos de precio, franjas encadenadas con margen
de 35 min, varios servicios con dos profesionales sin esperas, «cualquier profesional» con desempate BR-013,
domicilio con desplazamiento y recargos, confirmación manual y vencimiento, reprogramación que conserva el precio,
plazo de cancelación, tolerancia de ausencia, bloqueo que marca «requiere atención», cambio manual de precio,
recordatorios sin duplicados, **dos reservas simultáneas de la misma franja (solo una se crea)** y un INSERT
directo en la base que la restricción rechaza.

## Decisiones de implementación (preguntas abiertas de SPEC-005)

Documentadas en el documento de arquitectura («Fuentes y supuestos»). Las más visibles:
citas creadas por el personal nacen Confirmadas; un solo margen por profesional al final de su última parte;
a domicilio la primera hora es inicio del hueco + desplazamiento; al cerrar antes de tiempo se libera todo el bloque.

## Pendiente para la iteración 2

Solicitudes de cambio de horario del Profesional (tabla `schedule_request` ya creada), pantalla de resolución de
citas «requiere atención», cambio de tipo de operación desde el bot, unión de fichas, eliminación de cuenta,
panel de administración en la Mini App, reportes con gráficos, migraciones con Alembic.
