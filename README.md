# 🕵️‍♂️ ClickOnInformationDanger - Demostración Educativa de Huella Digital

¡Bienvenido/a al repositorio más revelador de GitHub! 🌐 Este proyecto demuestra cómo los sitios web pueden recopilar información de tu dispositivo **¡en tiempo real!** con propósitos educativos.

[![Open Source](https://badges.frapsoft.com/os/v2/open-source.svg?v=103)](https://opensource.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-yellow.svg)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-Valid-orange.svg)](https://validator.w3.org/)

<div align="center">
  <img src="https://media.giphy.com/media/ibolLe3mOqHE3PQTtk/giphy.gif" width="350" alt="Cifrado de datos">
</div>

## 🔍 ¿Qué es esto?

Una página web interactiva que demuestra las **técnicas de fingerprinting** y recopilación de datos que los sitios web pueden utilizar para identificar y rastrear dispositivos. Este proyecto tiene fines **exclusivamente educativos** para crear conciencia sobre la privacidad digital.

### 🎯 Objetivos del Proyecto:
- 🎓 **Educación en ciberseguridad** y privacidad digital
- 🛡️ **Concienciación** sobre la información que compartimos involuntariamente
- 🧪 **Demostración práctica** de técnicas de fingerprinting
- 🔍 **Investigación** sobre capacidades de detección del navegador

## 🚀 Características Principales

### 📊 Información Básica
- ✅ **Sistema Operativo** detallado (Windows, macOS, Linux, Android, iOS)
- 🌐 **Navegador** y versión específica
- 📱 **Tipo de dispositivo** (móvil, tablet, desktop)
- 🖥️ **Resolución de pantalla** completa y visible
- 🌍 **Idiomas** configurados en el navegador
- 🕐 **Zona horaria** del dispositivo
- 🍪 **Estado de cookies**

### 🌐 Información de Red
- 🔍 **Dirección IP pública**
- 📍 **Geolocalización** aproximada y precisa (con permisos)
- 📡 **Proveedor de Internet (ISP)**
- 📶 **Información de conexión** (velocidad, latencia)

### 🔧 Detalles Técnicos Avanzados
- 🖥️ **Arquitectura de CPU** (32/64-bit)
- ⚡ **Número de núcleos** del procesador
- 💾 **Información de memoria** disponible
- 🎮 **GPU/WebGL Renderer** detectado
- 🔋 **Estado de batería** (nivel, carga)
- 👆 **Puntos táctiles** disponibles
- 📱 **Información de dispositivo móvil**

### 🛡️ Características de Seguridad
- ⚠️ **Advertencias educativas** integradas
- 🔒 **Protección anti-inspección** (con mensajes humorísticos)
- 📱 **Diseño responsive** para todos los dispositivos
- ⏱️ **Carga asíncrona** de información
- 🔄 **Múltiples servicios de respaldo** para APIs

## 🖼️ Demostración en Vivo
**🌐 [Ver Demo](https://clickoninformationdanger.netlify.app)**

> ⚠️ **Nota**: La demo está hospedada en Netlify y es completamente segura para usar con fines educativos.

## 🛠️ Tecnologías Utilizadas

- **HTML5** - Estructura semántica moderna
- **CSS3** - Estilos responsive con animaciones
- **JavaScript ES6+** - Vanilla JavaScript (sin frameworks)
- **Web APIs**:
  - Geolocation API
  - Battery Status API
  - Network Information API
  - User Agent Client Hints
  - WebGL API
  - Performance API

### 🔌 APIs Externas
- **[ipapi.co](https://ipapi.co/)** - Información de IP y geolocalización
- **[ipgeolocation.io](https://ipgeolocation.io/)** - Servicio de respaldo
- **[ipify.org](https://api.ipify.org/)** - Detección de IP alternativa

## 📥 Instalación y Uso

### 🔽 Descarga
```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/datos-al-dar-click.git

# Navegar al directorio
cd datos-al-dar-click
```

### 🚀 Ejecución Local

#### Opción 1: Servidor Web Simple
```bash
# Con Python 3
python -m http.server 8000

# Con Node.js (si tienes npx instalado)
npx http-server

# Con PHP
php -S localhost:8000
```

#### Opción 2: Abrir Directamente
- Simplemente abre `index.html` en tu navegador favorito
- **Nota**: Algunas APIs pueden requerir HTTPS para funcionar completamente

### 🔗 Acceso
Navega a `http://localhost:8000` en tu navegador

## 📱 Compatibilidad

### ✅ Navegadores Soportados
- **Chrome/Chromium** 60+ (Recomendado)
- **Firefox** 55+
- **Safari** 11+
- **Edge** 79+
- **Opera** 47+
- **Samsung Internet** 8+
- **UC Browser** (Funcionalidad limitada)

### 📱 Dispositivos Compatibles
- 💻 **Desktop/Laptop** (Windows, macOS, Linux)
- 📱 **Smartphones** (Android, iOS)
- 📟 **Tablets** (Android, iPad)
- 💻 **Chromebooks**

### ⚠️ Limitaciones por Navegador
| Característica | Chrome | Firefox | Safari | Edge |
|---|---|---|---|---|
| Información básica | ✅ | ✅ | ✅ | ✅ |
| Geolocalización | ✅ | ✅ | ✅ | ✅ |
| Battery API | ❌* | ✅ | ❌ | ❌ |
| Network Info | ✅ | ❌ | ❌ | ✅ |
| Device Memory | ✅ | ❌ | ❌ | ✅ |
| WebGL Info | ✅ | ✅ | ✅ | ✅ |

*_Removido por razones de privacidad en versiones recientes_

## 🔒 Privacidad y Seguridad

### 🛡️ Compromisos de Privacidad
- ✅ **No almacenamos** ningún dato personal
- ✅ **No enviamos** información a servidores externos (excepto APIs públicas para IP)
- ✅ **No usamos** cookies de seguimiento
- ✅ **Código abierto** y auditable
- ✅ **Solo fines educativos**

### 🔐 Medidas de Seguridad Implementadas
- **Validación de entrada** para prevenir inyecciones
- **Timeouts** en todas las llamadas a APIs
- **Manejo de errores** robusto
- **Fallbacks** para APIs no disponibles
- **Protección anti-inspección** (educativa, no maliciosa)

### ⚠️ Advertencias Importantes
> **🚨 USO EDUCATIVO ÚNICAMENTE**  
> Este proyecto está diseñado para fines educativos y de concienciación sobre privacidad. No debe utilizarse para:
> - Rastreo no autorizado de usuarios
> - Recopilación de datos sin consentimiento
> - Actividades maliciosas o ilegales
> - Violación de la privacidad de terceros

## 🤝 Contribuciones

¡Las contribuciones son bienvenidas! 🎉

### 📋 Cómo Contribuir
1. **Fork** el repositorio
2. **Crea** una rama para tu característica (`git checkout -b feature/nueva-caracteristica`)
3. **Commit** tus cambios (`git commit -m 'Agregar nueva característica'`)
4. **Push** a la rama (`git push origin feature/nueva-caracteristica`)
5. **Abre** un Pull Request

### 🐛 Reportar Bugs
- Usa las [Issues de GitHub](https://github.com/tu-usuario/datos-al-dar-click/issues)
- Incluye información del navegador y dispositivo
- Describe los pasos para reproducir el problema

### 💡 Sugerir Características
- Abre una Issue con la etiqueta `enhancement`
- Explica el caso de uso educativo
- Considera las implicaciones de privacidad

## 📚 Recursos Educativos

### 🔗 Enlaces Útiles sobre Fingerprinting
- [EFF: Cover Your Tracks](https://coveryourtracks.eff.org/)
- [Mozilla: Firefox Privacy](https://www.mozilla.org/privacy/firefox/)
- [OWASP: Browser Security](https://owasp.org/www-community/controls/Browser_Security)
- [Privacy International](https://privacyinternational.org/)

### 📖 Conceptos Clave
- **Fingerprinting**: Técnica para identificar dispositivos únicamente
- **Canvas Fingerprinting**: Identificación basada en renderizado gráfico
- **Audio Fingerprinting**: Identificación basada en procesamiento de audio
- **WebRTC Leak**: Exposición de IP real a través de WebRTC

## 📄 Licencia

Este proyecto está bajo la Licencia MIT - ver el archivo [LICENSE](LICENSE) para más detalles.

```
MIT License

Copyright (c) 2024 ClickOnInformationDanger

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

## 🙏 Agradecimientos

- 🌐 **Comunidad de desarrolladores** por las APIs públicas gratuitas
- 🔒 **EFF y organizaciones de privacidad** por la educación continua
- 🧠 **Investigadores de seguridad** que documentan estas técnicas
- 👥 **Contribuidores** que ayudan a mejorar el proyecto

---

<div align="center">
  <h3>⚠️ Recuerda: Con gran poder viene gran responsabilidad ⚠️</h3>
  <p>Usa este conocimiento para protegerte y educar a otros, no para dañar.</p>
  
  **🔗 [Ver Demo](https://clickoninformationdanger.netlify.app) | 📊 [Reportar Bug](https://github.com/tu-usuario/datos-al-dar-click/issues) | 💡 [Sugerir Mejora](https://github.com/tu-usuario/datos-al-dar-click/issues/new)**
</div>

---

<div align="center">
  <sub>Hecho con ❤️ para la educación en ciberseguridad</sub>
</div>
