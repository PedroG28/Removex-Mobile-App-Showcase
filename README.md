# Removex — Sistema Móvil de Gestión de Inventario Real-time

### 📱 [Link al Video Demostrativo (YouTube)] | [Link a capturas de pantalla / Diseño en Figma]

> **Nota sobre el código fuente:** Por políticas de privacidad y derechos de propiedad intelectual, el código fuente de este proyecto se mantiene en un repositorio privado. Este repositorio sirve como portafolio visual, técnico y arquitectónico de la aplicación implementada en producción.

---

## 🚀 Descripción del Proyecto
**Removex** es una aplicación móvil nativa diseñada y desarrollada desde cero para automatizar, controlar y optimizar la gestión operativa del almacén de una empresa de sistemas de ventilación subterránea en Lima, Perú. 

El sistema resuelve el problema del desfase de stock y la falta de digitalización en entornos de trabajo pesado, permitiendo al encargado registrar movimientos, auditar mercancía y generar reportes directamente desde la cancha usando su dispositivo móvil.

---

## 🛠️ Stack Tecnológico
*   **Frontend Móvil:** React Native, Expo (SDK moderno).
*   **Backend & Base de Datos:** Supabase (PostgreSQL) con actualización en tiempo real (Realtime subscriptions).
*   **Formatos de Reporte:** Integración para exportación dinámica a Excel y PDF.

---

## ✨ Características Principales & Módulos
*   **Lector QR / Código de Barras Integrado:** Uso de la cámara del dispositivo para escanear productos al instante, optimizando los tiempos de búsqueda y despacho.
*   **Control de Stock en Tiempo Real:** Registro inmediato de entradas y salidas de mercancía con sincronización automática en la base de datos de Supabase.
*   **Alertas de Stock Mínimo:** Sistema visual que notifica cuando un producto está por debajo del inventario crítico.
*   **Módulo de Reportes:** Generación automática de inventarios limpios exportables a formatos PDF y Excel para auditorías directas.

---

## 📐 Arquitectura de Datos (Supabase / PostgreSQL)
El sistema utiliza un modelo relacional optimizado para consistencia y velocidad:
*   `productos`: Información general, códigos QR/barras únicos y alertas de stock.
*   `categorias`: Clasificación del inventario industrial.
*   `movimientos`: Historial detallado de transacciones (entradas/salidas) con auditoría de fecha y usuario.

---

## 📸 Flujo de la Aplicación (Capturas de Pantalla)

### 🔑 1. Acceso y Panel Principal
| Iniciar Sesión | Dashboard General |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/7973a426-90fb-410b-bfe2-defeca78b1a4" width="260" height="532" style="object-fit: contain;" alt="Login"> | <img src="https://github.com/user-attachments/assets/e1834682-55c0-4bc5-a154-4d4a0d3c5845" width="260" height="532" style="object-fit: contain;" alt="Dashboard"> |
| Pantalla de login segura para personal autorizado. | Vista general de stock crítico, alertas del día y últimos movimientos. |

### 📦 2. Control de Inventario y Escáner QR
| Búsqueda de Inventario | Lector QR Integrado |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/5cb3a65d-bd1b-4cb5-8b31-6e75a5f58d91" width="260" height="532" style="object-fit: contain;" alt="Inventario"> | <img src="https://github.com/user-attachments/assets/93a37316-5e74-44dd-95d3-b012cedcf616" width="260" height="532" style="object-fit: contain;" alt="Scanner QR"> |
| Filtros dinámicos por categorías (Consumibles, EPP, etc.) y estados de stock. | Activación de cámara para escanear y localizar productos en segundos. |

### 🔄 3. Operaciones de Stock (Salidas y Reposición)
| Registro de Salida | Reposición de Mercancía |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/946bf835-a7ac-4ff5-8f20-7131b06e5094" width="260" height="532" style="object-fit: contain;" alt="Salida de Stock"> | <img src="https://github.com/user-attachments/assets/b77e6dce-8429-4907-b8cf-4fbaf4c36877" width="260" height="532" style="object-fit: contain;" alt="Reposición de Stock"> |
| Selección de cantidad rápida/manual y asignación del motivo de salida. | Entrada de nuevo stock al inventario con cálculo inmediato del total. |

### 📊 4. Reportes y Analítica
| Exportación de Datos |
|:---:|
| <img src="https://github.com/user-attachments/assets/abc9b7e1-7bfa-455d-a94d-1503aef3b562" width="260" height="528" style="object-fit: contain;" alt="Exportar Reportes"> |
| Dashboards de productos con más salidas y generación de reportes en Excel/PDF listos para descargar o compartir. |

---

## 👨‍💻 Autor
*   **Desarrollador Full-Stack:** Pedro Gaitan Olivares
*   **LinkedIn:** https://www.linkedin.com/in/pedro-gaitan28/
*   **Contacto:** p.gaitanolivares02@gmail.com
