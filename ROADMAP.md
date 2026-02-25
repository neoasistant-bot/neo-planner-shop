# Roadmap — Neo Planner Shop

> **Prioridad 3** de 3 proyectos. Todo gratis y open source.

---

## 📋 MVP — Tienda Funcional (sin pagos)

Objetivo: cliente puede diseñar agenda, previsualizar y generar pedido por email.

### Épica 1: Landing Page
| ID | Historia | Criterios de aceptación |
|----|----------|------------------------|
| MVP-01 | Como visitante, quiero ver una landing atractiva | Hero, descripción del producto, CTA claro |
| MVP-02 | Como visitante, quiero hacer clic en "Crear mi Agenda" | Redirige al editor |

### Épica 2: Editor de Agenda
| ID | Historia | Criterios de aceptación |
|----|----------|------------------------|
| MVP-03 | Como cliente, quiero elegir un diseño de tapa | Galería de diseños predefinidos |
| MVP-04 | Como cliente, quiero agregar texto a la tapa | Input de texto + preview en tiempo real |
| MVP-05 | Como cliente, quiero elegir un diseño de contratapa | Mismo sistema que tapa |
| MVP-06 | Como cliente, quiero agregar texto a la contratapa | Input + preview |
| MVP-07 | Como cliente, quiero elegir la cantidad de hojas (30-80) | Slider o input numérico con validación |
| MVP-08 | Como cliente, quiero elegir tipos de hojas/templates | Checklist: calendario, notas, listas, etc. |
| MVP-09 | Como cliente, quiero distribuir mis hojas entre templates | Ej: 20 calendario + 30 notas + 30 listas = 80 |
| MVP-10 | Como cliente, quiero ver un resumen de mi configuración | Panel lateral con selecciones actuales |

### Épica 3: Templates de Hojas
| ID | Historia | Criterios de aceptación |
|----|----------|------------------------|
| MVP-11 | Como sistema, necesito templates PDF de hojas | Mínimo 4 tipos: calendario mensual, semanal, notas, listas |
| MVP-12 | Como cliente, quiero ver preview de cada template | Thumbnail al seleccionar |

### Épica 4: Generación de PDF
| ID | Historia | Criterios de aceptación |
|----|----------|------------------------|
| MVP-13 | Como sistema, necesito generar PDF con tapa + hojas + contratapa | pdf-lib combina todo en un solo archivo |
| MVP-14 | Como sistema, necesito insertar texto personalizado en tapas | Texto renderizado sobre diseño base |
| MVP-15 | Como sistema, necesito repetir templates según cantidad elegida | Si cliente pide 30 notas, insertar 30 páginas |

### Épica 5: Previewer
| ID | Historia | Criterios de aceptación |
|----|----------|------------------------|
| MVP-16 | Como cliente, quiero ver preview del PDF completo | Visor embebido, página por página |
| MVP-17 | Como cliente, NO puedo descargar el PDF desde el preview | Sin botón de descarga, PDF no expuesto |
| MVP-18 | Como cliente, quiero navegar entre páginas del preview | Flechas o thumbnails |
| MVP-19 | Como cliente, quiero volver al editor para modificar | Botón "Editar" que conserva selecciones |

### Épica 6: Generación de Pedido
| ID | Historia | Criterios de aceptación |
|----|----------|------------------------|
| MVP-20 | Como cliente, quiero ingresar mis datos de contacto | Nombre, email, teléfono (opcional) |
| MVP-21 | Como cliente, quiero generar una orden/pedido | Botón "Solicitar Agenda" |
| MVP-22 | Como sistema, necesito enviar email con orden | A dirección configurada (ej: pedidos@...) |
| MVP-23 | Como sistema, el email debe incluir resumen + PDF adjunto | Para que el vendedor vea qué se pidió |
| MVP-24 | Como cliente, quiero ver confirmación de pedido enviado | Mensaje de éxito + número de orden |

### Tareas técnicas MVP
| ID | Tarea | Descripción |
|----|-------|-------------|
| TECH-01 | Setup Next.js + TypeScript + Tailwind | Estructura base del proyecto |
| TECH-02 | Crear componentes de UI reutilizables | Botones, cards, inputs, etc. |
| TECH-03 | Integrar pdf-lib para generación | Funciones de combinación de PDFs |
| TECH-04 | Integrar react-pdf para preview | Visor embebido sin descarga |
| TECH-05 | Crear templates PDF base | Diseños de tapas + hojas |
| TECH-06 | Configurar Nodemailer + Gmail SMTP | Envío de emails gratuito |
| TECH-07 | Deploy en Vercel | Hosting gratuito |

---

## 🚀 v1.0 — Con Pagos

Agregar sistema de cobro para que cliente pague y reciba PDF.

### Épica 7: Sistema de Pagos
| ID | Historia | Criterios de aceptación |
|----|----------|------------------------|
| V1-01 | Como cliente, quiero ver el precio de mi agenda | Calculado según cantidad de hojas |
| V1-02 | Como cliente, quiero pagar con Mercado Pago | Integración checkout |
| V1-03 | Como sistema, debo verificar pago exitoso | Webhook de MP |
| V1-04 | Como cliente, quiero recibir el PDF por email tras pagar | Automático post-pago |
| V1-05 | Como cliente, quiero descargar el PDF desde la web tras pagar | Link temporal de descarga |

### Épica 8: Mejoras UX
| ID | Historia | Criterios de aceptación |
|----|----------|------------------------|
| V1-06 | Como cliente, quiero guardar mi diseño para continuar después | LocalStorage o link único |
| V1-07 | Como cliente, quiero subir mi propia imagen para la tapa | Upload de imagen |
| V1-08 | Como cliente, quiero elegir colores personalizados | Color picker para texto/fondo |

### Tareas técnicas v1.0
| ID | Tarea | Descripción |
|----|-------|-------------|
| TECH-08 | Integrar Mercado Pago SDK | Checkout + webhooks |
| TECH-09 | Implementar storage temporal de PDFs | Para descarga post-pago |
| TECH-10 | Agregar analytics básicos | Visitas, conversiones |

---

## Templates de hojas (MVP)

| Template | Descripción |
|----------|-------------|
| Calendario mensual | Vista de mes completo |
| Calendario semanal | Una semana por página |
| Notas | Líneas horizontales |
| Notas punteadas | Puntos en grilla |
| Lista de tareas | Checkboxes |
| En blanco | Página vacía |

---

## Stack completo (todo gratis)

| Componente | Tecnología | Costo |
|------------|------------|-------|
| Frontend | Next.js + React | Gratis |
| Styling | Tailwind CSS | Gratis |
| PDF Gen | pdf-lib | Gratis (MIT) |
| PDF View | react-pdf | Gratis (MIT) |
| Email | Nodemailer + Gmail | Gratis (500/día) |
| Hosting | Vercel | Gratis (hobby) |
| Pagos | Mercado Pago | Comisión por venta |
| Imágenes | Cloudinary | Gratis (25GB) |

---

## Prioridad de desarrollo

Este es el **proyecto 3 de 3**:
1. 🎮 Runner (Godot)
2. 🚗 Neo Car Assistant (Android)
3. 📒 **Neo Planner Shop** (Web) ← este

Se trabaja cuando los otros estén en pausa o completados.
