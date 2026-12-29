# Bscent

Landing page / vitrine digital da **Bscent**, marca de fragrâncias: apresentação dos produtos, benefícios, depoimentos, FAQ e modal de compra.

## Stack

- **React + TypeScript**
- **Vite** (build e dev server)
- **TanStack Router** (rotas)
- **Tailwind CSS** + componentes **shadcn/ui** (Radix)
- **React Hook Form + Zod** (formulários e validação)

## Estrutura

```text
src/components/bscent/  Seções da página (Header, FAQ, BuyModal etc.)
src/components/ui/      Componentes de UI reutilizáveis
src/routes/             Rotas da aplicação
public/                 Assets públicos
assets/                 Identidade visual da marca
```

## Como rodar localmente

Pré-requisito: Node.js 18+.

```bash
npm install
npm run dev     # http://localhost:5173
```

Build de produção:

```bash
npm run build
npm run preview
```

## Autor

Anthony Biffi — https://anthonybiffi.dev.br
