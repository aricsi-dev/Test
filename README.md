# BTL OPS — App de Coordinación Operativa
**v2.1.0 · Producto interno**

## Cómo usar

1. Abre `index.html` en cualquier navegador moderno (Chrome, Firefox, Safari, Edge)
2. Selecciona tu rol en la pantalla de login
3. Navega por el sistema usando la barra lateral

## Vistas disponibles

| Vista | Descripción |
|---|---|
| **Login** | Selección de rol: Coordinador, Supervisor, Activador, Cliente |
| **Dashboard** | Métricas generales, eventos activos, alertas y acciones rápidas |
| **Eventos** | Lista completa de eventos con estado y filtros |
| **Briefings** | Hub de briefings por evento |
| **Equipo** | Gestión del personal con estado de briefing y quiz |
| **Pendientes** | Checklists de pendientes con prioridad y seguimiento |
| **Evento / Briefing** | Estado del equipo, puntajes de quiz, cobertura del briefing |
| **Evento / Live** | Panel en vivo: zonas, KPIs, incidencias, bitácora horaria |
| **Evento / Reporte** | Reporte auto-generado con KPIs, incidencias y aprendizajes |
| **Ajustes** | Configuración de perfil y preferencias |

## Módulos implementados

### Módulo 1 — Briefing Inteligente
- Estado del equipo con semáforo (aprobado / advertencia / reprobado / pendiente)
- Distribución de puntajes del quiz
- Cobertura de briefing por evento
- Envío de recordatorios

### Módulo 2 — Panel de Control en Vivo
- KPI bar en tiempo real (registros, dinámicas, merch, satisfacción, tiempo promedio)
- Mapa de zonas con estado (verde / ámbar / rojo / inactivo)
- Registro de incidencias con formato SARE
- Bitácora horaria estructurada por zona

### Módulo 3 — Reporte Automático
- Reporte ejecutivo auto-generado
- KPIs por zona
- Log de incidencias
- Aprendizajes y recomendaciones
- Exportación a PDF

## Diseño

- **Tema**: Dark mode · Futurista minimalista
- **Paleta**: Near-black + Cyan (#00EAD3) como acento principal
- **Tipografía**: Syne (display) + DM Mono (datos) + Outfit (cuerpo)
- **Layout**: Sidebar colapsable + área de contenido
- **Responsive**: Adaptable a móvil, tablet y desktop

## Notas técnicas

- Sin dependencias externas (solo Google Fonts para tipografía)
- Single Page App con router hash-based
- Datos de demo incluidos (mock data)
- Funciona offline una vez cargado

---
*BTL OPS Platform · Consultoría de Eficiencia Operativa*
