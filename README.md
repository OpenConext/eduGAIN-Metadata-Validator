# eduGAIN SAML Metadata Validator

A pure client-side web application to validate SAML 2.0 metadata documents for compliance with eduGAIN and SURFconext profile requirements.

---

## Overview

The validator runs entirely in the browser using WebAssembly and client-side JavaScript—no metadata is uploaded to an external server. It performs multi-layered validation:

1. **XML Syntax Check**: Verifies that the input is well-formed XML using the browser's native DOM parser.
2. **Namespace Validation**: Ensures required XML namespaces (such as `urn:oasis:names:tc:SAML:2.0:metadata`, `urn:oasis:names:tc:SAML:metadata:ui`, XMLDSig, etc.) are declared correctly.
3. **XSD Schema Validation**: Validates the XML document against SAML 2.0, XML Signature, XML Encryption, and SAML UI schemas using `xmllint-wasm` running in a WebAssembly worker.
4. **XML Digital Signature Verification**: Checks embedded XML digital signatures (`<ds:Signature>`) cryptographically using `xmldsigjs` and the browser WebCrypto API.
5. **Configurable Custom & eduGAIN Checks**: Evaluates rules defined via XPath (e.g. root `EntityDescriptor`, `SPSSODescriptor`, `AssertionConsumerService`, `UIInfo`, `Organization` multi-lingual elements, technical/support `ContactPerson` entries, and valid `mailto:` email formats).

---

## Prerequisites

- **Node.js**: Node.js 22.x or higher
- **Package Manager**: [Yarn](https://yarnpkg.com/) (v1.22+) or [npm](https://www.npmjs.com/)

---

## Getting Started & Running Locally

The application source code is located in the `saml-metadata-validator/` directory.

> **Important Note on `file:///` URLs**:
> Modern web browsers enforce the **Same-Origin Policy**, which blocks ES module imports (`<script type="module">`), WebAssembly workers (`xmllint-wasm`), and dynamic asset fetching (`/schemas/*.xsd`, `/config/checks.json`) when opened directly from the filesystem (e.g. `file:///.../index.html`), resulting in `CORS request not http` errors. **Always serve the application through a local HTTP server** using one of the methods described below.

### 1. Navigate to the project directory

```bash
cd saml-metadata-validator
```

### 2. Install dependencies

Using Yarn:
```bash
yarn install
```

Or using npm:
```bash
npm install
```

### 3. Run the development server (Recommended for development)

To start the Vite development server with hot-module replacement (HMR):

Using Yarn:
```bash
yarn dev
```

Or using npm:
```bash
npm run dev
```

The application will be accessible at `http://localhost:5173/` by default.

### 4. Build for production

To compile and bundle the application into static assets for production deployment:

Using Yarn:
```bash
yarn build
```

Or using npm:
```bash
npm run build
```

The compiled output will be generated in `saml-metadata-validator/dist/`. The output consists of static HTML, CSS, JavaScript, WebAssembly, and schema files.

### 5. Preview the production build locally

To test the generated production build locally:

Using Yarn:
```bash
yarn preview
```

Or using npm:
```bash
npm run preview
```

The application will be served at `http://localhost:4173/`.

### 6. Alternative: Run with a standalone HTTP server

If you have built the application (`yarn build`) and wish to serve the static `dist/` directory without running Vite:

Using Python 3:
```bash
cd dist
python3 -m http.server 8000
# Open http://localhost:8000 in your browser
```

Using Node.js (`npx serve`):
```bash
npx serve dist
```

### 7. Run automated tests & coverage

Run unit tests with Vitest:

```bash
# Run tests
yarn test
# or: npm test

# Run tests with code coverage report
yarn coverage
# or: npm run coverage
```

### 8. Run code linters

```bash
yarn lint
# or: npm run lint
```

---

## How to Use

1. **Open the Application**: Open the web application in a modern browser (supporting WebAssembly and WebCrypto).
2. **Input Metadata**:
   - **Paste**: Paste your SAML 2.0 metadata XML into the CodeMirror editor.
   - **File Upload**: Click **Upload XML File** to load an XML file directly from your computer.
3. **Run Validation**: Click the **Validate Now** button.
4. **Inspect Results**:
   - Results are presented in the **Validation Results** panel with severity levels (`Success`, `Warning`, `Error`, `Info`), line numbers, and actionable error descriptions.

---

## Customizing Validation Rules

Custom validation checks are defined in `saml-metadata-validator/public/config/checks.json`. You can modify or add checks using:

- `xpath`: XPath expression targeting the required or restricted node.
- `label`: Human-readable label displayed in the results.
- `help`: Explanatory message or guidance shown when the check fails.
- `occurence-max`: (Optional) Maximum permitted occurrences (e.g. `0` for forbidden elements).
- `children-required`: (Optional) Array of child elements that must be present.
- `regexp-match`: (Optional) Regular expression the node content must match.

---

## Continuous Deployment (GitHub Pages)

The repository includes a GitHub Actions workflow (`.github/workflows/deploy.yml`) that automatically tests, builds, and publishes the validator web application to GitHub Pages upon every push to the `main` branch (or via manual workflow dispatch).

To configure GitHub Pages for the repository:
1. Go to **Settings** > **Pages** in the repository.
2. Under **Build and deployment** > **Source**, choose **GitHub Actions**.
3. Pushes to `main` will automatically build and publish the validator.

---

## License

This project is licensed under the [Apache License 2.0](LICENSE).
