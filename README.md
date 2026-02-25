# Neo Planner Shop 📒

Tienda web para crear agendas y planificadores personalizados.

## Concepto

El cliente entra, diseña su agenda ideal, previsualiza el PDF completo y genera un pedido.

### Flujo

1. **Landing** → Bienvenida + botón "Generar Agenda Personalizada"
2. **Editor** → Personalizar tapa, contratapa, texto, hojas
3. **Previewer** → Ver PDF completo (sin descarga)
4. **Pedido** → Generar orden por email o pagar para recibir PDF

## Características

- **Tapa personalizada**: Diseño, texto, colores
- **Contratapa**: Igual que la tapa
- **Hojas**: 30-80 hojas, múltiples templates
- **Templates**: Calendario, notas, listas, etc.
- **Preview seguro**: Sin posibilidad de descarga
- **Pedido por email**: Se envía orden a dirección configurada

## Stack técnico (100% gratuito y open source)

- **Frontend**: Next.js / React
- **PDF**: pdf-lib (generación), react-pdf (preview)
- **Email**: Nodemailer + Gmail SMTP (gratis)
- **Hosting**: Vercel (gratis) o Cloudflare Pages
- **Pagos**: Mercado Pago (Argentina) - solo en v1.0

## Estado

🚧 En planificación (Prioridad 3)

---

Ver [ROADMAP.md](./ROADMAP.md) para el MVP.
