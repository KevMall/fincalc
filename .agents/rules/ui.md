# UI Standards

## Component rules

- Use **shadcn/ui** components for all UI.
- **Do not create custom components.** Compose existing shadcn primitives instead.
- Do not copy, fork, or restyle shadcn primitives into local variants. Extend them with supported props and `className`.
- Do not introduce another UI library or hand-roll a replacement for an available shadcn component.

## Adding components

1. Check what is already installed in `components/ui/`.
2. If no suitable component is installed, search the shadcn registry (https://ui.shadcn.com) for one.
3. Install it with:

   ```bash
   npx shadcn@latest add <component>
   ```

4. If shadcn is not initialized in this app yet, run `npx shadcn@latest init` first.

Keep generated components in `components/ui/`. If the registry has no suitable component, ask before creating custom UI.
