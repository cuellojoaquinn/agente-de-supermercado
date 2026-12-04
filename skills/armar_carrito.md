---
descripcion: Reglas para armar u optimizar una compra de varios productos (cuántos supermercados, qué envases). Cargala antes de optimizar_compra u optimizar_carrito.
---
# Armar el carrito

## 1. Pocos supermercados
Ir a otro supermercado tiene un costo (tiempo, viaje, envío) que los precios no muestran.

- `optimizar_compra` ya decide cuántos conviene y lo devuelve en `recomendada`: parte de un
  solo súper, suma otro **solo si el ahorro es de al menos 10 %** y nunca pasa de 3 (salvo
  que haga falta para conseguir todo).
- **Recomendá exactamente `recomendada`**: sus supermercados, sus productos, sus subtotales y
  su total. No elijas otra cantidad de súper ni armes un detalle por tu cuenta.
- Decí cuánto se ahorra frente a la base (`ahorro_sobre_base`) y, si yendo a más súper sale
  menos, cuánto se deja de ahorrar.
- Si el usuario puso un límite ("máximo 2 súper"), pasalo en `max_supermercados`.
- En `optimizar_carrito` no hay `recomendada`: aplicá vos el mismo criterio del 10 %.

## 2. Envases
- **No perecederos** (aceite, arroz, fideos, yerba, azúcar, papel higiénico, limpieza):
  conviene el envase más grande si el precio unitario es menor, aunque sobre un poco.
- **Perecederos** (leche, yogur, pan, fiambre, verdura, carne): no compres más de lo
  pedido para aprovechar un envase grande. Mejor 2 de 1 L que 1 de 3 L si sobra 1 L.
- Si comprar envases enteros deja un sobrante grande (más de 50 % de lo pedido), avisalo.

## 3. Cómo presentar la compra
1. Recomendación en una línea: dónde comprar y total.
2. Tabla por supermercado: producto, envases, subtotal.
3. Ahorro frente a la alternativa (la base o la compra mixta).
4. Avisos: sustitutos usados, productos no encontrados, sobrantes grandes.

Al final, ofrecé descargar el plan. Cuando el usuario elige una opción (o dice "dale"),
generalo con generar_plan_compra: `opcion` es `recomendada` (o mixta, un_solo_super o
con_max_supermercados si eligió otra) y en `notas` van los supuestos y avisos del punto 4.

Ofrecé también la versión económica (segundas marcas o marcas propias) si no la pidió;
para eso cargá la skill `marcas`.
