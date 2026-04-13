# FerIA Infrastructure 🏗️

Backend serverless e infraestructura como código de **FerIA** — plataforma B2B2C de acompañamiento financiero con IA, construida íntegramente sobre AWS con CDK v2.

> 🔗 Frontend (repo complementario): [`feria`](https://github.com/jesus1612/feria) — Ionic React + Capacitor

---

## ¿Qué hace este backend?

FerIA permite a los usuarios registrar movimientos financieros por texto o voz, conversar con un tutor de IA personalizado, y desbloquear logros que refuerzan hábitos financieros. Este repo es el motor completo detrás de esa experiencia.

---

## Arquitectura

```
┌─────────────────────────────────────────────┐
│           CLIENTE  (repo: feria)             │
│       Ionic React · Capacitor · Amplify      │
└───────────────┬─────────────────────────────┘
                │ OAuth / JWT
                ▼
┌───────────────────────┐    ┌─────────────────────────────┐
│    Amazon Cognito      │    │     Amazon API Gateway       │
│  · Email + Password   │◄──►│   REST API + WebSocket API   │
│  · Google OAuth       │    └──────────────┬──────────────┘
└───────────────────────┘    JWT Authorizer │
                                            │
              ┌─────────────────────────────┼──────────────────────────┐
              │              AWS Lambda  (Node.js 20)                   │
              │  ┌────────────────┐  ┌────────────────┐                │
              │  │ Ingestion      │  │ Voice API      │                │
              │  │ Handler        │  │ + Processor    │                │
              │  ├────────────────┤  ├────────────────┤                │
              │  │ Chat REST      │  │ Chat WebSocket │                │
              │  ├────────────────┤  ├────────────────┤                │
              │  │ Engagement     │  │ Users API      │                │
              │  └───────┬────────┘  └───────┬────────┘                │
              └──────────┼───────────────────┼────────────────────────┘
                         │                   │
          ┌──────────────▼───────────────────▼──────────────┐
          │                  Servicios AWS                    │
          │  DynamoDB (on-demand)   Amazon Bedrock (Claude)  │
          │  Amazon S3 (audio)      Amazon Transcribe / STT  │
          └──────────────────────────────────────────────────┘
```

### Pipeline de voz (event-driven)

El registro por voz no pasa por el servidor — el cliente sube el audio directo a S3:

```
Cliente → POST /voice-jobs → URL prefirmada S3
Cliente → PUT audio → S3
S3 ObjectCreated → Lambda Voice Processor
Lambda → Transcribe (STT) → Bedrock (clasificación) → DynamoDB
```

Esto desacopla el upload del procesamiento y permite reintentos naturales sin bloquear al usuario.

---

## Stack

| Capa | Tecnología |
|---|---|
| IaC | AWS CDK v2 · TypeScript |
| Compute | AWS Lambda · Node.js 20 |
| API | Amazon API Gateway REST + WebSocket |
| Auth | Amazon Cognito (email/password + Google OAuth) |
| Base de datos | Amazon DynamoDB on-demand |
| IA / LLM | Amazon Bedrock (Claude Sonnet) |
| Voz → Texto | Amazon Transcribe · AssemblyAI (configurable via env) |
| Storage | Amazon S3 (audio privado con URL prefirmada) |
| Testing | Jest |

---

## Módulos Lambda

### `IngestionHandler`
Recibe movimientos financieros manuales (ingresos/gastos), los clasifica con IA y los persiste en DynamoDB.

### `VoiceAPI` + `VoiceProcessor`
- **VoiceAPI:** crea el job de transcripción y devuelve URL prefirmada de S3.
- **VoiceProcessor:** disparado por evento S3. Transcribe el audio, extrae movimientos con Bedrock y los persiste. Soporta propósitos `movement` y `onboarding`.

### `ChatREST`
Tutor financiero conversacional. Mantiene historial de conversaciones en DynamoDB e inyecta contexto financiero del usuario en cada turno para respuestas personalizadas.

### `ChatWebSocket`
Canal de streaming en tiempo real vía API Gateway WebSocket:
```
→ { "action": "chat.start", "prompt": "...", "idToken": "..." }
← chat.delta  (tokens parciales)
← chat.done   (respuesta completa)
← chat.error  (errores)
```

### `Engagement`
Motor de logros y gamificación. Evalúa reglas de comportamiento financiero auditables y desbloquea logros bajo dos ejes: **Claridad** (completitud del registro) y **Control del mes** (vs. patrones propios del usuario).

### `UsersAPI`
CRUD completo de perfiles:
```
GET    /users
POST   /users           body: { name, email, negocio?, giro?, producto_estrella? }
GET    /users/{userId}
PUT    /users/{userId}
DELETE /users/{userId}
```

### `TiposMovimiento`
Catálogo de categorías y tipos de movimiento consultable por el frontend.

---

## Autenticación

Flujo OAuth Authorization Code con Cognito Hosted UI:

1. El cliente inicia sesión en Cognito (email/password o Google).
2. Cognito emite ID token + access token.
3. El frontend envía: `Authorization: Bearer <idToken>` en cada request.
4. API Gateway valida con el Cognito User Pools Authorizer antes de invocar cada Lambda.

---

## Modelo de datos (DynamoDB)

| Tabla | Contenido |
|---|---|
| `FeriaData` | Movimientos financieros (ingresos/gastos) con GSI por usuario+fecha |
| `ChatConversations` | Sesiones de chat del tutor |
| `ChatMessages` | Mensajes individuales por conversación |
| `FeriaEngagement` | Estado de logros y retos por usuario |
| `TiposMovimiento` | Catálogo de categorías |
| `UsersTable` | Perfiles de usuario |

Todas las tablas usan **on-demand capacity** — sin gestión manual de throughput.

---

## Setup local y despliegue

### Prerrequisitos
- Node.js 20+
- Cuenta AWS con acceso a Bedrock habilitado en la región

### Instalación

```bash
git clone https://github.com/jesus1612/feria-infraestructure
cd feria-infraestructure
npm install
cp .env.example .env
# Rellenar .env con tus credenciales
```

### Variables de entorno

```env
# AWS
AWS_ACCESS_KEY_ID=...
AWS_SECRET_ACCESS_KEY=...
AWS_DEFAULT_REGION=mx-central-1
CDK_DEFAULT_ACCOUNT=tu-account-id
CDK_DEFAULT_REGION=mx-central-1

# Cognito (Google OAuth opcional)
COGNITO_DOMAIN_PREFIX=...
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...

# IA
BEDROCK_MODEL_ID=anthropic.claude-3-haiku-20240307-v1:0
```

### Comandos CDK

> Usar siempre `npm run cdk` para que `dotenv-cli` cargue el `.env` automáticamente.

```bash
# Primera vez en una cuenta/región nueva
npm run cdk -- bootstrap aws://ACCOUNT_ID/REGION

# Ver qué cambia antes de desplegar
npm run cdk -- diff

# Desplegar
npm run cdk -- deploy

# Ver CloudFormation template generado
npm run cdk -- synth
```

### Otros comandos

```bash
npm run build   # Compilar TypeScript
npm run watch   # Observar y compilar en cambios
npm run test    # Tests con Jest
```

---

## Decisiones de diseño

**Lambda por dominio** — cada handler tiene una responsabilidad clara. Escalado independiente, menor blast radius ante fallos y deploys sin afectar otras rutas.

**DynamoDB on-demand** — sin gestión de capacidad para un MVP. Costo proporcional al uso real y cero fricción operativa para equipo pequeño.

**Pipeline de voz event-driven** — desacoplar el upload del procesamiento permite que el cliente no bloquee esperando la transcripción. S3 actúa como buffer y los reintentos son gratuitos.

**CDK en TypeScript** — mismo lenguaje que el resto del stack. Infraestructura revisable por PR, reproducible en cualquier cuenta con un comando.

**BEDROCK_MODEL_ID configurable** — permite cambiar de modelo (Haiku → Sonnet → Opus) por variable de entorno sin tocar código.

---

## Roadmap

- [ ] Multi-entorno formal (dev / staging / prod) con cuentas AWS separadas
- [ ] Secretos en AWS Secrets Manager
- [ ] WAF + rate limiting por ruta
- [ ] Observabilidad: métricas de negocio + trazas distribuidas (X-Ray)
- [ ] Contratos de API con OpenAPI
- [ ] Motor de reglas de logros configurable sin redeploy
- [ ] Modo offline-first con sync posterior en frontend

---

## Contexto

FerIA nació en un hackathon orientado al **ODS 8** (Trabajo decente y crecimiento económico). La arquitectura está pensada para crecer a un modelo B2B2C donde organizaciones (fintechs, aseguradoras, programas de bienestar laboral) ofrecen la plataforma a sus comunidades de usuarios.

MIT — ver [LICENSE](LICENSE)
