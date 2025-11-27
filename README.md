# 🌌 Cosm3no1de WiFi Tool: El Scanner de Red Definitivo

![Banner Placeholder: Aquí puedes añadir un logo o captura de pantalla de la app]

Una herramienta potente, desarrollada en **Flutter**, diseñada para auditar, escanear y analizar redes WiFi locales de manera rápida y eficiente. Con Cosm3no1de, obtén una visión profunda de tu red y los dispositivos conectados a ella.

---

## ✨ Características Principales

Cosm3no1de combina varias utilidades de red en una sola aplicación móvil:

### 1. 🔍 Escaneo de Red Local (Network Discovery)

Detecta todos los dispositivos activos en tu red actual de manera inteligente.

* **Identificación Rápida:** Escanea el rango de IP local para encontrar hosts rápidamente.
* **Detalles del Dispositivo:** Muestra la **dirección IP**, la **dirección MAC** y, cuando sea posible, el nombre del fabricante o *hostname* de cada dispositivo.
* **Estado en Tiempo Real:** Indica si un host está **Activo** o **Inactivo** mediante la técnica de ping.

### 2. 📡 Información Detallada de la Conexión WiFi

Obtén todos los detalles técnicos de la red a la que estás conectado.

* **Detalles del Router:** Visualiza la IP del gateway (puerta de enlace), la máscara de subred y la dirección DNS.
* **Información del Dispositivo:** Muestra tu dirección IP local y dirección MAC del dispositivo.
* **Estado de la Conexión:** Monitorea la intensidad de la señal (RSSI) en tiempo real.

### 3. 🚪 Escaneo de Puertos (Port Scanning)

Una funcionalidad crítica para seguridad y diagnóstico.

* **Escaneo TCP:** Permite al usuario escanear los puertos TCP comunes o un rango de puertos específico en cualquier host dentro de la red.
* **Identificación de Servicios:** Ayuda a determinar qué servicios están activos y escuchando en los dispositivos escaneados (por ejemplo, si el puerto 80/HTTP o 443/HTTPS están abiertos).

### 4. 🏓 Herramientas de Diagnóstico

Utilidades esenciales para probar la conectividad y latencia.

* **Ping Test:** Ejecuta pruebas de latencia (ping) a cualquier IP dentro o fuera de la red (útil para diagnosticar la latencia de internet o la red local).
* **Traceroute (opcional):** (Si lo incluiste) Muestra la ruta y los saltos que toma un paquete para llegar a un destino.

---

## ⚙️ Requisitos

* Dispositivo Android (compatible con la versión mínima de Android que hayas configurado).
* Permiso de **Ubicación** activado (requerido por Android para obtener información de WiFi y escanear redes locales, aunque la aplicación no use el GPS).

---

## 🚀 Instalación y Uso

### A. Descarga Directa (APK)

1.  Descarga el archivo APK de la última versión desde la sección [Releases](LINK_A_LA_SECCION_RELEASES_DE_GITHUB).
2.  Habilita la opción "Instalar aplicaciones de fuentes desconocidas" en tu dispositivo Android.
3.  Instala el APK y lanza la aplicación.

### B. Compilación desde el Código Fuente

Si eres desarrollador, puedes clonar y construir el proyecto:

1.  Asegúrate de tener **Flutter** SDK instalado y configurado.
2.  Clona el repositorio:
    ```bash
    git clone [TU_REPO_URL]
    cd scanner_red
    ```
3.  Obtén las dependencias:
    ```bash
    flutter pub get
    ```
4.  Construye la APK de lanzamiento:
    ```bash
    flutter build apk --release
    ```
5.  El archivo APK se encontrará en `build/app/outputs/flutter-apk/app-release.apk`.

---

## 🤝 Contribuciones

¡Tu ayuda es bienvenida! Si encuentras un *bug* o tienes una idea para una nueva característica, por favor:

1.  Haz un *fork* del repositorio.
2.  Crea una nueva rama (`git checkout -b feature/AmazingFeature`).
3.  Haz tus cambios y *commit* (`git commit -m 'Add some AmazingFeature'`).
4.  Empuja la rama (`git push origin feature/AmazingFeature`).
5.  Abre un *Pull Request*.

---

## 📄 Licencia

Este proyecto está bajo la Licencia [Nombre de tu Licencia, ej: MIT] - ver el archivo [LICENSE.md](LICENSE.md) para más detalles.

---

**Desarrollado con ❤️ por Cosm3No1de**
