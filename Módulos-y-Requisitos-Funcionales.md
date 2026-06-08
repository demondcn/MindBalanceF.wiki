## Módulos e Implementación del MVP

MindBalance ha sido desarrollado para cubrir todos los requisitos indispensables (Mínimo Producto Viable - MVP) definidos para el seguimiento del bienestar estudiantil. A continuación se presentan los módulos funcionales construidos y su respectiva matriz de trazabilidad de requisitos.

---

## Módulos Principales del Sistema

### 1. Módulo de Autenticación
* **Registro de usuario**: Permite ingresar un nombre para mostrar, correo institucional (`@ibero.edu.co`) y contraseña.
* **Inicio de sesión**: Flujo seguro con autenticación basada en JWT que expira en 7 días.
* **Recuperación de contraseña**: Envío simulado de tokens para restablecer el acceso a la cuenta.

### 2. Módulo de Autoevaluación Emocional (Check-in)
* **Ingreso diario**: Escala visual interactiva de 1 a 5 con opción de agregar notas cualitativas.
* **Recomendaciones automáticas**: Sugerencias personalizadas basadas en el nivel emocional reportado.
* **Alertas preventivas**: Alertas visibles en el Dashboard ante un patrón recurrente de bajo puntaje emocional.

### 3. Módulo de Gestión y Monitoreo de Hábitos
* **Configuración personalizada**: Creación de hábitos indicando título, frecuencia, señal desencadenante (`cue`) y color.
* **Registro rápido**: Completado/desmarcado interactivo directo desde el Dashboard o la sección de Hábitos.

### 4. Módulo Analítico e Historial
* **Métricas en tiempo real**: Panel superior que despliega promedios de humor, rachas de hábitos activos y estado de recordatorios.
* **Gráficos analíticos**: Tendencia emocional (últimos 7 días) y gráfico de cumplimiento de hábitos construido con Chart.js.
* **Edición y eliminación**: Permite corregir o eliminar entradas pasadas de hábitos y registros de humor.

---

## Cobertura de Requisitos Funcionales (Matriz de Trazabilidad)

La siguiente tabla resume la localización y estado de implementación de cada Requisito Funcional (RF):

| Código | Requisito Funcional | Componente de Implementación | Estado |
| :---: | :--- | :--- | :---: |
| **RF01** | Registro de usuario | `frontend/src/App.tsx` (Vista Autenticación) + `Backend/src/routes/authRoutes.js` | ✅ Listo |
| **RF02** | Inicio de sesión | `frontend/src/App.tsx` (Vista Autenticación) + `Backend/src/routes/authRoutes.js` | ✅ Listo |
| **RF03** | Recuperación de contraseña | `frontend/src/App.tsx` + `Backend/src/routes/authRoutes.js` | ✅ Listo |
| **RF04** | Registro emocional diario | `frontend/src/App.tsx` (Dashboard Check-in) + `Backend/src/routes/emotionLogRoutes.js` | ✅ Listo |
| **RF05** | Gestión de micro-hábitos | `frontend/src/App.tsx` (Vista Hábitos) + `Backend/src/routes/habitRoutes.js` | ✅ Listo |
| **RF06** | Seguimiento de hábitos | `frontend/src/App.tsx` (Dashboard) + `Backend/src/routes/habitLogRoutes.js` | ✅ Listo |
| **RF07** | Dashboard analítico | `frontend/src/App.tsx` (Gráficos Chart.js) + `Backend/src/routes/dashboardRoutes.js` | ✅ Listo |
| **RF08** | Recomendaciones personalizadas | `frontend/src/App.tsx` + `Backend/src/routes/recommendationRoutes.js` | ✅ Listo |
| **RF09** | Alertas de riesgo emocional | `frontend/src/lib/insights.ts` + `Backend/src/services/profileService.js` | ✅ Listo |
| **RF10** | Acceso a canales de bienestar | `frontend/src/App.tsx` (Vista de Canales de Bienestar) | ✅ Listo |
| **RF11** | Edición de perfil | `frontend/src/App.tsx` (Vista Perfil) + `Backend/src/routes/profileRoutes.js` | ✅ Listo |
| **RF12** | Configuración de recordatorios | `frontend/src/App.tsx` (Vista Perfil) + `Backend/src/routes/profileRoutes.js` | ✅ Listo |
| **RF13** | Historial emocional | `frontend/src/App.tsx` (Vista Historial) + `Backend/src/routes/emotionLogRoutes.js` | ✅ Listo |
| **RF14** | Edición de registros | `frontend/src/App.tsx` (Historial/Hábitos) + Endpoints de tipo `PUT`/`DELETE` | ✅ Listo |