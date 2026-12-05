# Laboratorio TDD: Carrito de compras

**Estudiante:** DARWIN STEVEN DIAZ VALENCIA
**Repositorio:** https://github.com/Darwin11NJR/Laboratorio_TDD

Carrito de compras desarrollado con TDD (Rojo → Verde → Refactor) usando JavaScript y node:test.

## Resultado final
- 17 pruebas del taller en verde, 0 fallos
- Reto adicional A (resumen) resuelto: 18 pruebas en verde

## Cómo ejecutar
    npm test

## Preguntas de reflexión

1. **¿En qué momento las pruebas te avisaron de que rompiste algo que ya funcionaba?**
   Al modificar el método `agregar()` en las iteraciones 3 y 4, las pruebas anteriores se volvieron a ejecutar y confirmaron que no se rompió nada. Lo mismo ocurrió al refactorizar con `baseGravable()`.

2. **¿Cómo cambió tu forma de pensar el problema al escribir la prueba primero?**
   Obliga a definir qué debe hacer el código antes de programarlo. Se avanza en pasos pequeños y se escribe solo lo necesario.

3. **Si mañana el IVA cambia al 16 %, ¿cuántas líneas tendrías que tocar y cómo sabrías que todo sigue bien?**
   Una sola línea: `const IVA = 0.19;` pasaría a `0.16`. Las pruebas que calculan el IVA fallarían y mostrarían qué valores esperados hay que actualizar; al corregirlos, todo vuelve a verde.

4. **¿Qué parte del carrito te costaría más probar si no la hubieras diseñado con TDD?**
   El cálculo del IVA sobre el valor con descuento, porque depende de varios métodos a la vez y sería más difícil aislar el error.