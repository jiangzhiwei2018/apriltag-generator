# AprilTag Generator

A simple, easy-to-use AprilTag generator that creates multiple tags in a single PDF file. Ideal for object detection, pose estimation, and camera calibration.

## Repaired Fork Notice

This is a repaired fork of [shiqiliu-67/apriltag-generator](https://github.com/shiqiliu-67/apriltag-generator), maintained at [jiangzhiwei2018/apriltag-generator](https://github.com/jiangzhiwei2018/apriltag-generator). It unifies PDF tag sizing so that the configured **Tag Size** equals the complete generated tag size for every supported tag family.

Original application: **Copyright (c) 2024 Shiqi Liu**, released under the **MIT License**. This fork preserves attribution to the original author and contributors. The bundled AprilTag images are separately licensed under the BSD 2-Clause License; see [`public/apriltag_imgs/LICENSE`](public/apriltag_imgs/LICENSE).

# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
