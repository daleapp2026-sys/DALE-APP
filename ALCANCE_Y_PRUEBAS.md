# Alcance y control de calidad

## Implementado en la demostración
- Base del consumidor y comercio 2.0; datos ficticios y árbol de rubros heredados.
- Panel administrativo de escritorio y móvil: gestiones, contenidos, planes, permisos por módulo, auditoría local, finanzas, tareas, CRM, documentación, comunicaciones, reglas, territorio y otros accesos.
- Solicitudes de planes, verificación y activación por administración; bonificación manual. Publicaciones individuales de empleo, eventos y alquileres con solicitud pendiente.
- Cupos aprobados: 12 / 63 / 110, ruleta 0 / 5 / 10, precio mensual $0 / $7.900 / $12.900. Empleo individual y alquiler $4.900 / 30 días; eventos $4.900 / evento.
- Formularios ampliados, cupos disponibles, fotos locales, vinculación de promociones, calendario, cobertura, anuncios, reclamos, alertas simples y contacto identificado.

## Verificado en Chromium
- Arranque de la página y navegación de los módulos administrativos.
- Solicitud de Crecé por comercio de prueba; alta manual por administración con referencia y verificación; cambio de plan.
- Creación de anuncio y visualización en perfil comercial e Inicio del consumidor.
- Registro de reclamo, recepción por Administración y cambio a Resuelto.
- Sin errores JavaScript en dichos recorridos. No constituye una auditoría exhaustiva.

## Pendientes y límites
- Backend, persistencia, multiusuario real, login y permisos de servidor, historial de auditoría inmutable, cifrado, backups automáticos, pruebas de restauración, infraestructura y mapas reales.
- La demo usa un comercio editable principal; el resto de comercios son registros ficticios de catálogo. La gestión institucional registra decisiones, pero no crea aún una cuenta institucional completa con herramientas personalizadas.
- Formularios configurables: se registran definiciones; falta generar dinámicamente los campos en todos los rubros.
- Cobertura y sucursales son campos locales y ejemplos territoriales, no un padrón provincial completo ni múltiples puntos geográficos reales.
- Variantes y datos de medida se capturan de forma simplificada; comparador normalizado por unidad, carga masiva Excel, imágenes optimizadas, QR, programación avanzada, canjes con vencimiento y alertas segmentadas requieren completar y probar.
- Comunicación externa y WhatsApp: mensajes preparados/simulados; no se transmiten. Notificaciones internas y alertas básicas de coincidencia; límites, segmentación y programación completa pendientes.
- Los módulos contables, documentales, CRM, incidentes y tareas son demostrativos. No emiten facturas fiscales ni conciliaciones reales. Exportaciones nuevas en JSON; PDF/Excel, reportes avanzados y presupuesto formal pendientes.
- Las reglas temporales se prueban mediante el simulador de fecha, no con un motor de trabajos en servidor.
- Faltan pruebas exhaustivas de todos los circuitos, accesibilidad y revisión jurídica de ruleta, privacidad y comercio.
- Futuro: asistente IA y venta de espacios publicitarios dentro de DALE.
