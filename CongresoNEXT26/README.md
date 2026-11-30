<div align="center">

<img src="assets/img/logo.png" alt="2.º NEXT UTXJ · Congreso Internacional 2026" width="300">

# 🎓 Mi NEXT 2026

### Línea de tiempo interactiva del **2.º Congreso Internacional NEXT UTXJ 2026**

*Conferencias, talleres y asistencia: todo mi recorrido en un solo lugar.*

<br>

<a href="https://fariasdgs.github.io/Practicas_Integradora_230389/CongresoNEXT26/">
  <img src="https://img.shields.io/badge/%E2%9C%A8%20ENTRAR%20AL%20RECORRIDO%20%E2%86%92-ff4d6a?style=for-the-badge&labelColor=1c1216" alt="Entrar al recorrido" height="52">
</a>

<br><br>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222?style=flat-square&logo=github&logoColor=white)
![Sin dependencias](https://img.shields.io/badge/dependencias-0-3be3a4?style=flat-square)

</div>

---

## 👀 Qué es

Una página web de un solo archivo que reúne mi paso por el congreso **NEXT UTXJ 2026** (del 23 al 27 de noviembre de 2026), organizado por la Universidad Tecnológica de Xicotepec de Juárez. Cada conferencia y taller aparece como un nodo en una línea de tiempo, con su horario, ponente, sede y estado de asistencia.

## ✨ Características

| | |
|---|---|
| 🕒 **Línea de tiempo animada** | Los eventos aparecen al hacer scroll, agrupados por día. |
| 📊 **Resumen de asistencia** | Anillo de porcentaje, contadores y gráfica de eventos por día. |
| 🔎 **Filtros y búsqueda** | Por asistidos, no registrados, talleres, o por ponente y tema. |
| 🌗 **Modo claro y oscuro** | Se adapta a la configuración de tu sistema. |
| 📱 **Responsivo** | Diseñado para verse bien en celular y en escritorio. |
| ⚡ **Ligero** | HTML, CSS y JavaScript puros, sin librerías ni proceso de compilación. |

## 🧱 Estructura

```
CongresoNEXT26/
├── index.html          # La página completa: estilos, datos y lógica
├── assets/img/         # Logo del congreso
├── assets/ponentes/    # Fotos de los ponentes (nombre = clave en el mapa FOTO)
└── README.md
```

## 🚀 Uso local

No requiere instalación. Clona el repositorio y abre el archivo:

```bash
git clone https://github.com/fariasdgs/Practicas_Integradora_230389.git
cd Practicas_Integradora_230389/CongresoNEXT26
open index.html        # macOS · en Linux: xdg-open · en Windows: start
```

## ✏️ Actualizar los eventos

Los eventos viven en el arreglo `E` dentro de la etiqueta `<script>` de [`index.html`](index.html). Cada uno es una línea:

```js
{d:"2026-11-23", h:"10:00", t:"c", s:"ok", n:"Tema", p:"Ponente", l:"Lugar"}
```

| Campo | Significado |
|---|---|
| `d` | Fecha en formato `AAAA-MM-DD` |
| `h` | Hora `HH:MM` |
| `t` | `c` conferencia · `t` taller |
| `s` | `ok` asistí · `no` no registrada |
| `n` / `p` / `l` | Tema / ponente / lugar |

## 🌐 Publicación

El sitio se publica con **GitHub Pages** desde la rama `main` del repositorio `Practicas_Integradora_230389` (*Settings → Pages → Deploy from branch*). Este proyecto vive en la carpeta `CongresoNEXT26/`.

---

<div align="center">

**Al Farias Leyva** · Ingeniería en Desarrollo y Gestión de Software · UTXJ

<sub>Hecho con ☕ y mucho scroll.</sub>

</div>
