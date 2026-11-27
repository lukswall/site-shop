
<p align="center">
  <img src="./public/logo-horizontal-cruzzz.png" alt="Barbearia Cruzzz" width="420" />
</p>

<h1 align="center">Barbearia Cruzzz</h1>

<p align="center">
  Vitrine digital de produtos para barba, cabelo, corpo e perfumaria, com pedidos enviados diretamente pelo WhatsApp.
</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs" />
  <img alt="React" src="https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white" />
  <img alt="npm" src="https://img.shields.io/badge/npm-package%20manager-CB3837?logo=npm" />
</p>

<p align="center">
  <a href="https://site-shop-alpha.vercel.app/">
    <img src="https://img.shields.io/badge/Acessar%20projeto-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Acessar projeto na Vercel" />
  </a>
</p>

## Sobre o projeto

Este projeto é uma loja-vitrine responsiva criada para a **Barbearia Cruzzz**. O cliente pode explorar o catálogo, filtrar os produtos, montar uma sacola e enviar o pedido completo pelo WhatsApp. A confirmação, o pagamento e a entrega são combinados diretamente com a barbearia.

O catálogo reúne produtos próprios da marca e perfumes importados em uma interface inspirada em barbearias clássicas, com tons de preto, marfim e dourado.

> Projeto demonstrativo para estudo. Os preços são ilustrativos e as marcas citadas pertencem aos seus respectivos titulares.

## Demonstração

O projeto está publicado na Vercel e pode ser acessado pelo link:

🔗 [Acessar Barbearia Cruzzz](https://site-shop-alpha.vercel.app/)

## Funcionalidades

- Catálogo de produtos com categorias de barba, cabelo, corpo e perfumes;
- Filtros com transições animadas;
- Sacola com adição, remoção e alteração de quantidade;
- Cálculo automático do total estimado;
- Geração de mensagem de pedido para o WhatsApp;
- Menu e layout adaptados para desktop, tablet e celular;
- Logo responsiva, favicon próprio e identidade visual da Barbearia Cruzzz;
- Animações com suporte a `prefers-reduced-motion`;
- Metadados básicos para mecanismos de busca e compartilhamento.

## Tecnologias

| Tecnologia | Uso |
| --- | --- |
| [Next.js](https://nextjs.org/) | Framework e App Router |
| [React](https://react.dev/) | Componentes e estado da interface |
| [TypeScript](https://www.typescriptlang.org/) | Tipagem do catálogo e da aplicação |
| [Motion](https://motion.dev/) | Animações e transições |
| [Lucide React](https://lucide.dev/) | Ícones da interface |
| [Oxlint](https://oxc.rs/docs/guide/usage/linter.html) | Análise estática do código |
| [Vercel](https://vercel.com/) | Hospedagem e deploy |
| npm | Dependências e scripts |

## Como executar

### Pré-requisitos

- [Node.js 22 LTS](https://nodejs.org/) recomendado;
- npm, instalado junto com o Node.js.

### Instalação

```bash
git clone https://github.com/lukswall/site-shop.git
cd site-shop
npm install
npm run dev
```

Acesse [http://localhost:3000](http://localhost:3000) no navegador.

No Windows, caso o PowerShell bloqueie o arquivo `npm.ps1`, use os comandos equivalentes com `npm.cmd`:

```powershell
npm.cmd install
npm.cmd run dev
```

## Scripts disponíveis

| Comando | Descrição |
| --- | --- |
| `npm run dev` | Inicia o ambiente de desenvolvimento |
| `npm run build` | Gera a compilação de produção |
| `npm run start` | Executa a versão compilada |
| `npm run lint` | Analisa o código com Oxlint |

## Personalização

### Nome e WhatsApp

Edite o objeto `STORE` em [`app/page.tsx`](./app/page.tsx):

```ts
const STORE = {
  name: 'Barbearia Cruzzz',
  whatsapp: '5511999999999',
}
```

O número deve conter código do país e DDD, usando somente dígitos. Exemplo: `5511999999999`.

### Produtos

Os produtos ficam no array `products`, também em [`app/page.tsx`](./app/page.tsx). Cada item contém nome, categoria, preço, descrição, imagem e texto alternativo:

```ts
{
  id: 1,
  name: 'Nome do produto',
  category: 'Barba',
  price: 59.9,
  description: 'Descrição curta',
  visual: 'jar',
  image: '/products/cruzzz/produto.png',
  imageAlt: 'Descrição acessível da imagem',
}
```

Novas imagens devem ser colocadas dentro de `public/products/`.

### Identidade visual

- Logo do cabeçalho: `public/logo-horizontal-cruzzz.png`;
- Símbolo para celular: `public/simbolo-cruzzz.png`;
- Logo completa do rodapé: `public/logo-barbearia-cruzzz.png`;
- Favicon: `app/icon.png`;
- Cores e estilos: [`app/store.css`](./app/store.css).

## Estrutura principal

```text
site-shop/
├── app/
│   ├── globals.css       # Estilos globais
│   ├── icon.png          # Favicon
│   ├── layout.tsx        # Layout e metadados
│   ├── page.tsx          # Catálogo, sacola e WhatsApp
│   └── store.css         # Identidade visual e responsividade
├── public/
│   ├── products/         # Imagens dos produtos
│   └── *.png             # Variações da marca
├── package.json
└── tsconfig.json
```

## Limitações atuais

- Não possui checkout ou pagamento online;
- Não utiliza banco de dados ou painel administrativo;
- Os produtos são editados diretamente no código;
- A sacola existe apenas durante a sessão atual do navegador;
- O WhatsApp configurado inicialmente é demonstrativo e deve ser substituído;
- Ainda não possui testes automatizados.

## Licença e uso

Este repositório foi desenvolvido para fins de estudo. Verifique as permissões das imagens, marcas e demais materiais antes de qualquer uso comercial.
