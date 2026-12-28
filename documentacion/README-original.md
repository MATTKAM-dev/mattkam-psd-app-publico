> Documento original adaptado para exposición pública. Describe el proyecto privado; las referencias al código, archivos o despliegue no implican que estén incluidos aquí. Se omiten bloques técnicos, capturas y datos de contacto.

# MATTKAM PSD App

Digitalización del perfil sociodemográfico (PSD) para investigación en condiciones de salud y riesgo ergonómico en el puesto de trabajo. Reemplaza el instrumento en papel utilizado tradicionalmente para esta recolección, permitiendo captura de datos en campo desde cualquier dispositivo con navegador.

Desarrollada por Wilbis Andrés Camargo Peñaranda en el marco del proyecto de investigación de la Especialización en Seguridad y Salud en el Trabajo, Universidad de Pamplona (Cohorte XIII-1, 2026), aplicado en Productos Drucky.

**Desarrollo:** Wilbis Andrés Camargo Peñaranda

## Qué es el perfil sociodemográfico (PSD)

El PSD es un instrumento de recolección de datos usado en investigación de salud ocupacional para caracterizar a la población trabajadora: edad, sexo, antigüedad en el cargo, condiciones socioeconómicas, antecedentes médicos y presencia de síntomas musculoesqueléticos (dolor, molestia o limitación en cuello, hombros, espalda, muñecas, etc.). Cruzado con los resultados de una evaluación ergonómica (por ejemplo, RULA), permite identificar qué características de la población se asocian con mayor riesgo, información que sustenta las recomendaciones de intervención del estudio.

Esta app reemplaza el formato en papel: el trabajador completa un formulario guiado por pasos, la información se guarda directamente en la base de datos, y el investigador consulta y exporta los registros desde la pestaña protegida por login.

## Estructura del proyecto

[El bloque técnico se conserva únicamente en el repositorio privado.]

## Stack técnico

| Componente | Tecnología | Justificación |
|---|---|---|
| Interfaz | React 19 + Vite 8 | Compilación rápida, sin configuración de bundler manual |
| Persistencia | Firebase Firestore | Base de datos NoSQL gestionada; capa gratuita cubre el volumen de un estudio académico sin necesidad de infraestructura propia |
| Autenticación | Firebase Authentication (Email/Password) | Restringe la consulta de registros al equipo investigador; el registro de nuevos formularios permanece sin restricción para el trabajador que responde |
| Despliegue | Netlify, con integración continua desde GitHub | Cada `push` a `main` dispara build y publicación automática |

## Arquitectura de acceso a datos

La aplicación separa dos operaciones sobre la colección `perfiles_sociodemograficos`:

- **Creación, lectura, actualización y borrado**: restringidos a usuarios autenticados (`request.auth != null`).
- Las reglas auditables están versionadas en `MATTKAM PSD App/firestore.rules` y deben desplegarse y probarse en el proyecto Firebase antes de usar datos reales.

Esta asimetría evita exponer datos sensibles (síntomas musculoesqueléticos, antecedentes, información sociodemográfica) mientras mantiene el formulario de captura accesible en campo.

## Instalación

[El bloque técnico se conserva únicamente en el repositorio privado.]

Complete `.env.local` con la configuración web del proyecto Firebase autorizado. El archivo real no se versiona; `.env.example` documenta únicamente los nombres de las variables requeridas.

## Despliegue

Configurado para build automático en Netlify:

[El bloque técnico se conserva únicamente en el repositorio privado.]

## Consideraciones de tratamiento de datos

Los datos recolectados constituyen información sensible bajo la Ley 1581 de 2012 (Colombia) y están sujetos a los principios de la Resolución 8430 de 1993 para investigación en salud. Este repositorio contiene únicamente el código fuente de la aplicación; no incluye registros de participantes.

## Estado para publicación

El repositorio sigue en revisión. Consulte la revisión de publicación (referencia del proyecto original) y las advertencias de seguridad (referencia del proyecto original) antes de desplegarlo o usar datos reales.

## Capturas de interfaz

Vistas de referencia del estado de revisión; no implican que la app esté desplegada en producción.

[Captura omitida en esta copia documental.]

