# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some Oxlint rules.

## Contact form

The contact form sends messages through EmailJS. Set the template's **To Email** to `esanoau@gmail.com` in the EmailJS dashboard; the receiving inbox is controlled by the template, not by the website. Copy `.env.example` to `.env.local` and set the service ID, template ID, and public key. Restart the Vite server after changing environment values. The EmailJS template should use the form field names `name`, `email`, `subject`, and `message`.

Only the EmailJS public key belongs in this browser app. Do not put an EmailJS private key in Vite environment variables or frontend code; use EmailJS's public key and configure the service/template in the EmailJS dashboard.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the Oxlint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and Oxlint's TypeScript related rules in your project.
