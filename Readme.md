# Ecommerce Frontend

A modern e-commerce front-end built with React, TypeScript, Vite and TailwindCSS. This project is designed as a template store application that you can customize and extend for your own business or learning purposes.

## 🚀 Features

- React 18 + TypeScript
- Routing with React Router v6
- State management with Redux Toolkit
- Responsive UI using Tailwind CSS and MUI components
- Modular folder structure with features for authentication, product listing, cart, ratings, and reviews
- Sample data repositories and services for easy prototyping

## 📁 Project Structure

```
src/
  components/          # shared UI components
  features/            # feature slices and components (authentication, cart, product, etc.)
  layouts/             # layout components like Navbar and Footer
  pages/               # route-level components (App, Homepage)
  services/            # redux root reducer and action types
```

Other important files:

- `package.json` - dependencies and scripts
- `tsconfig.json` - TypeScript configuration
- `vite.config.ts` - Vite configuration

## ⚙️ Getting Started

### Prerequisites

- Node.js >= 18
- pnpm (recommended) or yarn

### Installation

```bash
# clone the repo
git clone https://github.com/yourusername/Ecommerce-Frontend.git
cd Ecommerce-Frontend

# install dependencies
pnpm install
# or using yarn:
# yarn install
```

### Development

```bash
pnpm run dev
# open http://localhost:5173 in your browser
```

### Build

```bash
pnpm run build
```

### Preview Production

```bash
pnpm run preview
```

## 🛠️ Customization

- Add new components under `src/components` or extend existing ones.
- Modify feature logic in `src/features` (e.g. add new API endpoints, actions, reducers).
- Tailwind config is in `tailwind.config.js`.

## 📚 Tests

This project includes dependencies for React Testing Library. Add your tests under `src/__tests__` and run them with your preferred test runner.

## 📄 License

This repository is open source and available under the [MIT License](LICENSE.md).

---

Feel free to adapt this README further depending on how you plan to publish or share the project.