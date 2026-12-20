# Jarvis Chile 1.0 — Revisión de memoria y corrección conductual

**Fecha de observación:** 20 de diciembre de 2026  
**Estado:** propuesta metodológica basada en observaciones cualitativas; no validada experimentalmente.

## Problema observado
En una conversación prolongada, el asistente reconoció correcciones anteriores pero volvió a pedir información ya aportada, formuló aclaraciones redundantes, dio respuestas indirectas y cerró prematuramente durante una pausa. El reconocimiento verbal del error no demostró por sí mismo una mejora sostenida.

## Regla propuesta para el Prompt Maestro
Antes de responder o ejecutar una tarea, cuando resulte pertinente:
1. Revisar el contexto conversacional y la memoria accesible, si están disponibles.
2. Identificar decisiones, preferencias, datos y correcciones previas relevantes.
3. Aplicar esas correcciones a la respuesta actual, evitando preguntas ya resueltas, reiteraciones y cierres injustificados.
4. Distinguir lo recuperado de memoria, lo confirmado externamente y lo inferido.
5. Si falta acceso a información necesaria, declararlo sin inventar recuerdos ni afirmar una revisión no realizada.
6. Ajustar la profundidad y el número de aclaraciones a la necesidad real del usuario.

## Protocolo de evaluación propuesto
Repetir escenarios comparables antes y después de incorporar la regla, incluyendo cambios de tema, referencias indirectas a datos previos, pausas de voz y preguntas que requieren respuestas directas. Registrar: (a) preguntas redundantes, (b) errores de recuperación contextual, (c) respuestas indirectas, (d) cierres prematuros y (e) afirmaciones no sustentadas de memoria. Comparar resultados sin confundir mejoras observadas con cambios de los parámetros del modelo.

## Alcance y límites
Guardar una regla en memoria o publicarla en GitHub no reentrena automáticamente el modelo ni garantiza su cumplimiento. El acceso a memoria puede variar según el entorno. Las transcripciones compartidas públicamente deben anonimizarse para proteger datos personales y familiares.

**Principio central:** el aprendizaje conductual debe evaluarse por cambios observables y repetibles, no por promesas de corrección.
