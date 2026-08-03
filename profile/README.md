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

Mendix pluggable widgets are React components written in JavaScript or
TypeScript, and TypeScript is a meaningful improvement over plain JavaScript.
Gleam's advantage is not that those languages lack useful features; it is that
Gleam makes a smaller, safer set of defaults mandatory while still compiling to
JavaScript and interoperating with the existing ecosystem.

<table>
<tr>
<th width="19%">Concern</th>
<th width="25%">JavaScript</th>
<th width="27%">TypeScript (<code>strict</code>)</th>
<th width="29%">Gleam ✨</th>
</tr>
<tr>
<td><strong>Static checking</strong></td>
<td>The language is dynamic and weakly typed; without separate analysis tooling, incompatible value use is discovered at runtime.</td>
<td>Broad compile-time checking, but types are erased. <code>any</code>, assertions, and documented unsound cases can bypass the checker.</td>
<td>Full static checking is mandatory. There is no TypeScript-style unchecked <code>any</code> escape hatch; JavaScript externals must declare types, though their implementations remain trusted.</td>
</tr>
<tr>
<td><strong>Missing values</strong></td>
<td><code>null</code> and <code>undefined</code> are runtime values; accessing a property on either throws.</td>
<td><code>strictNullChecks</code> distinguishes them, but <code>!</code> and type assertions can remove the check without runtime validation.</td>
<td>Ordinary types do not implicitly admit <code>null</code>. Absence is modeled explicitly, for example as <code>Option(value)</code> with <code>Some</code> or <code>None</code>.</td>
</tr>
<tr>
<td><strong>UI state models</strong></td>
<td>Tagged objects and <code>switch</code> are possible, but the language does not check that every state is handled.</td>
<td>Discriminated unions support exhaustive checks with an explicit <code>never</code> or return-type pattern.</td>
<td>Custom types and <code>case</code> are built in, and the compiler checks that pattern matching covers every variant.</td>
</tr>
<tr>
<td><strong>Expected failures</strong></td>
<td>Exceptions, rejected promises, or ad hoc sentinel values; a function signature does not require callers to handle them.</td>
<td>Tagged unions can model failures, but thrown exceptions remain unchecked by a function's return type.</td>
<td>Built-in <code>Result(value, error)</code> makes expected success and failure explicit data that can be composed or pattern matched.</td>
</tr>
<tr>
<td><strong>Mutation</strong></td>
<td><code>const</code> prevents rebinding, not mutation of objects or arrays.</td>
<td><code>readonly</code> adds compile-time intent, but it does not provide deep or runtime immutability and can change through aliasing.</td>
<td>Bindings and core data structures are immutable; updates produce new records, lists, or dictionaries.</td>
</tr>
<tr>
<td><strong>JavaScript ecosystem</strong></td>
<td>Direct access to Mendix, React, browser, and npm APIs.</td>
<td>Emits JavaScript and uses the same ecosystem, but type annotations do not validate runtime input.</td>
<td>Compiles to JavaScript ES modules and calls JavaScript through typed externals. The unchecked implementation is isolated at that boundary.</td>
</tr>
</table>

### The practical difference for Mendix widgets

Pluggable widgets sit on dynamic JavaScript APIs, but their own state is usually
finite: loading, ready, empty, invalid, or failed. Gleam lets the JavaScript
boundary stay small while the widget core uses types that do not silently admit
JavaScript nulls, domain-specific custom types, exhaustive state transitions,
typed failures, and immutable updates. When the model changes, the compiler
points to the branches that must change with it.

TypeScript remains an excellent choice for gradually migrating an existing
codebase or for widgets that mainly orchestrate JavaScript libraries. But for a
new or state-heavy widget — where making invalid states harder to represent and
keeping refactors compiler-guided matter more than unrestricted JavaScript
flexibility — Gleam is the stronger default.

<p><sub>
<strong>Official references:</strong>
Mendix on <a href="https://docs.mendix.com/apidocs-mxsdk/apidocs/pluggable-widgets/">pluggable widget components</a>;
MDN on <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Data_structures">JavaScript's type system</a> and <a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/const"><code>const</code></a>;
TypeScript on <a href="https://www.typescriptlang.org/tsconfig/strict"><code>strict</code></a>, <a href="https://www.typescriptlang.org/docs/handbook/2/basic-types.html#erased-types">erased types</a>, <a href="https://www.typescriptlang.org/docs/handbook/type-compatibility#a-note-on-soundness">soundness</a>, <a href="https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#null-and-undefined">null checking</a>, <a href="https://www.typescriptlang.org/docs/handbook/2/narrowing.html#exhaustiveness-checking">exhaustiveness</a>, and <a href="https://www.typescriptlang.org/docs/handbook/2/objects.html#readonly-properties"><code>readonly</code></a>;
Gleam on <a href="https://tour.gleam.run/basics/type-checking/">full type checking</a>, <a href="https://hexdocs.pm/gleam_stdlib/gleam/option.html"><code>Option</code></a>, <a href="https://gleam.run/documentation/conventions-patterns-and-anti-patterns/#match-all-variants">exhaustive pattern matching</a>, <a href="https://tour.gleam.run/data-types/results/"><code>Result</code></a>, <a href="https://tour.gleam.run/data-types/record-updates/">immutability</a>, and <a href="https://gleam.run/documentation/externals/">JavaScript externals</a>.
</sub></p>
