# Math Quest — AWS SimuLearn: AI-Assisted Development with Kiro

Proyecto desarrollado durante el curso **AWS SimuLearn: AI-Assisted Development with Kiro**, donde se construye una aplicación web de juego matemático progresivo desplegada completamente en AWS usando infraestructura como código.

---

## ¿De qué trata el curso?

**AWS SimuLearn** es una plataforma de aprendizaje práctico de Amazon que simula entornos reales de AWS. Este laboratorio en particular explora cómo usar **Kiro**, el IDE con IA de AWS, para acelerar el desarrollo de infraestructura y aplicaciones cloud mediante asistencia conversacional.

A lo largo del lab se construye toda la infraestructura desde cero usando solo lenguaje natural — sin escribir CloudFormation a mano, sin buscar IDs de recursos manualmente, y sin salir del IDE.

---

## El proyecto: Math Quest

**Math Quest** es una aplicación web de quiz matemático con 8 niveles progresivos, hosteada en EC2 y respaldada por servicios serverless de AWS.

### Pantallas del juego

1. **Registro** — el jugador ingresa su nombre y email
2. **Confirmación** — se le pide confirmar la suscripción SNS en su correo
3. **Juego** — 8 preguntas matemáticas con puntaje en sesión
4. **Resultado final** — resumen de correctas y puntaje

### Las 8 preguntas

| Nivel | Pregunta | Respuesta |
|-------|----------|-----------|
| 1 | ¿Cuánto es 7 + 8? | 15 |
| 2 | ¿Cuánto es 12 * 5? | 60 |
| 3 | ¿Cuánto es 144 / 12? | 12 |
| 4 | ¿Cuánto es 15 al cuadrado? | 225 |
| 5 | ¿Cuál es la raíz cuadrada de 196? | 14 |
| 6 | ¿Cuánto es 2 a la potencia de 5? | 32 |
| 7 | ¿Cuánto es el 18% de 250? | 45 |
| 8 | ¿Cuánto es (8 * 9) + (15 - 7) * 3? | 96 |

---

## Arquitectura

```
Usuario
  │
  ▼
EC2 (t3.small, Amazon Linux 2023)
  ├── Apache httpd (puerto 80)
  ├── index.html         → frontend del juego (HTML/CSS/JS minificado)
  ├── /cgi-bin/submit.py → guarda respuestas en S3 + publica en SNS
  └── /cgi-bin/subscribe.py → suscribe email del jugador a SNS
         │                        │
         ▼                        ▼
   S3 Bucket                 SNS Topic
   answers/<user>/           MathQuestNotifications
   <timestamp>-levelN.json   (email al nivel 4 y al nivel 8)
```

### Recursos AWS desplegados

| Recurso | Detalle |
|---------|---------|
| `AWS::EC2::Instance` | t3.small, Amazon Linux 2023, subred pública existente |
| `AWS::EC2::SecurityGroupIngress` | Regla HTTP puerto 80 sobre SG existente (`LabInstanceSG`) |
| `AWS::SNS::Topic` | `MathQuestNotifications` — notificaciones de hitos |
| S3 Bucket (existente) | `resource-bucket-*` — almacena respuestas como JSON |
| Instance Profile (existente) | `GameInstanceProfile` — permisos IAM para S3 y SNS |

---

## Infraestructura como código

Todo el stack vive en [`math-quest.yaml`](./math-quest.yaml) — una plantilla CloudFormation que:

- Usa `Fn::Join` para inyectar el ARN del topic SNS en el UserData sin romper variables bash `${}`
- Mantiene el UserData bajo el límite de **16 KB** mediante minificación del HTML/JS/Python
- Habilita CGI con un drop-in en `/etc/httpd/conf.d/cgi.conf` (sin tocar `httpd.conf`)
- Escribe el ARN de SNS en `/etc/mathquest.env` para que los scripts Python lo lean en runtime
- Usa `IamInstanceProfile: GameInstanceProfile` para dar permisos a la instancia sin definir recursos IAM

### Despliegue

```bash
# Subir template a S3
aws s3 cp math-quest.yaml s3://<tu-bucket>/math-quest.yaml

# Crear stack
aws cloudformation create-stack \
  --stack-name mathquest \
  --template-url https://<tu-bucket>.s3.amazonaws.com/math-quest.yaml

# Actualizar stack
aws cloudformation update-stack \
  --stack-name mathquest \
  --template-url https://<tu-bucket>.s3.amazonaws.com/math-quest.yaml
```

---

## Backend: scripts CGI en Python

### `submit.py`
- Lee el POST body con `sys.stdin.buffer.read()`
- Guarda la respuesta como JSON en S3: `answers/<usuario>/<timestamp>-levelN.json`
- Si `notify == "halfway"` (nivel 4) o `"complete"` (nivel 8), publica en SNS con nombre, timestamp y cantidad de intentos
- Usa `subprocess.run(["/usr/bin/aws", ...])` para llamadas AWS

### `subscribe.py`
- Recibe el email del jugador
- Lee el ARN del topic desde `/etc/mathquest.env`
- Llama a `aws sns subscribe --protocol email`

### Estructura de un registro en S3

```json
{
  "username": "Ana",
  "answer": "225",
  "level": 4,
  "correct": true,
  "timestamp": "2026-05-29T17:05:00+00:00"
}
```

### Ejemplo de notificación SNS

```
Student: Ana
Milestone: Completed Level 4 (halfway)
Time: 2026-05-29T17:05:00+00:00
Attempts so far: 5
```

---

## Lo que se aprende en el curso

- Usar Kiro para generar y iterar plantillas CloudFormation conversacionalmente
- Descubrir recursos existentes en una cuenta AWS (subnets, SGs, instance profiles) con AWS CLI
- Resolver el límite de 16 KB de UserData con minificación
- Evitar conflictos entre `Fn::Sub` y variables bash `${}` usando `Fn::Join`
- Integrar EC2 + S3 + SNS en una arquitectura event-driven simple
- Desplegar y actualizar stacks desde S3 con template URL

---

## Autor

**Jorge Raucog** — [@Jraucog](https://github.com/Jraucog)

Curso: *AWS SimuLearn — AI-Assisted Development with Kiro*
