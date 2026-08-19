---
name: test-plan
description: Permite crear casos de pruebas para proyectos web, con foco en diferentes dispositivos, accesibilidad a11y y wgag 2.2.
---

# Generador de Componentes React (Atomic Design)

## 1. Reglas Estrictas y Gotchas
* **Exportaciones:** Nunca uses `export default`. Usa siempre exportaciones nombradas (`export const ComponentName`).
* **Tipado:** Usa `interface` para las props, extendiendo siempre de los tipos nativos de HTML (ej. `React.ButtonHTMLAttributes<HTMLButtonElement>`).
* **Inyección de Dependencias:** Los Átomos y Moléculas NO deben tener llamadas a bases de datos ni estado global (Redux/Zustand); solo reciben datos por props.

## 2. Flujo de Trabajo Obligatorio (Checklist)
Sigue estos pasos en orden para cada componente:
- [ ] **Paso 1: Leer ejemplos.** Llama a la herramienta de lectura de archivos para leer `references/few-shot-examples.md` y aprender el estilo exacto esperado.
- [ ] **Paso 2: Generar Código.** Escribe el componente React y sus tipos de TypeScript.
- [ ] **Paso 3: Validar Arquitectura.** Revisa tus importaciones. Un Átomo no puede importar una Molécula. Si lo hace, corrige el código antes de mostrarlo.

## 3. Instrucciones de Ejecución
No comiences a programar a ciegas. [**Lee primero el archivo de referencia**](../references/few-shot-examples.md) para entender cómo el usuario espera que se aplique el Few-Shot prompting.
- **Importante:** No asumas nada sobre el diseño o la funcionalidad del componente. Si no tienes suficiente información, haz preguntas al usuario para aclarar.
- **Ejemplo de Pregunta:** "¿Este componente es un Átomo, Molécula, Organismo, Plantilla o Página? ¿Puedes describir su función y qué props debería recibir?"
