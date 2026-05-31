# REFLEXIÓN

## ¿Qué hubiera pasado si hubiera escrito el código de CartService completo antes de escribir las pruebas? ¿Qué habría perdido?

Si hubiera escrito toda la clase `CartService` primero y recién después las pruebas,
lo más probable es que las pruebas me habrían salido "a la medida" del código que ya
tenía. O sea, en vez de probar las reglas del negocio, habría terminado probando lo que
mi código ya hacía, aunque estuviera mal. Es fácil engañarse: uno ve todo en verde y
piensa que está bien, cuando en realidad solo confirmé mis propias suposiciones.

También habría perdido la parte más importante del TDD, que es el paso RED. Cuando
escribes la prueba primero y la ves fallar con el error correcto (por ejemplo
`cannot find symbol - method getTotal()`), tienes la certeza de que esa prueba
realmente está midiendo algo. Si nunca la ves fallar, no sabes si pasa porque tu código
funciona o porque la prueba está vacía o mal hecha. En este lab eso se notó claro: en la
regla R3 la prueba pasó directo, pero solo porque el comportamiento ya estaba cubierto
por R2, y eso lo entendí *porque* venía siguiendo el ciclo.

Otra cosa que habría perdido es el diseño. Al escribir la prueba primero me obligué a
pensar cómo quiero usar la clase desde afuera: qué método llamar, qué parámetros recibe,
qué debería devolver o qué excepción lanzar. Eso hizo que `addProduct`, `getTotal`,
`getTotalWithDiscount` y `removeProduct` salieran con nombres y firmas claras, sin código
de más. Si hubiera empezado por la implementación, seguramente habría agregado cosas que
ni se necesitaban, y habría sido más difícil saber qué probar realmente.

Y por último, habría perdido la red de seguridad para refactorizar. Cuando en R6/R7 saqué
los números mágicos (0.10 y 100.0) a constantes, lo pude hacer tranquilo porque tenía las
pruebas que me avisaban al instante si algo se rompía. Sin esas pruebas, cualquier cambio
da miedo porque no sabes si rompiste otra regla.

En resumen: escribir el código primero me habría dado un proyecto que "parece" probado,
pero sin la confianza real que da el ciclo Red → Green → Refactor. El TDD no es solo
escribir tests, es dejar que los tests guíen el código.
