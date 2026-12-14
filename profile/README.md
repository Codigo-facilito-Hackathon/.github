# Docuvia AI
 
**Asistente de trámites con inteligencia artificial que revisa los documentos de una persona *antes* de
que salga de casa, para que nadie viaje a una cita y se devuelva por un papel que le faltaba.**
 
🌐 **Demo:** https://docuvia.amplify.app/ · 🎬 **Video:** _[Ver Vídeo](https://drive.google.com/drive/folders/1YUW5YFaoRYgZIIcsP3Mptqutk-9m-Ae2?usp=sharing)_ · 🏆 **Reto 3: Impacto Social**
 
---
 
## El problema
 
Una persona que vive en una vereda necesita una cita médica en la ciudad. No sabe con certeza qué
documentos le piden, así que lleva los que cree que sirven. Después de horas de viaje y de gastar lo que
no le sobra, en la clínica le dicen que el certificado de la EPS no está vigente o que le falta la orden
médica. Se devuelve sin la cita.
 
Esto pasa a diario en Colombia con trámites de salud y de educación. Las listas de requisitos son
genéricas, y nadie le dice a la persona **si lo que tiene sirve** hasta que ya hizo el viaje.
 
## El reto que resolvemos
 
**Reto 3: Impacto Social.** *¿Cómo lograr que cualquier persona inicie y concluya lo que necesita?*
 
Docuvia está pensada para quienes enfrentan **barreras contextuales y económicas**, como las personas de
zonas rurales, para quienes un documento que falta significa un viaje perdido. Las guía **paso a paso y en
lenguaje claro**, sin crear una cuenta y desde el celular.
 
## La solución
 
Docuvia actúa como un **intermediario** entre la persona y la entidad:
 
1. **Cuenta lo que necesita, en sus palabras.** "Necesito que la EPS me autorice una resonancia." La IA
   identifica el trámite.
2. **Responde unas pocas preguntas** sobre su caso y ve **solo** los documentos que le aplican.
3. **Sube fotos o PDF de sus documentos.** Docuvia los lee, los clasifica y comprueba que **cumplan lo
   solicitado**: que estén vigentes, que sean legibles, que la afiliación esté activa y que los datos
   coincidan entre un documento y otro.
4. **Sabe qué le falta o qué corregir**, explicado en lenguaje claro.
5. **Con todo completo**, programa su cita o recibe la confirmación por correo.
 
Las entidades cuentan con un **panel de revisores**, donde una persona ve lo que extrajo la IA, con su
evidencia, y corrige lo necesario.
 
### Qué la hace diferente
- **Valida el expediente completo**, no documentos sueltos: cruza los datos entre documentos (por ejemplo,
  el número de cédula del paciente en la cédula, la EPS y la orden médica).
- **Detecta cuando la IA podría equivocarse:** si el dato que extrajo no aparece en el texto del
  documento, lo marca para revisión. Las decisiones importantes las toma el código con reglas claras.
- **Un trámite nuevo se agrega sin programar**, editando un archivo de configuración.
- **Serverless:** escala sola, solo cuesta cuando se usa, y los documentos se **borran automáticamente a
  los 7 días**.
 
---
 
## Arquitectura en AWS
 
```mermaid
flowchart LR
    U[Ciudadano / Revisor] --> AMP[AWS Amplify<br/>sitio web]
    U --> APIGW[Amazon API Gateway]
    APIGW -. revisores .-> COG[Amazon Cognito]
    APIGW --> L[AWS Lambda]
    L <--> DDB[(Amazon DynamoDB)]
    L --> BR[Amazon Bedrock<br/>IA generativa]
    U -->|sube documentos| S3[(Amazon S3)]
    S3 --> TX[Amazon Textract<br/>lectura de documentos]
    TX --> SNS[Amazon SNS] --> L
```
 
| Servicio | Rol |
|---|---|
| **Amazon Bedrock** | Identifica el trámite, clasifica cada documento, extrae sus datos y redacta la recomendación |
| **Amazon Textract** | Lee el texto y los campos de fotos y PDF |
| **AWS Lambda** | Toda la lógica, sin servidores |
| **Amazon S3** | Almacena los documentos, con subida directa desde el navegador y borrado automático |
| **Amazon DynamoDB** | Expedientes y resultados |
| **Amazon API Gateway** | API con límite de peticiones y autorización de revisores |
| **Amazon Cognito** | Inicio de sesión de revisores |
| **Amazon SNS** | Avisa cuándo terminó la lectura de un documento |
| **AWS Amplify** | Publica el sitio web |
| **Amazon CloudWatch** · **AWS SAM / CloudFormation** | Registros e infraestructura como código |
 
---
 
## 🚀 Probar la demo
 
**Demo en línea:** https://docuvia.amplify.app/
 
**Como ciudadano (sin cuenta)**
1. Elija **Salud** o **Educación** y describa su trámite, o elíjalo de la lista.
2. Suba los documentos de ejemplo de la carpeta [`documentos-demo/`](https://github.com/Codigo-facilito-Hackathon/frontend/tree/main/documentos-demo) del repositorio `frontend`. Allí está indicado
   qué responder y qué resultado esperar en cada trámite.
3. Vea el checklist, la recomendación de la IA y, con el expediente completo, programe la cita.
 
**Como revisor**
1. Entre en **Acceso revisores** (arriba a la derecha).
2. Use la cuenta de demostración:
   - Correo: `admintest@test.com`
   - Contraseña: `admintest7`
3. Elija una categoría y revise los expedientes: campos extraídos, evidencia y correcciones.
 
> ⚠️ Es una demo pública con fines de evaluación. Use solo los documentos de ejemplo; no suba documentos
> reales.
 
---
 
## Repositorios
 
| Repositorio | Contenido |
|---|---|
| [**Backend**](https://github.com/Codigo-facilito-Hackathon/Backend) | API serverless, análisis con IA e infraestructura como código (AWS SAM): Lambda, Bedrock, Textract, S3, DynamoDB, API Gateway, Cognito y SNS |
| [**frontend**](https://github.com/Codigo-facilito-Hackathon/frontend) | Aplicación web (Next.js), publicada en AWS Amplify |
| [**frontend / documentos-demo**](https://github.com/Codigo-facilito-Hackathon/frontend/tree/main/documentos-demo) | Documentos de ejemplo, ficticios y sin validez, para probar cada trámite |
 
