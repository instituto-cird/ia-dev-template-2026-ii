# Feature Specification: Partial refunds

**Feature Branch**: `lab1/comparar-modelos`

**Created**: 2026-12-01

**Status**: Draft

**Input**: User description: "reembolsos parciales. Los reembolsos parciales deben poder reembolsar una parte del monto total, solo hasta el monto total de la compra".

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Issue a partial refund (Priority: P1)

Como persona encargada de atender una compra, quiero devolver solo una parte del importe pagado para resolver una solicitud sin reembolsar la compra completa.

**Why this priority**: Permite atender solicitudes de devolución parcial y satisface el objetivo central de la funcionalidad.

**Independent Test**: Con una compra válida y sin reembolsos previos, solicitar un importe positivo menor que el total; comprobar que se acepta ese importe y que el saldo reembolsable se reduce por la misma cantidad.

**Acceptance Scenarios**:

1. **Given** una compra completada de 100 unidades monetarias y ningún reembolso previo, **When** la persona solicita un reembolso de 35, **Then** se acepta un reembolso de 35 y quedan 65 reembolsables.
2. **Given** una compra completada con saldo reembolsable, **When** la persona solicita exactamente ese saldo, **Then** se acepta y el saldo reembolsable queda en cero.

### User Story 2 - Prevent invalid or excessive refunds (Priority: P1)

Como persona encargada de atender una compra, quiero recibir una explicación clara cuando un reembolso no es válido o supera el saldo restante, para corregir la solicitud sin alterar el importe ya reembolsado.

**Why this priority**: Evitar reembolsos inválidos y pagos superiores al total protege tanto a la persona compradora como a LegacyPay.

**Independent Test**: Probar importes mal formados, cero, negativos, superiores al saldo restante y una secuencia de varios reembolsos; comprobar que las solicitudes rechazadas no crean reembolsos ni reducen el saldo disponible.

**Acceptance Scenarios**:

1. **Given** una compra completada de 100 y un reembolso confirmado de 60, **When** se solicita un reembolso de 41, **Then** se rechaza indicando que solo quedan 40 reembolsables y el saldo permanece en 40.
2. **Given** una compra completada con saldo reembolsable, **When** se solicita un importe ausente, mal formado, cero, negativo o con precisión no admitida, **Then** se rechaza con un motivo comprensible y no se registra ningún reembolso.
3. **Given** una compra completada de 100, **When** se confirman reembolsos parciales de 30 y 70, **Then** el total reembolsado es 100; una solicitud posterior de cualquier importe positivo se rechaza.
4. **Given** una compra con saldo reembolsable de 40 y varias solicitudes concurrentes, **When** se procesan solicitudes cuyo total combinado supera 40, **Then** el total confirmado no supera 40 y cualquier solicitud que excedería el saldo se rechaza.
5. **Given** una solicitud de reembolso cuyo procesamiento no puede confirmarse, **When** se informa el resultado, **Then** no se presenta como completada y el saldo solo refleja reembolsos confirmados.

### Edge Cases

- Un importe con formato no monetario, con precisión mayor que la admitida para la compra, ausente, cero o negativo se rechaza sin modificar el total reembolsado ni el saldo restante.
- Un importe superior al saldo reembolsable se rechaza; no se reduce automáticamente al saldo disponible.
- El importe exacto del saldo restante se permite; una solicitud posterior con importe positivo se rechaza.
- Varios reembolsos parciales aceptados, incluidos los solicitados de forma concurrente, nunca pueden hacer que el total confirmado exceda el total de la compra.
- Si no se puede confirmar el procesamiento de una solicitud, no se presenta al usuario como un reembolso completado; el saldo disponible solo refleja reembolsos confirmados.
- Los mensajes de rechazo no incluyen credenciales, números de tarjeta ni otros datos sensibles.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: El sistema MUST permitir solicitar un reembolso por un importe menor que el total de una compra completada que aún tenga saldo reembolsable.
- **FR-002**: Todo importe solicitado MUST ser un importe monetario válido, positivo y expresado en la misma moneda y con la precisión admitida por la compra original; no se realizan conversiones de moneda.
- **FR-003**: El sistema MUST aceptar un reembolso cuyo importe sea menor o igual al saldo reembolsable vigente de la compra y MUST actualizar el saldo por el importe confirmado.
- **FR-004**: El importe acumulado de todos los reembolsos confirmados de una compra MUST ser menor o igual al total original de esa compra.
- **FR-005**: Si el importe solicitado excede el saldo reembolsable, el sistema MUST rechazarlo, informar el saldo disponible y dejar sin cambios los reembolsos confirmados y el saldo.
- **FR-006**: El sistema MUST rechazar importes ausentes, mal formados, cero, negativos o con precisión no admitida; el rechazo MUST dejar sin cambios los reembolsos confirmados y el saldo reembolsable.
- **FR-007**: El sistema MUST permitir que una secuencia de reembolsos parciales agote exactamente el total de la compra, y MUST rechazar nuevos importes positivos cuando el saldo reembolsable sea cero.
- **FR-008**: Si una solicitud no puede confirmarse, el sistema MUST informar que no se completó o confirmó y MUST notificar como completados únicamente los reembolsos confirmados.
- **FR-009**: La validación del saldo MUST conservar el límite incluso cuando se soliciten varios reembolsos para la misma compra al mismo tiempo.

### Compatibility & Safety *(mandatory)*

- **Existing behavior/contracts**: No existe un contrato de reembolsos identificado en los materiales del repositorio. La capacidad será aditiva: no cambiará el total ni el resultado de las compras existentes. No hay datos de reembolsos existentes que migrar; si se retira la nueva capacidad, el comportamiento de compra existente se mantiene sin cambios.
- **Data and integrations**: Los ejemplos y pruebas MUST usar compras ficticias de LegacyPay y proveedores simulados. El alcance MUST excluir pagos reales, datos reales de titulares de tarjetas y afirmaciones de cumplimiento PCI.
- **Validation and failures**: Se rechazarán de forma explícita los importes inválidos, no positivos y superiores al saldo disponible, sin cambiar el saldo ni registrar un reembolso. Si el procesamiento no está disponible o no puede confirmarse, el resultado no se anunciará como completado. Los errores MUST ser comprensibles y MUST NOT exponer credenciales, números de tarjeta, CVV ni otros valores sensibles.
- **Verification**: Los escenarios de aceptación MUST poder verificarse de forma determinista con datos ficticios y proveedores simulados, incluyendo importes parciales, saldo exacto, reembolsos acumulados y cada clase de entrada inválida.

### Key Entities *(include if feature involves data)*

- **Compra**: Compra completada con un total original, moneda y precisión monetaria; sirve como límite para los reembolsos.
- **Reembolso**: Importe positivo confirmado asociado a una compra; forma parte del total reembolsado acumulado.
- **Saldo reembolsable**: Diferencia entre el total original de la compra y la suma de sus reembolsos confirmados.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: En el 100% de los escenarios válidos de prueba, una solicitud de importe positivo que no supere el saldo disponible resulta en un reembolso confirmado por exactamente el importe solicitado.
- **SC-002**: En el 100% de las secuencias de prueba, la suma de reembolsos confirmados no supera el total original de la compra, incluso al probar solicitudes concurrentes.
- **SC-003**: El 100% de las solicitudes mal formadas, ausentes, cero, negativas o superiores al saldo restante se rechazan sin alterar el total reembolsado confirmado.
- **SC-004**: Al menos 9 de cada 10 personas participantes en una prueba de uso pueden identificar si una solicitud fue aceptada o rechazada y cuánto saldo queda basándose en el resultado mostrado.

## Assumptions

- Solo se pueden reembolsar compras completadas; las compras pendientes, canceladas o ya no elegibles quedan fuera del alcance.
- Los importes se expresan en la moneda de la compra y respetan la precisión monetaria aceptada para esa compra; no se admiten redondeos implícitos ni conversiones.
- Se permiten varios reembolsos parciales para una compra siempre que el importe acumulado confirmado no exceda el total original.
- El alcance cubre el importe y el resultado del reembolso, no políticas comerciales sobre plazos, motivos, comisiones, contracargos ni integraciones con proveedores reales.
