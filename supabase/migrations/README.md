# Migraciones (Supabase CLI y SQL Editor)

Las migraciones numeradas en esta carpeta definen todo el esquema, almacenamiento, seguridad RLS y datos iniciales del proyecto:

- `001_initial_schema.sql` – Esquema base (`profiles`, `categories`, `products`, `product_images`, `orders`, `order_items`, `site_settings`), triggers, RLS y datos semilla.
- `002_storage_bucket_products.sql` – Bucket público `products` y políticas de Storage para administradores.
- `003_orders_customer_fields_and_admin_delete.sql` – Campos de cliente/retiro en `orders` y permiso de borrado para admin.
- `004_orders_public_insert_policies.sql` – Política histórica de inserción pública en pedidos.
- `005_orders_lockdown_insert_policies.sql` – Bloqueo de inserción directa en `orders`/`order_items` (solo backend `service_role`).
- `006_security_hardening.sql` – Protección contra auto-escalación de `role` en `profiles` y separación de políticas admin.
- `007_rls_performance_and_rpc_lockdown.sql` – Optimización `(select auth.uid())` en RLS y revocación RPC pública de `handle_new_user()`.
- `008_table_grants_and_privileges.sql` – Permisos `GRANT` por rol (`anon`, `authenticated`, `service_role`) en schema `public`.

También está disponible `../setup-completo.sql` como script consolidado para ejecutar manualmente en el SQL Editor en instalaciones nuevas.

## Aplicar nuevas migraciones

Con Supabase CLI conectado:

```bash
npx supabase db push --remote=<project-ref>
```

Puedes usar `_plantilla.sql` como referencia al escribir futuras migraciones (`009_*.sql`, etc.).
