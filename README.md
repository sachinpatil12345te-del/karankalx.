# KARANKAL X

A responsive React and Vite portfolio for Sachin Rajesh Karankal, with an interactive Three.js hero sculpture, project showcase, education and experience sections, and contact links.

## Run locally

```sh
npm install
npm run dev
```

Vite prints the local URL after the development server starts. To create and preview a production build:

```sh
npm run build
npm run preview
```

Run the code linter with `npm run lint`.

## Personal details to complete

- Replace `[START YEAR]` and `[END YEAR]` in `src/components/Education.jsx`.
- Add GitHub links to projects only after their real repository URLs are available.

The internship certificate image is stored at `public/certificates/internship-certificate.jpeg` and displayed in the Experience section.

The contact form validates its fields and prepares a message in the visitor's default email app. No form backend or email service is configured, so the visitor must send the prepared email themselves.

Project artwork is stored in `public/images/`. The 3D hero sculpture is generated from Three.js geometry and does not rely on an external model.
