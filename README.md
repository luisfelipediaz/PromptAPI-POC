# Prompt API - Ejemplo Simple

Este es un ejemplo simple de cómo usar la Prompt API de Chrome para interactuar con Gemini Nano directamente en el navegador.

## Requisitos

- **Chrome 138+** (actualmente en fase de prueba)
- **Espacio en disco**: Al menos 22 GB libres
- **Hardware**:
  - GPU con >4 GB VRAM, o
  - CPU con 16 GB RAM y 4+ núcleos
- **Sistema operativo**: Windows 10/11, macOS 13+, Linux o ChromeOS (Chromebook Plus)
- **Conexión a internet**: Sin límite de datos (para la primera descarga del modelo)

## Configuración

1. Descarga Chrome Canary o Chrome Dev (versión 138+)
2. Habilita la flag de la API:
   - Ve a `chrome://flags/#optimization-guide-on-device-model`
   - Establece la flag a "Enabled"
   - Reinicia Chrome

3. Abre el archivo `index.html` en el navegador

## Características del Ejemplo

Este ejemplo demuestra:

- ✅ Verificación de disponibilidad del modelo
- ✅ Creación de sesión con configuración personalizada
- ✅ Envío de prompts simples
- ✅ Streaming de respuestas largas
- ✅ Reinicio de sesión
- ✅ Interfaz de usuario interactiva

## Cómo usar

1. Abre el archivo `index.html` en Chrome
2. Espera a que el modelo esté disponible (puede requerir descarga en la primera vez)
3. Escribe tu pregunta o instrucción en el área de texto
4. Haz clic en "Enviar Prompt" para obtener una respuesta directa, o "Enviar con Streaming" para ver la respuesta generarse en tiempo real
5. Usa "Reiniciar Sesión" para empezar una nueva conversación

## Ejemplos de Prompts

- "Escríbeme un poema corto sobre la inteligencia artificial"
- "Explica qué es la Prompt API en términos simples"
- "Dame 5 ideas creativas para una aplicación web"
- "Traduce 'Hello, how are you?' al español"
- "Crea un pequeño script en JavaScript que sume dos números"

## API Básica

```javascript
// Verificar disponibilidad
const availability = await LanguageModel.availability();

// Crear sesión
const session = await LanguageModel.create({
    temperature: 0.8,
    topK: 3
});

// Enviar prompt
const result = await session.prompt('Tu pregunta aquí');

// Streaming
const stream = session.promptStreaming('Tu pregunta aquí');
for await (const chunk of stream) {
    console.log(chunk);
}

// Limpiar
session.destroy();
```

## Recursos

- [Documentación oficial](https://developer.chrome.com/docs/ai/prompt-api)
- [Chrome AI Dev Preview](https://developer.chrome.com/docs/ai/built-in)

## Notas

- La Prompt API está actualmente en fase de prueba (Origin Trial)
- El modelo Gemini Nano se ejecuta completamente en el dispositivo
- No se envían datos a servidores externos
- La primera descarga del modelo puede tomar varios minutos
