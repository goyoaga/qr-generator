<div align="center">

# ⚡ QR Generator

**Genera códigos QR gratuitos a partir de tus enlaces.**

[![Abrir aplicación](https://img.shields.io/badge/ABRIR%20APLICACI%C3%93N-0CC0DF?style=for-the-badge)](https://goyoaga.github.io/qr-generator/)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-Inv%C3%ADtame%20un%20caf%C3%A9-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/arielgoyoaga)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=222222)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![QRious](https://img.shields.io/badge/QRious-4.0.2-6366F1?style=for-the-badge)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-24292F?style=for-the-badge&logo=github&logoColor=white)
[![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-2EA44F?style=for-the-badge)](LICENSE)

`⚡ Generación instantánea` · `🖼️ Exportación PNG` · `🆓 Gratis`

</div>

---

## ✨ ¿Qué es QR Generator?

Una herramienta web sencilla para convertir enlaces en códigos QR descargables, sin registro, backend ni API remota de generación.

**[Abrir QR Generator](https://goyoaga.github.io/qr-generator/)**

## ⚙️ Funcionalidades

| Función | Descripción |
| :--- | :--- |
| Generación instantánea | El QR se actualiza al cambiar el enlace o el tamaño. |
| Resolución | Ajustable de 128 a 512 px, en pasos de 64 px; valor inicial de 256 px. |
| Corrección de errores | Nivel H, configurado en QRious. |
| Vista previa | Código QR dibujado en un canvas. |
| Descarga | Exportación PNG con nombre de archivo basado en la fecha de generación. |

## 🚀 Cómo utilizarla

1. Abre la [aplicación web](https://goyoaga.github.io/qr-generator/).
2. Escribe o pega la URL completa que deseas codificar.
3. Ajusta la resolución con el control deslizante.
4. Pulsa **Descargar QR (PNG)**.
5. Comprueba el QR con un lector antes de utilizarlo en un documento, cartel o impresión.

## 🔒 Privacidad y tecnología

El código QR se genera en el navegador mediante QRious 4.0.2 y Canvas. No existe un backend propio ni una API remota encargada de generar los códigos.

La aplicación usa React 18, ReactDOM, Babel Standalone, Tailwind CSS y Lucide mediante CDN. Por ello, necesita conexión para cargar las dependencias y no se garantiza su funcionamiento sin internet.

> [!NOTE]
> Los QR contienen directamente el texto introducido, no un enlace dinámico administrado por la herramienta. La aplicación no verifica que la URL de destino esté disponible. Comprueba siempre el resultado, especialmente antes de imprimirlo.

## 🧰 Ejecutarlo en local

```bash
git clone https://github.com/goyoaga/qr-generator.git
cd qr-generator
python -m http.server 8080
```

Abre [http://localhost:8080](http://localhost:8080) en tu navegador. No es necesario instalar paquetes ni ejecutar un proceso de compilación; se requiere acceso a los CDN.

## 📦 Estructura del repositorio

```text
qr-generator/
├── index.html          # Interfaz y lógica de generación
├── .github/
│   └── FUNDING.yml    # Apoyo mediante Ko-fi
├── .gitignore
├── README.md
└── LICENSE
```

Aplicación estática preparada para GitHub Pages.

## 🤝 Sugerencias y mejoras

Comunica errores o propuestas a través de las [issues del repositorio](https://github.com/goyoaga/qr-generator/issues).

## 📄 Licencia

[MIT](LICENSE). Se permite usar, modificar y distribuir el código, incluso comercialmente, conservando el aviso de copyright y licencia.

---

<div align="center">

[by bytehive lab](https://bytehive.pro) · [Apoya el proyecto en Ko-fi](https://ko-fi.com/arielgoyoaga)

</div>
