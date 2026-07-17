# front-repartidores-web

App web de repartidores: escaneo de caja, manifiesto del viaje y marcación de entregas, según el [flujo de reparto](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/flujos/reparto.md).

**Estado: en construcción** — repo creado según la nomenclatura de [ADR-0005](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0005-nomenclatura-de-repositorios.md); todavía sin código.

## Contexto

Parte del sistema [BoRR Pizzería](https://github.com/BoRR-Pizzeria). La arquitectura, los flujos de negocio y las decisiones viven en la [documentación de la organización](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/README.md).

- Habla únicamente con su BFF ([bff-repartidores](https://github.com/BoRR-Pizzeria/bff-repartidores)); nunca con Supabase directo ([ADR-0003](https://github.com/BoRR-Pizzeria/.github/blob/main/docs/adr/0003-un-bff-por-aplicacion.md)).
- Plataforma web (mobile-first); una app nativa (`front-repartidores-app`) queda como plataforma futura.
- Stack previsto: Cloudflare Pages (framework por definir).

## Licencia

Uso propio — todos los derechos reservados. Ver [LICENSE](./LICENSE).
