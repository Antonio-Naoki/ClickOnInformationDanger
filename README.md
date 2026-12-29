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

La interfaz presenta **28 tarjetas de información**: 18 datos básicos y de red, y 10 detalles técnicos que se cargan al expandir la sección avanzada.

### 🎨 Interfaz y Experiencia
- 🌙 **Diseño oscuro** con degradados morados y acentos turquesa, rosa y lavanda
- 🛡️ **Panel visual de huella digital** con escudo e indicadores de detección
- 📱 **Diseño responsive** con dos columnas en escritorio y una en móvil
- ⚡ **Carga técnica bajo demanda**, una sola vez y en paralelo
- 🔄 **Actualización automática** de pantalla, orientación, hora y estado de red

### 📊 Información Básica
- ✅ **Sistema operativo** detallado, incluyendo Windows 10/11, macOS, Linux, Android, iOS e iPadOS
- 🌐 **Navegador y versión completa** mediante User-Agent Client Hints cuando está disponible
- 📱 **Tipo, plataforma y modelo del dispositivo**, según la información expuesta por el navegador
- 🖥️ **Resolución y área visible**, densidad de píxeles, orientación y profundidad de color
- 🌍 **Idiomas** configurados en el navegador
- 🕐 **Zona horaria con desplazamiento UTC** y fecha/hora local actualizada
- 🍪 **Estado de cookies**

### 🌐 Información de Red
- 🔍 **Dirección IP pública**
- 📍 **Ubicación aproximada por IP** y ubicación precisa independiente, solicitada al abrir los detalles técnicos
- 📡 **Proveedor de Internet (ISP)**
- 📶 **Calidad estimada de conexión**, descarga, latencia y ahorro de datos
- 🟢 **Estado en línea/sin conexión** actualizado en tiempo real
- 🔄 **Tres servicios de respaldo** que complementan respuestas parciales y aplican tiempos máximos de espera

### 🔧 Detalles Técnicos Avanzados
- 🖥️ **Arquitectura y bits de CPU**
- ⚡ **Número de núcleos lógicos**
- 💾 **Memoria aproximada del dispositivo** o memoria JavaScript, según disponibilidad
- 🎮 **GPU/WebGL Renderer y proveedor gráfico**
- 🔋 **Estado de batería** con actualizaciones de nivel y carga
- 👆 **Puntos táctiles simultáneos**
- 💽 **Uso y cuota estimada de almacenamiento del sitio**
- 📌 **Coordenadas precisas y margen de error**, únicamente con permiso del usuario

### 🛡️ Seguridad y Manejo de Errores
- ⚠️ **Advertencias educativas** integradas
- 🔒 **Protección anti-inspección** con mensajes humorísticos
- ⏱️ **Timeouts** en las solicitudes externas
- 🧩 **Fallbacks parciales y totales** para evitar campos cargando indefinidamente
- 🔎 **Identificación clara** de APIs o datos no disponibles en cada navegador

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
  - User-Agent Client Hints
  - WebGL API
  - Performance API
  - Storage Manager API
  - Screen Orientation API
  - Navigator Online/Offline Events

### 🔌 APIs Externas
- **[ipapi.co](https://ipapi.co/)** - Fuente principal de IP, ubicación aproximada e ISP
- **[ipwho.is](https://ipwho.is/)** - Respaldo para completar IP, ubicación o proveedor
- **[ipify.org](https://api.ipify.org/)** - Respaldo adicional para la dirección IP

## 📥 Instalación y Uso

### 🔽 Descarga
```bash
# Clonar el repositorio
git clone https://github.com/Antonio-Naoki/ClickOnInformationDanger.git

# Navegar al directorio
cd ClickOnInformationDanger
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
- **Chrome/Chromium y Edge** en versiones actuales, con acceso a la mayoría de las APIs
- **Firefox y Safari** en versiones actuales, con disponibilidad variable para batería, red y Client Hints
- **Opera y Samsung Internet** en versiones actuales

La página muestra un mensaje descriptivo cuando una API no está disponible. La ubicación precisa requiere permiso del usuario y puede requerir un contexto seguro HTTPS.

### 📱 Dispositivos Compatibles
- 💻 **Desktop/Laptop** (Windows, macOS, Linux)
- 📱 **Smartphones** (Android, iOS)
- 📟 **Tablets** (Android, iPad)
- 💻 **Chromebooks**

### ⚠️ Limitaciones por Navegador
| Característica | Chrome | Firefox | Safari | Edge |
|---|---|---|---|---|
| Información básica | ✅ | ✅ | ✅ | ✅ |
| Geolocalización con permiso | ✅ | ✅ | ✅ | ✅ |
| Battery Status API | ✅ | ❌ | ❌ | ✅ |
| Network Information API | ✅ | ❌ | ❌ | ✅ |
| Device Memory API | ✅ | ❌ | ❌ | ✅ |
| User-Agent Client Hints | ✅ | ❌ | ❌ | ✅ |
| WebGL Info | ✅ | ✅ | ✅ | ✅ |
| Storage Manager API | ✅ | ✅ | ✅ | ✅ |

## 🔒 Privacidad y Seguridad

### 🛡️ Compromisos de Privacidad
- ✅ **No almacenamos** ningún dato personal
- ✅ **No enviamos** información a servidores externos (excepto APIs públicas para IP)
- ✅ **No usamos** cookies de seguimiento
- ✅ **Código abierto** y auditable
- ✅ **Solo fines educativos**

### 🔐 Medidas de Seguridad Implementadas
- **Inserción de valores con `textContent`** para evitar interpretar contenido externo como HTML
- **Timeouts de 4,5 segundos** en cada servicio de IP y de 10 segundos en geolocalización
- **Manejo de errores** para APIs ausentes, permisos denegados y respuestas incompletas
- **Fallbacks** que conservan los datos válidos y completan los campos pendientes
- **Protección anti-inspección** educativa, con mensajes humorísticos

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
- Usa las [Issues de GitHub](https://github.com/Antonio-Naoki/ClickOnInformationDanger/issues)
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
  
  **🔗 [Ver Demo](https://clickoninformationdanger.netlify.app) | 📊 [Reportar Bug](https://github.com/Antonio-Naoki/ClickOnInformationDanger/issues) | 💡 [Sugerir Mejora](https://github.com/Antonio-Naoki/ClickOnInformationDanger/issues/new)**
</div>

---

<div align="center">
  <sub>Hecho con ❤️ para la educación en ciberseguridad</sub>
</div>
