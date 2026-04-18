route-bridge is a contract-driven developer tool that connects backend routes to typed frontend clients. It lets you define routes once in Express or Flask, generates a shared manifest, and then produces a TypeScript API client for your frontend.

## Project overview

route-bridge reduces repetitive fetch-wrapper code and keeps backend and frontend in sync through a single source of truth. The shared manifest captures route names, paths, methods, params, query strings, request bodies, and response shapes, which the generator uses to create typed client methods.

## Current status

The repository already includes a multi-package workspace with core, config, logger, express, generator, client, scaffolder, and Python Flask support. It also includes example apps for Express + Next.js and Flask + Next.js, plus CLI tools for generating clients and scaffolding projects.

## How it works

1. Define backend routes with route-bridge helpers in Express or Flask.
2. The backend writes a `route-bridge.manifest.json` file containing route metadata.
3. Run `npx route-bridge generate` to create a typed frontend client.
4. Import `createApiClient` in your frontend and call routes as regular typed functions.

## Package structure

- `route-bridgecore`: shared manifest types and path utilities.
- `route-bridgeconfig`: config definition and validation helpers.
- `route-bridgelogger`: terminal logging for route activity.
- `route-bridgeexpress`: Express route registration and manifest writing.
- `route-bridgegenerator`: reads the manifest and generates a TypeScript client.
- `route-bridgeclient`: runtime helpers for generated clients.
- `create-route-bridge-app`: scaffolds a new project.
- `flaskroutebridge`: Python Flask integration.

## Quick start

### Express backend
1. Install the backend packages and start the server.
2. Let it write the manifest automatically.
3. Run the generator to produce the frontend client.

### Flask backend
1. Install `flask-route-bridge`.
2. Register routes with the `RouteBridge` class or decorator.
3. Write the manifest and generate the frontend client.

### Scaffolding a new project
Use `npx create-route-bridge-app` to create a starter project with backend and optional Next.js frontend. The scaffolded project includes sample routes, generation scripts, and a ready-to-use frontend demo.

## Generated client features

The generated client supports typed route methods, path parameter interpolation, query strings, JSON request bodies, response parsing, debug logging, retries, and optional auth headers. It is designed to work in Next.js, Node.js 18+, and browsers with `fetch`.

## Roadmap

Planned future work includes OpenAPI export, Zod schema generation, watch mode for backend files, React Query integration, auth presets, response validation, and possible adapters for Fastify and Django.