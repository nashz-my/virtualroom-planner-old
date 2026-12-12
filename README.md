# VirtualRoom Planner

An open-source browser app by [Nash](https://github.com/nashz-my) for planning rooms in 2D and 3D, walking through them in first person, and exploring them in VR.

[Moved to new repo (for website preview and source code)](https://github.com/nashz-my/virtualroom-planner)

## Demo

> The demo video and screenshots below were captured before the open-source release and may show older branding or copyright notices. The current source code is licensed under MIT.

https://github.com/user-attachments/assets/7e7da76c-7754-4bc7-b239-0fb1f5a22ad5

## Screenshots

### 2D View

![2D floor plan in VirtualRoom Planner](https://github.com/user-attachments/assets/3f817045-232d-4c8e-a05c-7c2a7e82a7b9)

### 3D View

![3D room layout in VirtualRoom Planner](https://github.com/user-attachments/assets/88776c09-a2e4-4b3f-898a-635daaf8313b)

### First-Person View

![First-person walkthrough in VirtualRoom Planner](https://github.com/user-attachments/assets/d67baeb5-5ad2-4558-9185-e241c14a7759)

## Features

- Draw walls and place doors, windows, and furniture from the catalog.
- Move, rotate, and resize furniture, with grid snapping and undo/redo.
- Switch between a 2D floor plan, a 3D view, and a first-person walkthrough.
- Explore rooms in VR with a WebXR-capable browser and headset.
- Autosave in the browser, or export and import rooms as JSON files.

## Run locally

Use **Node.js 26.x** and npm. From the repository root:

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. For headset testing on a trusted local network, use `npm run dev -- --host`. WebXR requires a secure context, so the headset browser must trust the HTTPS certificate.

```sh
npm run check   # Check Svelte and TypeScript
npm run build   # Build for deployment with the Vercel adapter
```

Rooms saved in the browser are tied to the site's origin. Export a room before switching to another URL or moving it to a different browser.

## License

The application source code is available under the MIT License. Copyright © 2024 Nash.

Third-party dependencies retain their own licenses. The MIT license for the code does not grant rights to third-party models, textures, or other media. Preserve any applicable notices and verify the redistribution terms for those assets before republishing them.
