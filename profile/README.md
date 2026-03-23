<div align="center">

# ✨ Gleam bindings for the Mendix Pluggable Widget ecosystem

**Where Gleam meets Mendix.**

[![Gleam](https://img.shields.io/badge/Gleam-ffaff3?style=for-the-badge&logo=gleam&logoColor=1e1e30)](https://gleam.run)
[![Mendix](https://img.shields.io/badge/Mendix-0595db?style=for-the-badge&logo=mendix&logoColor=white)](https://www.mendix.com)
[![React](https://img.shields.io/badge/React_19-23272f?style=for-the-badge&logo=react&logoColor=58c4dc)](https://react.dev)
[![License](https://img.shields.io/badge/License-BlueOak_1.0.0-2563eb?style=for-the-badge)](https://blueoakcouncil.org/license/1.0.0)

<br/>

*We connect the Gleam and Mendix communities —*
*so Mendix widget developers can enjoy the power of Gleam,*
*and Gleam developers can tap into Mendix's rich widget ecosystem.*

</div>

<br/>

## ✨ Projects

<table>
<tr>
<td width="50%" valign="top">

### <a href="https://github.com/GG-O-BP/glendix">⚡ glendix</a>

<a href="https://hex.pm/packages/glendix"><img src="https://img.shields.io/hexpm/v/glendix?style=flat-square&color=ffaff3&label=hex" /></a>

**Build tooling & framework** for Mendix Pluggable Widget development.

- 🎯 **Pure Gleam** — write widgets without JSX
- 🔀 **Two rendering paths** — [redraw](https://github.com/brettkolodny/redraw) (React) for simple UI, [lustre](https://github.com/lustre-labs/lustre) (TEA) for complex state management
- 🛠️ **All-in-one tooling** — dev server with HMR, build, lint, and release

```sh
gleam run -m glendix/dev
gleam run -m glendix/build
gleam run -m glendix/define
```

</td>
<td width="50%" valign="top">

### <a href="https://github.com/GG-O-BP/mendraw">🎨 mendraw</a>

<a href="https://hex.pm/packages/mendraw"><img src="https://img.shields.io/hexpm/v/mendraw?style=flat-square&color=ffaff3&label=hex" /></a>

**Use Mendix's rich widget ecosystem in any Gleam web project.** Works with [lustre](https://github.com/lustre-labs/lustre), [redraw](https://github.com/brettkolodny/redraw), or any Gleam frontend framework.

- 🔄 **Auto-generated bindings** — Gleam modules from `.mpk` files, ready to use as components
- 🏪 **Marketplace integration** — search and download widgets from your terminal
- 🔒 **Opaque types** — prevents unsafe JS access at compile time

```sh
gleam run -m mendraw/install
gleam run -m mendraw/marketplace
```

</td>
</tr>
</table>

<br/>

<div align="center">

## 🚀 Quick Start

```sh
npx create-mendix-widget-gleam my_widget
```

</div>

<br/>

## 💎 Why Gleam?

<table>
<tr>
<th width="30%"></th>
<th width="35%">JavaScript / TypeScript</th>
<th width="35%">Gleam ✨</th>
</tr>
<tr>
<td><strong>Type safety</strong></td>
<td>Runtime errors possible</td>
<td>✅ Compile-time guarantees</td>
</tr>
<tr>
<td><strong><code>null</code> / <code>undefined</code></strong></td>
<td>Anywhere, anytime</td>
<td>✅ Explicit with <code>Option</code> type</td>
</tr>
<tr>
<td><strong>Pattern matching</strong></td>
<td>Limited</td>
<td>✅ Exhaustive pattern matching</td>
</tr>
<tr>
<td><strong>Immutability</strong></td>
<td>Manual discipline</td>
<td>✅ Built-in by default</td>
</tr>
</table>
