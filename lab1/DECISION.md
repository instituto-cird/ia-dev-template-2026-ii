# Lab 1 · Decisión

Modelos usados, los que trae el kit: `liquid/lfm-3-1.7b:free` (nube-chico) y
`nvidia/nemotron-3-ultra-550b-a55b:free` (nube-grande). La cascada se armó con las
corridas guardadas (`--desde-resultados`), sin volver a llamar a los modelos.

## 1. Tabla de resultados

| Configuración | Aciertos | Inválidas | Tokens | Segundos | Costo estimado (USD) |
|---|---|---|---|---|---|
| cascada-armada | 20/20 | 0 | 17907 | 94.4 | 0.0 |
| nube-chico | 19/20 | 1 | 15287 | 60.0 | 0.0 |
| nube-grande | 20/20 | 0 | 5940 | 69.8 | 0.0 |

El costo es 0 porque los dos modelos son gratuitos. Para comparar el gasto se usan los tokens.

## 2. Gráfico

![Aciertos contra gasto](resultados/grafico.svg)

Sí hay una configuración mejor y con menos gasto que otra: `nube-grande` acertó 20/20 con
5.940 tokens, contra 19/20 y 15.287 tokens de `nube-chico`. La cascada también llegó a 20/20,
pero es la que más tokens usó (17.907) y la más lenta (94,4 s), porque escaló 7 de 20 reclamos
y en esos casos se pagan las dos llamadas. `nube-chico` solo gana en tiempo total: 60,0 s contra 69,8 s.

## 3. Casos importantes

- **Reclamo R07** (devolución aceptada, sin crédito desde hace tres semanas): es el único en el que
  la categoría no coincidió. `nube-chico` dio una respuesta inválida con confianza baja;
  `nube-grande` respondió `reembolso_pendiente` con confianza alta. Tenía razón el grande: el comercio
  ya aceptó la devolución y falta el dinero. La cascada lo corrigió porque el chequeo detectó la
  respuesta inválida.
- **Reclamo R04** (límite diario para pagar con QR): los dos respondieron `consulta`, que es correcto,
  pero no coincidieron en la confianza: baja el chico, alta el grande. Tenía razón el grande, porque es
  una pregunta directa y sin ambigüedad. La cascada escaló sin necesidad: el resultado no cambió y se
  sumaron 224 tokens.

De los 7 reclamos escalados (R04, R07, R16, R17, R18, R19 y R20), solo en R07 cambió el resultado.

## 4. Regla de ruteo de modelos

| Tarea | Modelo o configuración | Por qué se elige | Riesgo y privacidad | Cuándo escalar |
|---|---|---|---|---|
| Clasificar reclamos en las cinco categorías | `nube-grande` | 20/20 con 5.940 tokens; el chico usó 2,6 veces más tokens y dejó 1 respuesta inválida | El texto sale a un proveedor externo: solo datos ficticios; con datos reales, quitar antes nombres, tarjetas y cuentas y revisar la política de datos | A una persona, si la respuesta es inválida o la confianza es baja (R17 y R20 en esta corrida) |
| Reclamos que mencionan cargos no reconocidos o pedido de claves | `nube-grande` y revisión humana | 4/4 en `sospecha_fraude`, pero son muy pocos casos para automatizar la decisión | Un fraude mal clasificado demora el bloqueo de la cuenta; no reenviar claves ni números de tarjeta | Siempre a una persona |
| Volumen alto con modelos pagos | `cascada`, solo si el precio lo justifica | 20/20, pero ahorró 3.320 tokens del grande a cambio de 15.287 del chico | El mismo texto puede llegar a dos proveedores | Al grande, si la respuesta es inválida o la confianza es baja |

Con estos números, la cascada conviene solo si el token del modelo chico cuesta menos de
aproximadamente un quinto del token del grande (3.320 / 15.287 ≈ 0,22, sin distinguir entrada de salida).

**Límite de la medición:** son 20 reclamos y una sola corrida por modelo. Una diferencia de 19 a 20
aciertos no demuestra que un modelo sea mejor en general.

## 5. Lo que el chequeo no verifica

En estas corridas **no hubo respuestas equivocadas con confianza alta**. El único fallo, R07, fue una
respuesta inválida con confianza baja, y el chequeo la detectó. `nube-chico` declaró confianza alta en
13 reclamos y acertó los 13; `nube-grande`, en 18, y acertó los 18.

Eso no vuelve confiable al chequeo. Solo mira el formato y la confianza que declara el propio modelo:
un error con confianza alta pasaría sin que nadie lo note. También escaló de más: 6 de las 7 veces el
chico ya había acertado.

Un chequeo mejor combinaría dos controles que no dependen de lo que el modelo dice de sí mismo:

1. **Reglas sobre el texto.** Si el reclamo dice «dos veces» o «no reconozco» y la categoría no es
   `cobro_duplicado` o `sospecha_fraude`, se escala.
2. **Muestra revisada por una persona.** Etiquetar a mano una parte de las respuestas con confianza
   alta y medir cuántas están mal. Ese porcentaje es el dato que hoy falta.
