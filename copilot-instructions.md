# E-Commerce Web App Guidelines

This workspace contains an e-commerce web application built with HTML, CSS, JavaScript, React.js, Node.js, and UI/UX principles.

## Code Style
- Use ESLint and Prettier for consistent JavaScript/React code: camelCase for variables/functions, PascalCase for components, 2-space indentation.
- Follow React conventions: functional components with hooks, avoid class components; use arrow functions for handlers.
- For Node.js: Use async/await for promises, consistent error handling with try/catch.

## Architecture
- Separate frontend (React) and backend (Node.js/Express): Frontend in `src/` (components, pages), backend in `server/` (routes, models).
- Use RESTful API design: `/api/products` for listings, `/api/cart` for cart operations, `/api/auth` for user auth.
- State management: React Context for simple apps, Redux for complex e-commerce features like cart persistence.
- Component hierarchy: Break UI into reusable components (e.g., ProductCard, CartItem); use props for data flow, avoid deep nesting.

## Build and Test
- Build with Vite or Webpack: Configure for React (JSX transpilation), CSS modules for scoped styles.
- Test with Jest/React Testing Library: Unit tests for components (e.g., render ProductList), integration tests for API calls.
- Run tests on build: `npm test` before deployment; use CI/CD for automated testing.

## Project Conventions
- Folder structure: `src/components/` for UI elements, `src/pages/` for routes (Home, ProductDetail), `server/routes/` for API endpoints.
- Naming: Files as `ProductList.jsx`, hooks as `useCart.js`; commit messages descriptive (e.g., "Add cart functionality").
- E-commerce features: Product listings via mapped components with filters; cart as global state with add/remove; checkout as multi-step form; auth with JWT tokens stored in localStorage.

## Integration Points
- API integration: Use Axios for HTTP requests (e.g., fetch products on mount); handle loading states with useState/useEffect.
- Data flow: Fetch products from `/api/products`, update cart via POST to `/api/cart`; sync frontend state with backend responses.
- Error handling: Display user-friendly messages for failed requests (e.g., "Product out of stock").

## Security
- Validate inputs: Sanitize user data on backend (e.g., express-validator); prevent XSS with React's built-in escaping.
- Auth: Use JWT for sessions; hash passwords with bcrypt; protect routes with middleware (e.g., `authMiddleware`).
- HTTPS: Enforce in production; avoid storing sensitive data in localStorage; implement CSRF protection for forms.