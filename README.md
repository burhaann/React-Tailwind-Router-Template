# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.

1. https://vite.dev/guide/
	npm create vite@latest
	Choose React JSX

2. https://tailwindcss.com/docs/installation/using-vite
	npm install tailwindcss @tailwindcss/vite

3. In vite.config.js add
	import tailwindcss from '@tailwindcss/vite'

	export default defineConfig({
  	plugins: [
    		tailwindcss(), //This line
 	 ],
	})
4. @import "tailwindcss"; 
	to index.css

5. For react router
https://reactrouter.com/start/data/installation

	npm i react-router
	import { createBrowserRouter } from "react-router";
	import { RouterProvider } from "react-router/dom";

	const router = createBrowserRouter([
  	{
  	  path: "/",
   	 element: <div>Hello World</div>,
  	},
	]);
	const root = document.getElementById("root");

	ReactDOM.createRoot(root).render(
 	 <RouterProvider router={router} />,
	);
6. For router to work in vercel put this in vercel.json
{
   "rewrites":  [
       {"source": "/(.*)", "destination": "/"}
    ]
}
