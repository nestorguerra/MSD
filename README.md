# 🐷 PRRSV · Calculadora de Impacto Económico

Calculadora web del impacto económico de un brote de PRRSV en granjas porcinas españolas.

**🔗 Demo en vivo:** `https://TU-USUARIO.github.io/prrsv-calculator/`

---

## 📱 Características

- Diseño **mobile-first**, estética iOS/Apple
- **3 niveles de severidad** basados en evidencia científica:
  - 🟡 Leve — PRRSV-1 clásico
  - 🟠 Moderado — Cepa virulenta
  - 🔴 Severo — **Cepa Rosalía** (parámetros clínicos reales del paper)
- Inputs: nº de cerdas (50–10.000) y semanas de brote (1–52)
- **Desglose en 7 categorías** de coste con barras animadas
- Distribución visual del coste (stacked bar)
- Parámetros base del sector porcino español 2025–2026
- Sin dependencias externas — **100% HTML/CSS/JS**

## 🧬 Base científica

> Sánchez-Carvajal et al., *The Veterinary Journal* 317 (2026) 106647  
> *"Immunopathogenesis of lung lesions induced by the highly virulent Rosalía strain of PRRSV-1 circulating in Spain since 2020"*

Parámetros clínicos incorporados del paper:
- Mortalidad **>20%** en cepa Rosalía
- **57% de animales** con PNP (neumonía proliferativa-necrotizante) a 10 dpi
- Deplección de macrófagos **CD163⁺**
- Activación endotelial severa (vWF)
- Reducción de **ganancia media diaria** (GMD)
- Mayor susceptibilidad a infecciones secundarias (PRDC)

## 🚀 Despliegue en GitHub Pages

### Opción A — Subida manual (más fácil)

1. Crea un repositorio en GitHub (p.ej. `prrsv-calculator`)
2. Sube `index.html` y `.nojekyll`
3. Ve a **Settings → Pages**
4. En *Source* selecciona `Deploy from a branch` → `main` → `/ (root)`
5. Guarda. En ~1 minuto estará en vivo en:  
   `https://TU-USUARIO.github.io/prrsv-calculator/`

### Opción B — Git por terminal

```bash
git clone https://github.com/TU-USUARIO/prrsv-calculator.git
cd prrsv-calculator

# Copia los archivos del repo
cp /ruta/a/index.html .
cp /ruta/a/.nojekyll .

git add .
git commit -m "feat: PRRSV economic impact calculator v1.0"
git push origin main
```

Luego activa GitHub Pages en Settings → Pages.

### Opción C — GitHub CLI

```bash
gh repo create prrsv-calculator --public
git init && git add . && git commit -m "init"
git remote add origin https://github.com/TU-USUARIO/prrsv-calculator.git
git push -u origin main
gh api repos/TU-USUARIO/prrsv-calculator/pages -X POST -f source[branch]=main -f source[path]=/
```

## 📁 Estructura del repositorio

```
prrsv-calculator/
├── index.html        ← App completa (standalone, sin dependencias)
├── .nojekyll         ← Evita que GitHub procese el HTML con Jekyll
└── README.md         ← Este archivo
```

## ⚙️ Parámetros económicos de referencia

| Parámetro | Valor |
|---|---|
| Partos / cerda / año | 2,35 |
| Lechones nacidos vivos / camada | 13,2 |
| Valor lechón al destete | €40 |
| Precio cerdo sacrificio | €165 |
| Coste reposición cerda | €750 |
| Vet. base / cerda / año | €55 |
| Pienso cebo / día / animal | €1,10 |
| Días medios de engorde | 150 |

*Fuentes: MAPA, Eurocarne, sector porcino español 2025–2026*

## 📋 Categorías de coste calculadas

1. **Mortalidad de reproductoras** — bajas × coste reposición
2. **Mortalidad de lechones** — incremento sobre mortalidad basal
3. **Pérdidas reproductivas** — abortos + reducción de camada
4. **Menor ganancia de peso** — días extra de engorde + pienso + menor valor venta
5. **Costes veterinarios** — multiplicador sobre coste base
6. **Infecciones secundarias** — PRDC por susceptibilidad aumentada
7. **Reposición de reproductoras** — prima de reposición urgente

## ⚠️ Aviso legal

Esta calculadora es orientativa y no sustituye el asesoramiento veterinario profesional.  
Contacta con tu veterinario para una evaluación personalizada de tu explotación.

---

*Desarrollado con base en evidencia científica · España 2026*
