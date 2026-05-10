# SuperTienda 2026 - Aplicación de Escritorio

Plataforma mayorista integrada para gestión de catálogo, carrito de compras, sistema de cobros WhatsApp y portal de pagos.

## 🚀 Cómo ejecutar

### Opción 1: Script automático (Recomendado)
1. Haz doble clic en `start.bat`
2. El script verificará e instalará dependencias automáticamente
3. La aplicación se abrirá automáticamente

### Opción 2: Manual
1. Asegúrate de tener Node.js instalado (versión 16+)
2. Abre una terminal en esta carpeta
3. Ejecuta: `npm install`
4. Ejecuta: `npm start`

## 📋 Requisitos del sistema
- Windows 10/11
- Node.js 16 o superior
- 4GB RAM mínimo
- 500MB espacio en disco

## ✨ Características
- 🛒 Catálogo de productos mayorista
- 🛍️ Carrito de compras inteligente
- 💰 Sistema de cobros WhatsApp integrado
- 💳 Portal de pagos múltiples (Zelle, PayPal, cripto, efectivo)
- 📱 Interfaz responsive para desktop
- 🔄 Sincronización offline/online
- 📊 Dashboard administrativo
- 🌐 PWA compatible

## 🏗️ Arquitectura
- **Frontend**: React 18 con hooks
- **Desktop**: Electron para cross-platform
- **Estilos**: CSS-in-JS con variables CSS
- **Estado**: React useState/useEffect
- **Almacenamiento**: localStorage + IndexedDB
- **APIs**: WhatsApp API, ExchangeRate-API

## 📁 Estructura del proyecto
```
SuperTienda2026-Electron/
├── index.html          # Aplicación React completa
├── main.js            # Proceso principal de Electron
├── package.json       # Configuración de Electron
├── start.bat          # Script de inicio automático
└── README.md          # Este archivo
```

## 🔧 Desarrollo
Para desarrollo, puedes modificar `index.html` directamente o separar los componentes React en archivos separados.

## 📞 Soporte
Para soporte técnico o preguntas sobre la plataforma, contacta al desarrollador.

---
**SuperTienda 2026** © 2026 - Plataforma Mayorista Valencia, Venezuela
