
## 🧪 Laboratorio: Búsqueda avanzada, Transacciones y Documentos clínicos (Composition) en FHIR
🎯 Objetivo

Aplicar consultas avanzadas en FHIR, usar transacciones para crear múltiples recursos en una sola operación y generar un documento clínico (Composition) que consolide información de un encuentro médico.

🏥 Contexto clínico

El Hospital Regional está implementando un módulo de atención ambulatoria.
El sistema debe permitir:

Buscar pacientes y observaciones con filtros avanzados.

Registrar en un único paso el alta de un paciente, un encuentro y una observación.

Generar un documento clínico (Composition) que resuma la atención de un paciente, integrando texto narrativo y recursos estructurados.

🔧 Instrucciones del laboratorio
1. Búsqueda avanzada en FHIR

Instrucción: Recuperar pacientes de apellido “García” nacidos después del 2000.

Petición en Postman:

GET [baseURL]/Patient?family=Garcia&birthdate=gt2000-01-01


Resultado esperado: Lista filtrada de pacientes.

Otra búsqueda: Obtener observaciones de glucosa en sangre de un paciente específico (Patient/123):

GET [baseURL]/Observation?code=http://loinc.org|2339-0&subject=Patient/123


Resultado esperado: Observaciones de glucosa del paciente.

2. Transacciones en FHIR

Instrucción: Crear un paciente, un encuentro y una observación de peso en una única operación atómica.

Petición en Postman (Bundle transaction):
```bash

{
  "resourceType": "Bundle",
  "type": "transaction",
  "entry": [
    {
      "fullUrl": "urn:uuid:patient1",
      "resource": {
        "resourceType": "Patient",
        "name": [{ "family": "Pérez", "given": ["Laura"] }],
        "gender": "female",
        "birthDate": "1995-03-15"
      },
      "request": { "method": "POST", "url": "Patient" }
    },
    {
      "fullUrl": "urn:uuid:encounter1",
      "resource": {
        "resourceType": "Encounter",
        "status": "finished",
        "subject": { "reference": "urn:uuid:patient1" }
      },
      "request": { "method": "POST", "url": "Encounter" }
    },
    {
      "resource": {
        "resourceType": "Observation",
        "status": "final",
        "code": {
          "coding": [{ "system": "http://loinc.org", "code": "29463-7", "display": "Body Weight" }]
        },
        "subject": { "reference": "urn:uuid:patient1" },
        "encounter": { "reference": "urn:uuid:encounter1" },
        "valueQuantity": { "value": 65, "unit": "kg" }
      },
      "request": { "method": "POST", "url": "Observation" }
    }
  ]
}

```

Resultado esperado: Los tres recursos se crean exitosamente y se vinculan entre sí.

3. Documentos clínicos (Composition)

Instrucción: Generar un documento que resuma la consulta de Laura Pérez, incluyendo nota clínica y observación de peso.

Petición en Postman (POST Composition):

```bash

{
  "resourceType": "Composition",
  "status": "final",
  "type": {
    "coding": [{ "system": "http://loinc.org", "code": "34133-9", "display": "Summary of episode note" }]
  },
  "subject": { "reference": "Patient/123" },
  "encounter": { "reference": "Encounter/456" },
  "date": "2025-09-11T10:00:00Z",
  "title": "Resumen de consulta ambulatoria",
  "author": [{ "reference": "Practitioner/789", "display": "Dr. Juan Torres" }],
  "section": [
    {
      "title": "Notas clínicas",
      "text": {
        "status": "generated",
        "div": "<div>Paciente refiere dolor lumbar agudo. Se indica reposo y control en 7 días.</div>"
      }
    },
    {
      "title": "Observaciones",
      "entry": [{ "reference": "Observation/999", "display": "Peso corporal 65 kg" }]
    }
  ]
}

```

Resultado esperado:

El servidor devuelve el recurso Composition creado.

El documento incluye narración (texto clínico) y referencias a recursos estructurados (Observation, Patient, Encounter).

Se puede recuperar con:

GET [baseURL]/Composition/[id]


