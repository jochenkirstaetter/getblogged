---
uid: using-docfx-as-wholesome-project-documentation-generator
title: "Using DocFX as a wholesome project documentation generator"
date: 2026-12-17
status: published
type: post
description: "How I unified C# XML docs, 53 legacy JS files, 70 Word manuals, and 20 hours of handover videos into one DocFX portal - and how custom themes extend it."
tags:
- Development
keywords: C#, DotNet, DocFX, Documentation, C# Advent, Markdown, Markdig, TypeDoc, Pandoc, PowerShell, MSBuild, Static Site Generator, GhostFx
image: content/images/2026/12/using-docfx-as-wholesome-project-documentation-generator.webp
ogImage: content/images/2026/12/using-docfx-as-wholesome-project-documentation-generator-og.webp
layout: post
bodyClass: post-template tag-development
postClass: post tag-development
isPost: true
isDraft: false
author: Jochen Kirstätter
authorSlug: joki
publishedAt: 2026-12-17T08:03:49Z
updatedAt: 2026-12-17T08:03:49Z
---
<div class="alert-info" style="padding: 1rem 1.25rem; border-radius: 8px; margin-bottom: 1.5rem;">
  <p style="margin: 0;">This post is part of the <a href="https://csadvent.christmas">2026 C# Advent calendar</a>: two C# posts a day, December 1–25. Make sure to check out everyone else’s work when you’re done here.</p>
</div>

Most `.NET` teams think of [DocFX](https://dotnet.github.io/docfx/) as a narrow tool: point it at a few `.csproj` files, extract triple-slash `///` XML comments, and publish a C# class reference. That is where I started, too.

Eight months later, that same static site generator had quietly become the backbone of an entire engineering and operations knowledge base - a genuinely *wholesome* project documentation setup, both in the festive spirit of C# Advent and in the holistic sense of bringing every scattered artefact under one roof. Alongside auto-generated `.NET` API pages, the enterprise DocFX portal I built now serves:

- **1,954 `.NET` API reference pages** spanning `.NET Framework 4.8.1`, `.NET 10`, and two legacy ASP.NET Web Forms projects that refuse to load in modern Roslyn tooling
- **1,008 JavaScript API pages** generated from 53 browser-global, pre-ES-module scripts
- **75 conceptual guides, runbooks, and legacy manuals**, including 70 batch-converted Word documents with 1,654 extracted screenshots
- **41 onboarding and meeting-minute documents** (~102,500 words) unlocked from 20+ hours of recorded handover calls
- **5 live intranet environment overviews** migrated from legacy ASPX pages
- **Offline Mermaid architecture diagrams**, an interactive **click-to-zoom image and SVG lightbox**, and optional **PDF export**

All of it builds locally with a single command (`.\Make.ps1 docs`), carries zero CDN dependencies, ships with a client-side full-text search index, and runs as plain static HTML on any web server or static host (from GitHub Pages and Firebase Hosting to an internal IIS server). And to prove how far beyond API references DocFX can stretch, this very blog also runs on DocFX through my open-source [GhostFx](https://github.com/jochenkirstaetter/ghostfx) template and Python automation pipeline.

This post walks through the complete architecture, the exact helper scripts that bridged the messiest legacy source formats into Markdown, how everything hooks into MSBuild and PowerShell, the real-world battle scars I hit along the way, and how custom Mustache templates turn DocFX into a full publishing platform.

**What you will find in this post:**
- **Sections 1–3:** The legacy starting point, end-to-end architecture, and mixing modern SDK `.csproj` files with legacy Web Forms `.dll`s (`Directory.Build.props`, `docfx.json`, `InjectApiTocIndex.ps1`).
- **Sections 4–6:** Publishable conversion scripts for 53 browser-global JS files (`sync_stubs.py`, TypeDoc post-processors), 70 Word manuals (`Convert-Docs.ps1`, `remove-toc.lua`), Teams handover transcripts, and PDF exports.
- **Section 7:** Customised theming across the full DocFX spectrum, from a zero-fork 3-file CSS/JS overlay (`brand/`) to full custom Mustache layouts, Markdig containers, and asset pipelines (`ghostfx`).
- **Sections 8–11:** MSBuild and PowerShell automation (`Build.proj`, `Make.ps1`, safe clean scripts, static hosting & IIS ACLs), nine real-world battle scars, before/after metrics, and scaling to a 6-stream roadmap.

---

## 1. The starting point: three binaries and tribal memory

When I began modernising `Portal.sln` - a mature 26-project enterprise web application (`Portal.UI`, `Portal.Web`, `Portal.Domain`, `Portal.Core`, `Engine`, `LegacyVault`, plus companion `.NET 10` tools like `SchemaSync` and `PortalConfig`) - the documentation state looked painfully familiar to anyone who has inherited a long-lived line-of-business system:

- **In the repository:** Exactly **3 static binary files**: a 1 MB Visio diagram and two Word documents (`LegacyAdapter.docx`, `SchemaNotes.docx`).
- **On shared drives:** **70 scattered `.doc`/`.docx` manuals** spanning 2010–2025: installation guides, database migration scripts, administration handbooks, and legacy English v2.3 user guides, complete with embedded Word Tables of Contents and inconsistent German and English filenames.
- **In source code:** **7,366 missing or malformed C# XML doc warnings**, and 53 legacy JavaScript files full of browser-global functions with sparse comments.
- **In video archives:** **19 Microsoft Teams handover recordings (20+ hours)** where a retiring lead developer walked a new engineer through three-tier internals, caching, permissions, and deployment quirks. Nobody ever re-watches a two-hour video to check how a session cache works.
- **On an internal server (`http://intranet-app/`):** Five hand-edited legacy `Default.aspx` tables listing 41+ customer, demo, and master portal installations, unsearchable unless you knew which URL to open and hit `Ctrl+F`.

I did not want a wiki that would drift away from the codebase within a month, nor did I want another database-backed documentation server to patch and back up. I wanted **docs-as-code**: plain files next to the source, versioned alongside code changes, built deterministically by the toolchain, and deployable as static HTML.

DocFX fit immediately because it runs as a pinned [`.NET` local tool](https://learn.microsoft.com/en-us/dotnet/core/tools/local-tools-how-to-use) (`.config/dotnet-tools.json`), uses [Markdig](https://github.com/xoofx/markdig) for rich [DocFX Flavored Markdown](https://dotnet.github.io/docfx/docs/markdown.html), builds a fast client-side search index (`ExtractSearchIndex`), and does not care where a `.md` file came from as long as it has clean links and optional `uid:` YAML frontmatter.

---

## 2. The end-to-end architecture

Instead of forcing every knowledge source into one rigid workflow, I treated DocFX as a **unifying publishing compiler** fed by small, specialised, idempotent pre-processors:

```mermaid
flowchart LR
    subgraph Sources["Heterogeneous Source Material"]
        S1["C# Projects (17 SDK .csproj + 2 Legacy WebForms DLLs)"]
        S2["53 Browser-Global JS Files (Portal.Web/Script)"]
        S3["70 Legacy Word Docs (.docx / .doc)"]
        S4["19 Teams Handover Videos (20+ hrs .mp4)"]
        S5["Legacy IIS Intranet Pages (Default.aspx tables)"]
        S6["Fresh Guides, Walkthroughs & ADRs (Markdown + PNG)"]
    end

    subgraph Converters["Helper Scripts & Pre-Processors"]
        C1["MSBuild XML Docs + docfx metadata + InjectApiTocIndex.ps1"]
        C2["sync_stubs.py -> TypeDoc -> inject-frontmatter.js -> enrich-module-readmes.js -> generate-toc.js"]
        C3["Convert-Docs.ps1 -> Pandoc (GFM) + remove-toc.lua"]
        C4["Whisper + Glossary Cleanup -> summary.md + transcription.md + Mermaid/PNG"]
        C5["HTML Table Extraction -> Searchable Markdown + Fallback Links"]
    end

    subgraph Build["DocFX Build Engine (Make.ps1 / Build.proj)"]
        DFX["dotnet docfx build (docfx.json + Markdig + template: default/modern/brand)"]
    end

    subgraph Output["Deliverables"]
        O1["Static HTML Portal (_site/, Client-Side Search Index)"]
        O2["Offline Mermaid Diagrams + Image/SVG Lightbox"]
        O3["Static Web Hosting<br/><i>(GitHub Pages, Nginx, Firebase, IIS)</i>"]
        O4["Optional PDF Export (pdf/cover.md + pdf/toc.yml)"]
    end

    S1 --> C1 --> DFX
    S2 --> C2 --> DFX
    S3 --> C3 --> DFX
    S4 --> C4 --> DFX
    S5 --> C5 --> DFX
    S6 --> DFX
    DFX --> O1
    DFX --> O2
    DFX --> O3
    DFX --> O4
```

At the top level, `Documentation/toc.yml` exposes four clear navigation pillars:

```yaml
- name: Articles
  href: articles/
- name: Onboarding
  href: minutes/
- name: API Documentation
  items:
  - name: .NET Reference
    href: api/
  - name: JavaScript Reference
    href: api-js/
```

Behind those four tabs sit seven distinct documentation workflows. Here is how each one works.

---

## 3. Stream 1: .NET API reference across modern SDK and legacy Web Forms projects

Getting clean [C# API documentation](https://dotnet.github.io/docfx/docs/dotnet-api-docs.html) out of a mixed `.NET Framework 4.8.1` and `.NET 10` solution required solving three distinct MSBuild and DocFX problems.

### Centralising XML docs and excluding tests

In the root [`Directory.Build.props`](https://learn.microsoft.com/en-us/visualstudio/msbuild/customize-by-directory), I enabled XML documentation generation once for all SDK-style projects while silencing noisy doc warnings on the two permanently legacy ASP.NET Web Forms projects (`Portal.UI` and `Portal.Web`, which contain thousands of designer and code-behind files):

```xml
<!-- Directory.Build.props (solution root) -->
<PropertyGroup Condition="'$(UsingMicrosoftNETSdk)' == 'true'">
  <GenerateDocumentationFile>true</GenerateDocumentationFile>
</PropertyGroup>

<PropertyGroup Condition="'$(UsingMicrosoftNETSdk)' != 'true'">
  <NoWarn>$(NoWarn);1591;1573;1572;1587;1570;1571;1574;1734</NoWarn>
</PropertyGroup>
```

Test projects should not pollute public API documentation, nor should developers waste time writing `/// <summary>` tags on `[Fact]` methods. Because MSBuild stops walking upward at the first `Directory.Build.props` it encounters, I created a chained `Tests/Directory.Build.props` that explicitly imports the root properties first and then turns documentation generation back off:

```xml
<!-- Tests/Directory.Build.props -->
<Project>
  <Import Project="$([MSBuild]::GetPathOfFileAbove('Directory.Build.props', '$(MSBuildThisFileDirectory)../'))" />

  <PropertyGroup>
    <GenerateDocumentationFile>false</GenerateDocumentationFile>
  </PropertyGroup>
</Project>
```

> [!WARNING]
> **MSBuild gotcha:** Do not wrap that `<Import>` in `Condition="Exists('$([MSBuild]::GetPathOfFileAbove('...'))')"`. Nested single quotes inside a single-quoted `Exists()` call trigger MSBuild parser error `MSB4092`. Because the root props file always exists, omit the condition.

On the two legacy Web Forms projects (`Portal.UI.csproj` and `Portal.Web.csproj`), I added explicit `<DocumentationFile>` entries (`bin\Debug\Portal.UI.xml`, `bin\Release\Portal.UI.xml`, and `bin\Portal.Web.xml`) so Visual Studio MSBuild emits XML files alongside the compiled DLLs.

Then I tackled the 7,366 XML doc warnings across 18 production projects (using parallel AI coding agents; more on the guardrails I learned the hard way in Section 9), bringing the entire solution down to **0 XML doc warnings** and **80,205 lines of `///` documentation** in `Portal` alone (plus **13,811 lines** in `SchemaSync`).

### Mixing `.csproj` and compiled `.dll` inputs in one metadata group

When I first configured `docfx.json`, I hit three classic traps in quick succession:

1. **Two metadata groups broke the sidebar:** Splitting `net481` projects and the `net10.0-windows` gRPC service (`Vault.ApiService`) into two `"metadata"` entries targeting `"output": "api"` caused the second group to overwrite `api/toc.yml`. Search still found every class across all assemblies, yet the left sidebar only displayed one assembly.
2. **Legacy Web Forms `.csproj` files crashed DocFX:** `dotnet docfx metadata` uses `.NET` SDK MSBuild under the hood, which throws a `TypeInitializationException` when loading legacy `System.Web` XML projects. Pointing DocFX at `.xml` files directly produced zero YAML output because DocFX needs assembly metadata to build the type graph.
3. **Broad `**/*.csproj` globs triggered `TooManyWarnings`:** Walking `../` recursively caused DocFX to complain *"Skip unsupported file"* on static analysis reports, NuGet packages, and root Markdown files.

The clean solution was a **single metadata group** with explicit layer globs, referencing the compiled `.dll` binaries for the two legacy Web Forms projects (DocFX automatically discovers the sibling `.xml` doc file next to each `.dll`), and excluding **only** `**/obj/**` - never `**/bin/**`, which would silently block the Web Forms DLLs:

```json
{
  "$schema": "https://raw.githubusercontent.com/dotnet/docfx/main/schemas/docfx.schema.json",
  "metadata": [
    {
      "src": [
        {
          "files": [
            "Engine/**/*.csproj",
            "Console/**/*.csproj",
            "Workflow/**/*.csproj",
            "Common/*.csproj",
            "Core/**/*.csproj",
            "Domain/**/*.csproj",
            "PortalUI/Portal.UI/bin/**/Portal.UI.dll",
            "PortalUI/Portal.Web/bin/**/Portal.Web.dll",
            "Setup/**/*.csproj",
            "Vault/**/*.csproj"
          ],
          "exclude": [
            "**/obj/**"
          ],
          "src": "../"
        }
      ],
      "output": "api",
      "outputFormat": "apiPage",
      "allowCompilationErrors": true
    }
  ],
  "build": {
    "content": [
      { "files": [ "**" ], "src": "api", "dest": "api" },
      { "files": [ "**" ], "src": "api-js", "dest": "api-js", "exclude": [ "README.md" ] },
      {
        "files": [ "*.md", "toc.yml", "articles/**/*.{md,yml}", "minutes/**/*.{md,yml}" ],
        "exclude": [ "index-api-js.md", "index-api.md" ]
      },
      { "files": [ "pdf/*.{md,yml}" ] }
    ],
    "resource": [
      {
        "files": [ "images/**", "articles/images/**", "minutes/images/**" ],
        "exclude": [ "_site/**", "obj/**" ]
      }
    ],
    "globalMetadata": {
      "_appName": "Enterprise Portal",
      "_appTitle": "Enterprise Portal - API Reference",
      "_appLogoPath": "images/brand.png",
      "_appFaviconPath": "images/brand.png",
      "_appFooter": "Engineering Documentation",
      "_enableSearch": true,
      "_enableNewTab": true,
      "_disableContribution": true,
      "_disableNextArticle": true,
      "pdf": false,
      "pdfTocPage": false
    },
    "output": "_site",
    "template": [ "default", "modern", "brand" ],
    "postProcessors": [ "ExtractSearchIndex" ],
    "markdownEngineName": "markdig",
    "markdownEngineProperties": {
      "alerts": { "TODO": "alert alert-secondary" }
    }
  },
  "rules": {
    "InvalidCref": "info",
    "InvalidBookmark": "suggestion"
  }
}
```

Omitting an explicit `TargetFramework` override lets DocFX respect each project's native TFM (`net481` vs `net10.0-windows`), while `"allowCompilationErrors": true` smoothly absorbs cross-framework reference noise.

### Surviving `clean` and `metadata`: curated landing pages and ToC injection

DocFX's `metadata` command regenerates `Documentation/api/toc.yml` from scratch every time it runs, and the `clean` command deletes `Documentation/api/` entirely (which is excluded from version control). That created two problems:
- A hand-written `api/index.md` assembly overview table would vanish on every `clean`.
- Any manual link to `index.md` at the top of `api/toc.yml` would be overwritten on every `docfx metadata` run.

I solved both with a pattern I now reuse in every repository:

1. Store hand-authored landing pages **outside** generated folders: `Documentation/index-api.md` and `Documentation/index-api-js.md` (and exclude them from DocFX's root content glob so they are not built twice). Copy them into `api/index.md` and `api-js/index.md` right before DocFX builds.
2. Store tiny, committed YAML prepend fragments at the root: `Documentation/toc-api.yml` and `Documentation/toc-api-js.yml`:
   ```yaml
   # Documentation/toc-api.yml
   - name: .NET Reference
     href: index.md
   ```
3. Run an idempotent helper script (`Scripts/InjectApiTocIndex.ps1`) right after `dotnet docfx metadata` to insert `toc-api.yml` immediately *below* the `### YamlMime:TableOfContent` header:

```powershell
# Scripts/InjectApiTocIndex.ps1 (core logic)
$prependRaw = [IO.File]::ReadAllText($prependPath).TrimEnd()
$firstLine  = ($prependRaw -split '\r?\n' | Where-Object { $_.Trim() -ne '' } | Select-Object -First 1)
$raw        = [IO.File]::ReadAllText($tocPath)

# Idempotent: skip silently if already injected
if ($raw -match ('(?m)^' + [regex]::Escape($firstLine) + '\s*$')) {
    Write-Host 'api/toc.yml: prepend entries already present.'
    exit 0
}

$block = $prependRaw + "`r`n"
if ($raw -match '(?s)^(###[^\r\n]*\r?\n)') {
    $header = $Matches[1]
    $raw    = $header + $block + $raw.Substring($header.Length)
} else {
    $raw = $block + $raw
}
[IO.File]::WriteAllText($tocPath, $raw)
```

Want to pin a migration guide or versioning overview to the top of the `.NET` or JavaScript API sidebar? Add a `- name: / href:` entry to `toc-api.yml` or `toc-api-js.yml`, with zero script edits required.

---

## 4. Stream 2: Bringing 53 legacy browser-global JavaScript files into DocFX

The Web Forms frontend (`Portal.Web/Script/`) holds 53 first-party JavaScript files: over 900 utility functions, grid handlers, dialog controllers, and ASP.NET AJAX helpers. None of them use ES modules or `export` statements; they rely on global functions (`function fnShowDialog(...)`) and top-level namespace objects (`var GlobalCallQueue = { ... }`) invoked directly from ASPX `onclick` attributes.

### The abandoned detour: `YamlMime:UniversalReference` (`to-universalref.js`)

My first attempt (`Documentation/_js-api/to-universalref.js`) ran `typedoc --json typedoc-output.json` and tried transforming the JSON AST into DocFX's `### YamlMime:UniversalReference` YAML schema:

```javascript
// Documentation/_js-api/to-universalref.js (abandoned prototype)
function fnToItem(fn, moduleUid) {
  const sig = fn.signatures && fn.signatures[0];
  if (!sig) return null;

  const uid = `${moduleUid}.${fn.name}`;
  const params = (sig.parameters || []).map(p => ({
    id:          p.name,
    type:        [resolveType(p.type)],
    description: flattenParts(p.comment && p.comment.summary) || undefined,
  }));

  const returnType = resolveType(sig.type);
  return {
    uid,
    id:       fn.name,
    name:     `${fn.name}(${params.map(p => p.id).join(', ')})`,
    fullName: uid,
    langs:    ['typeScript'],
    type:     'function',
    summary:  flattenParts(sig.comment && sig.comment.summary) || undefined,
    syntax: {
      content: `function ${fn.name}(${params.map(p => `${p.id}: ${p.type[0]}`).join(', ')}): ${returnType}`,
      ...(params.length > 0 ? { parameters: params } : {}),
      return: { type: [returnType] },
    },
  };
}

// Emitted ### YamlMime:UniversalReference + yaml.stringify({ items: [moduleItem, ...fnItems] })
```

In practice, hand-rolling a YAML serialiser for every TypeDoc type node (`union`, `array`, `predicate`, namespaces, classes) and keeping DocFX's UniversalReference templates happy turned brittle fast. Switching to Markdown plus YAML frontmatter eliminated an entire layer of custom AST translation.

### The winning pipeline: TypeScript stubs, TypeDoc Markdown, and three post-processors

Instead, I paired **thin TypeScript declaration stubs** (`Documentation/_js-api/**/*.ts`, one stub mirroring each source `.js` path) with [TypeDoc](https://typedoc.org/), [`typedoc-plugin-markdown`](https://typedoc-plugin-markdown.org/) (v4), and [`typedoc-plugin-frontmatter`](https://typedoc-plugin-markdown.org/plugins/frontmatter), followed by three small, idempotent Node.js post-processors wired into `npm run build-docs`:

```mermaid
flowchart LR
    A["53 Browser-Global JS<br/><i>(Portal.Web/Script)</i>"] --> B["sync_stubs.py<br/><i>JSDoc to .ts Stubs</i>"]
    B --> C["TypeDoc + Markdown<br/><i>1,008 Member Pages</i>"]
    C --> D["inject-frontmatter.js<br/><i>Dot-Separated UIDs</i>"]
    D --> E["enrich-module-readmes.js<br/><i>C#-Style Summaries</i>"]
    E --> F["generate-toc.js<br/><i>Grouped toc.yml + Overviews</i>"]
    F --> G["DocFX Build<br/><i>Cross-Linked api-js/</i>"]
```

```json
{
  "scripts": {
    "build-docs": "typedoc && node inject-frontmatter.js && node enrich-module-readmes.js && node generate-toc.js"
  },
  "devDependencies": {
    "terser": "^5.39.0",
    "typedoc": "^0.28.0",
    "typedoc-plugin-frontmatter": "^1.3.1",
    "typedoc-plugin-markdown": "^4.11.0"
  }
}
```

Each helper script has one focused job:

#### 1. Keeping JS JSDoc and TS stubs in sync (`sync_stubs.py`)

Source `.js` files keep JSDoc comments for IDE IntelliSense, while `_js-api/**/*.ts` stubs expose the curated public API surface via `export declare function` or `export declare namespace` declarations:

```typescript
/**
 * Dialog and message-box management utilities.
 * @module controls/dialog
 */

/**
 * Shows the MessageBox dialog with the given message ID and command.
 * @param messageId - The ID of the message to display.
 * @param command - The command string to associate with the dialog.
 */
export declare function fnShowDialog(messageId: string, command: string): void;
```

A 620-line Python helper (`Documentation/_js-api/sync_stubs.py`) bridges the two-file maintenance gap: it parses JSDoc blocks attached to `function name()`, object-literal methods inside `var NS = { ... }`, and `Prefix.method = function()` assignments across all 52 first-party JS/TS pairs (skipping vendored uploaders), strips `{type}` braces from JSDoc tags (since TypeScript supplies types), preserves existing curated TypeScript parameter and return types plus complex `class`/`namespace` blocks verbatim, and rewrites the `.ts` stubs cleanly:

```python
# Documentation/_js-api/sync_stubs.py (key helpers)
def strip_jsdoc_types(jsdoc: str) -> str:
    """@param {string} name - desc -> @param name - desc"""
    result = re.sub(r'(@param[ \t]+)\{[^}]+\}[ \t]+', r'\1', jsdoc)
    result = re.sub(
        r'(@returns?)[ \t]+\{[^}]+\}([ \t][^\n]*)?',
        lambda m: f'{m.group(1)} {m.group(2).strip()}' if (m.group(2) or '').strip() else m.group(1),
        result,
    )
    return re.sub(r'(@returns?) +\n', lambda m: m.group(1) + '\n', result)

def parse_js_functions(js_text: str) -> list:
    # Targets ES5 browser-global declarations (function, object-literal, and property assignments)
    ns_info = detect_js_namespace(js_text)  # finds `var NAME = { ... }` brace bounds
    ns_name, ns_start, ns_end = ns_info if ns_info else (None, -1, -1)
    results, seen = [], set()

    for m in re.finditer(r'/\*\*(.*?)\*/', js_text, re.DOTALL):
        is_ns_member = ns_start > 0 and ns_start < m.start() < ns_end
        rest = js_text[m.end():].lstrip(' \t\r\n')

        # Pattern 1: function fnName(params)
        sig = re.match(r'^function\s+(\w+)\s*\(([^)]*)\)', rest)
        # Pattern 2: methodName: function(params) inside var NS = { ... }
        if not sig and is_ns_member:
            sig = re.match(r'^(\w+)\s*:\s*function\s*\(([^)]*)\)', rest)
        # Pattern 3: Prefix.path.method = function(params)
        if not sig:
            sig = re.match(r'^(?:[\w.]+\.)?(\w+)\s*=\s*function\s*\(([^)]*)\)', rest)

        if sig and sig.group(1) not in seen:
            seen.add(sig.group(1))
            params = [p.strip() for p in sig.group(2).split(',') if p.strip()]
            results.append({
                'jsdoc': m.group(0), 'name': sig.group(1), 'params': params,
                'is_ns_member': is_ns_member, 'namespace': ns_name if is_ns_member else None,
            })
    return results
```

If your codebase also mixes in ES6+ arrow functions (including `async` arrows), keep that extraction isolated in a separate parser rather than complicating the ES5 helper above:

```python
# Optional companion helper for ES6+ arrow functions (`const fn = (...) =>`)
def parse_arrow_functions(js_text: str) -> list:
    results, seen = [], set()
    arrow_re = re.compile(
        r'^(?:export\s+)?(?:const|let|var)\s+(\w+)\s*=\s*(?:async\s+)?'
        r'(?:\(([^)]*)\)|(\w+))\s*=>'
    )
    for m in re.finditer(r'/\*\*(.*?)\*/', js_text, re.DOTALL):
        rest = js_text[m.end():].lstrip(' \t\r\n')
        sig = arrow_re.match(rest)
        if sig and sig.group(1) not in seen:
            seen.add(sig.group(1))
            raw_params = sig.group(2) if sig.group(2) is not None else sig.group(3)
            params = [p.strip() for p in raw_params.split(',') if p.strip()]
            results.append({'jsdoc': m.group(0), 'name': sig.group(1), 'params': params})
    return results
```

#### 2. Injecting DocFX UIDs (`inject-frontmatter.js`)

With `"outputFileStrategy": "members"` in `typedoc.json`, TypeDoc emits one Markdown page per exported function (`api-js/controls/dialog/functions/fnShowDialog.md`). `Documentation/_js-api/inject-frontmatter.js` walks every `.md` file, strips TypeDoc's category subdirectories (`functions`, `classes`, `namespaces`, `variables`, etc.), and prepends a dot-separated `uid:` block idempotently so DocFX indexes every JS symbol alongside C# types in `xrefmap.yml`:

```javascript
// Documentation/_js-api/inject-frontmatter.js
const CATEGORY_DIRS = new Set([
  'functions', 'classes', 'interfaces', 'variables',
  'types', 'enumerations', 'namespaces',
]);

function deriveUid(relPath) {
  if (relPath === 'README') return null; // root index replaced by hand-written index.md
  return relPath
    .split('/')
    .filter(p => p !== 'README' && !CATEGORY_DIRS.has(p))
    .join('.');
}

for (const rel of walkMd(apiDir, '')) {
  const relNorm = rel.replace(/\\/g, '/').replace(/\.md$/, '');
  const uid     = deriveUid(relNorm);
  const full    = path.join(apiDir, rel);
  const content = fs.readFileSync(full, 'utf8');

  if (content.startsWith('---\n') || uid === null) continue; // idempotent
  fs.writeFileSync(full, `---\nuid: ${uid}\n---\n\n${content}`);
}
// "controls/dialog/functions/fnShowDialog" -> uid: controls.dialog.fnShowDialog
```

Now any Markdown article or landing table can link directly to a JavaScript module or function with `[controls.dialog](xref:controls.dialog)`, and DocFX validates the link at build time.

#### 3. Upgrading module indexes to match C# class pages (`enrich-module-readmes.js`)

Out of the box, TypeDoc renders each module's `README.md` as a bare bullet list (`- [fnShowDialog](functions/fnShowDialog.md)`). `Documentation/_js-api/enrich-module-readmes.js` parses those lists, opens each linked member `.md` page, extracts its first prose description sentence (stripping inline Markdown links so relative paths do not trigger `InvalidFileLink`), and rewrites each bullet into a `###`-headed section, guarded by an `<!-- enriched -->` marker:

```javascript
// Documentation/_js-api/enrich-module-readmes.js (core extraction & rewrite)
function extractMemberDescription(filePath) {
  if (!fs.existsSync(filePath)) return '';
  let inFm = false, pastFm = false, pastHeading = false;

  for (const raw of fs.readFileSync(filePath, 'utf8').split('\n')) {
    const line = raw.trimEnd();
    if (!pastFm) {
      if (line === '---') { inFm = !inFm; if (!inFm) pastFm = true; }
      continue;
    }
    if (line.startsWith('#')) { pastHeading = true; continue; }
    if (!pastHeading || line === '' || line.startsWith('>') ||
        line.startsWith('Defined in:') || /^[#\-*|`]/.test(line)) continue;
    // Strip inline links [text](url) -> text so relative links never break in parent README
    return line.replace(/\[([^\]]+)\]\([^)]+\)/g, '$1');
  }
  return '';
}

// Inside the section loop (skips files already containing `<!-- enriched -->`):
for (const { display, mdPath } of listItems) {
  const desc = extractMemberDescription(path.join(moduleDir, mdPath));
  outLines.push(`### [${display}](${mdPath})`, '');
  if (desc) outLines.push(desc, '');
}
```

#### 4. Generating folder-grouped navigation and namespace-style overviews (`generate-toc.js`)

Finally, `Documentation/_js-api/generate-toc.js` discovers all 53 module `README.md` files, prepends `toc-api-js.yml`, groups modules by top-level directory (**Controls (22)**, **Editors (1)**, **Handlers (19)**, **Objects (5)**, **Script (6)**), writes `api-js/toc.yml`, and synthesises a `<group>/README.md` overview page mimicking DocFX's C# namespace layout:

```javascript
// Documentation/_js-api/generate-toc.js (group overview + toc.yml builder)
function writeGroupReadme(group, items) {
  const dtLines = items.flatMap(({ uid, leaf, readmePath }) => {
    const desc = extractDescription(readmePath) || 'No description available.';
    return [
      `<dt><a href="xref:${uid}">${cap(leaf)}</a></dt>`,
      `<dd><p>${desc}</p></dd>`,
    ];
  });

  const content = [
    `---`, `uid: ${group}`, `---`, ``,
    `# ${cap(group)}`, ``,
    `<h3 class="section">Modules</h3>`,
    `<dl class="parameters">`,
    ...dtLines,
    `</dl>`, ``,
  ].join('\n');

  fs.mkdirSync(path.join(apiDir, group), { recursive: true });
  fs.writeFileSync(path.join(apiDir, group, 'README.md'), content, 'utf8');
}

// Prepend curated toc-api-js.yml, then emit grouped sections:
for (const [group, items] of [...groups.entries()].sort((a, b) => a[0].localeCompare(b[0]))) {
  writeGroupReadme(group, items);
  tocLines.push(`- name: ${cap(group)}`, `  uid: ${group}`, `  items:`);
  for (const { uid, leaf } of items) {
    tocLines.push(`  - name: ${cap(leaf)}`, `    uid: ${uid}`);
  }
}
fs.writeFileSync(path.join(apiDir, 'toc.yml'), tocLines.join('\n') + '\n');
```

Result: **53 stubs -> 1,008 cross-referenced Markdown pages (76,452 words)** that look and feel native next to the C# API reference.

> [!NOTE]
> **When to use this stub pattern:** The `.ts` stub layer and `sync_stubs.py` exist specifically to bridge TypeDoc's requirement for module-based exports when documenting stable, browser-global ES5 scripts. For an actively refactored ES6+ frontend, skip the dual-file stub maintenance and point TypeDoc straight at native TypeScript or JSDoc-typed ES modules instead.

---

## 5. Stream 3: Converting 70 legacy Word manuals with Pandoc and Lua

Migrating 70 `.docx`/`.doc` manuals (archived in `Documentation/_done_/`) by hand was a non-starter. Running bare [Pandoc](https://pandoc.org/) was not enough either:
- Filenames had German umlauts, spaces, and inconsistent casing.
- Extracting images into one shared folder caused every document's `image1.png` to clobber the last.
- Almost every manual opened with a baked-in Word Table of Contents: sometimes styled with English `"TOC Heading"` / `"TOC 1"`, sometimes German `"Verzeichnisüberschrift"` / `"Verzeichnis 1"`, and sometimes plain bold text followed by internal `#anchor` links.

I built a two-part batch converter: **`Convert-Docs.ps1`** and **`remove-toc.lua`**.

### `Convert-Docs.ps1`: sanitised URLs and isolated media folders

The key trick in `Convert-Docs.ps1` is calling `Push-Location articles` *before* invoking Pandoc so that `--extract-media=images/$SafeBaseName` writes clean relative image links (`images/admin_handbook/media/image1.png`) directly into the output Markdown:

```powershell
function Sanitize-FileName {
    param([string]$FileName)
    $safeName = $FileName.ToLower()
    # Transliterate German umlauts and Eszett before stripping non-ASCII characters
    $safeName = $safeName -replace 'ä', 'ae' -replace 'ö', 'oe' -replace 'ü', 'ue' -replace 'ß', 'ss'
    $safeName = $safeName -replace ' ', '_'
    $safeName = $safeName -replace '[^a-z0-9\-_]', ''
    $safeName = $safeName -replace '_+', '_'
    return $safeName
}

Push-Location -Path "articles"
foreach ($File in $DocxFiles) {
    $SafeBaseName = Sanitize-FileName -FileName $File.BaseName
    $OutputFile   = "$SafeBaseName.md"
    $MediaFolder  = "images/$SafeBaseName"

    & pandoc $File.FullName `
        -o $OutputFile `
        -f docx `
        -t gfm `
        --extract-media=$MediaFolder `
        --wrap=none `
        --lua-filter="..\remove-toc.lua"
}
Pop-Location
```

### `remove-toc.lua`: dual-strategy TOC stripping

Because older Word documents do not reliably preserve `TOC` paragraph styles after years of copy-pasting, this [Pandoc Lua filter](https://pandoc.org/lua-filters.html) combines **style matching** with a **stateful structural detector** that automatically disarms itself once normal prose begins:

```lua
-- remove-toc.lua
local in_toc = true

function Div(el)
  local style = el.attributes and el.attributes['custom-style']
  if style and (style == 'TOC Heading' or style == 'Verzeichnisüberschrift'
     or string.match(style, "^TOC") or string.match(style, "^Verzeichnis")) then
    return {}
  end
  return el
end

function Header(el)
  local style = el.attributes and el.attributes['custom-style']
  if style and (style == 'TOC Heading' or style == 'Verzeichnisüberschrift') then
    return {}
  end
  return el
end

function Para(el)
  local style = el.attributes and el.attributes['custom-style']
  if style and (string.match(style, "^TOC") or string.match(style, "^Verzeichnis")) then
    return {}
  end

  -- Structural fallback: drop bold TOC heading at top of document
  if in_toc and #el.content == 1 and el.content[1].t == "Strong" then
    local first = el.content[1].content[1]
    if first and first.t == "Str" and
       (first.text == "Inhaltsverzeichnis" or first.text == "Table of Contents") then
      return {}
    end
  end

  -- Drop consecutive paragraphs starting with internal #anchor links
  if in_toc and #el.content >= 1 and el.content[1].t == "Link" then
    if el.content[1].target and string.match(el.content[1].target, "^#") then
      return {}
    end
  end

  -- Safety switch: stop stripping as soon as normal body text starts
  if in_toc and #el.content > 0 and el.content[1].t ~= "Link" and el.content[1].t ~= "Strong" then
    in_toc = false
  end
  return el
end
```

One pragmatic DocFX adjustment finished the job: German Word manuals still contained internal cross-reference anchors whose umlaut slugification did not match Markdig's generated heading IDs (`InvalidBookmark`). Rather than manually rewriting 57 legacy bookmarks across 70 converted documents, I tuned DocFX's `rules` block (`"InvalidBookmark": "suggestion"`, `"InvalidCref": "info"`) so genuine broken file links still fail loudly while legacy bookmark noise stays silent. Keep the tradeoff in mind, though: relaxing those rules globally also suppresses warnings in newly authored Markdown files, so greenfield repositories without legacy Word imports are better served leaving them strict.

---

## 6. Streams 4 to 6: meeting minutes, fresh guides, live overviews, and PDFs

Once DocFX's foundation was solid, teams naturally began pouring *every* other kind of institutional knowledge into it.

### Turning 20+ hours of handover videos into an onboarding knowledge base (`minutes/`)

During a 9-month engineering handover, the team recorded **19 Microsoft Teams sessions** covering everything from three-tier caching to deployment checklists and real customer incidents. Those `.mp4` files were effectively write-only archives.

I processed all 19 recordings through an automated [OpenAI Whisper](https://github.com/openai/whisper) transcription and LLM structuring workflow, publishing **41 immutable Markdown files (102,556 words)** under `Documentation/minutes/`:

- **Paired output per session:** Every recording produces a curated **`summary.md`** (attendees, key topics, decisions in `> [!IMPORTANT]`, `> [!NOTE]`, and `> [!TIP]` alerts, embedded Mermaid diagrams, and a visual overview infographic PNG) alongside a timestamped, speaker-attributed **`transcription.md`** (`**Lead Dev [00:07]:** ...`) for exact quote search.
- **Cross-linked onboarding hub (`minutes/index.md`):** Links every session via DocFX `<xref:summary_...>` and `<xref:transcription_...>` tags, backed by a dedicated **`minutes/architecture.md`** pillar (featuring both a non-technical *"self-service restaurant"* analogy for project managers and a three-tier Mermaid diagram for engineers).
- **Acoustic glossary as a cleanup contract (`minutes/glossary.md`):** Automatic speech recognition mangles domain jargon, turning a two-letter domain acronym into *"Bio"*, a service-adapter acronym into *"Boss"*, *"Thumbnails"* into *"Subnails"*, and proper customer names into unrelated everyday nouns. I documented every phonetic error pattern in a structured Markdown table in `minutes/glossary.md`, serving simultaneously as a newcomer's glossary and a machine-readable lookup dictionary for future transcription cleanup passes.

### Fresh guides, codebase deep-dives, and walkthroughs (`articles/`)

New operational and architectural articles are now written directly in Markdown with YAML frontmatter (`uid`, `title`, `summary`) and wired into `articles/toc.yml` by audience (**Consultants**, **Internal Documentation**, **Development**, **Previous Versions**):

- **Customer/Admin How-Tos ([ASD-STE100](https://www.asd-ste100.org/) style):** For example, an IIS hardening and pre-authentication guide written in clear, active, one-step-per-bullet Simplified Technical English, paired with a Mermaid access-control flowchart and 4 numbered, annotated UI screenshots (`images/iis_hardening/`).
- **Diagnostics and operations guides:** Documenting an 8-check *Portal Doctor* health suite and [Serilog](https://serilog.net/) log locations directly alongside the code that implements them.
- **On-demand architecture deep-dives:** Whenever an engineer (or AI assistant) analyses a gnarly legacy subsystem, such as an XML-driven database schema and content import engine, the resulting analysis is saved straight into `articles/` with a Mermaid dataflow diagram instead of vanishing into chat history.
- **Release walkthroughs:** Date-stamped summaries (`2026-10-20_walkthrough.md`) recording multi-component release changes and verification results.

### Integrating legacy intranet overview pages (dual-track migration)

When I decided to host the built DocFX site directly on the internal application server (`http://intranet-app/`), five legacy ASPX pages (`portal_clients`, `portal_demos`, `portal_masters`, `cloud_versions`, `cloud_versions_consultant`) were already living there as flat HTML tables.

Rather than breaking bookmarked URLs *or* leaving those tables unsearchable outside DocFX, I implemented a **Dual-Track Strategy**:
1. **Option A (native searchable pages):** Converted all 5 ASPX tables into clean Markdown tables under *Portals & Environments* (`articles/intranet_*.md`). Suddenly any consultant could search DocFX by customer name, SQL server, portal version, or COM library version in milliseconds.
2. **Option B (preserved fallback links):** Added a bottom sidebar group (*Original Pages (Virtual Paths)*) in `articles/toc.yml` linking directly to the live IIS virtual applications so nothing broke on cutover day.

### Ready-to-enable PDF export (`pdf/`)

I also added [DocFX PDF export](https://dotnet.github.io/docfx/docs/pdf.html) scaffolding: a print-styled HTML cover page (`Documentation/pdf/cover.md`), an aggregated `Documentation/pdf/toc.yml` referencing Articles, `.NET` API, and JS API, and `pdfFileName` / `pdfCoverPage` headers at the top of `articles/toc.yml`:

```html
<!-- Documentation/pdf/cover.md -->
<style>
@media print {
  @page { margin: 0 !important; }
  body { -webkit-print-color-adjust: exact; print-color-adjust: exact; }
}
</style>
<div style="background-color: #17314d; width: 100%; height: 100%; display: flex; flex-direction: column">
  <p style="flex: 1"></p>
  <h1 style="align-self: end; margin: 1rem 2rem; color: #f5f3f0">Enterprise Portal</h1>
</div>
```

```yaml
# Documentation/pdf/toc.yml
order: 200
items:
- name: Articles
  href: ../articles/toc.yml
- name: API Documentation
  href: ../api/toc.yml
- name: JavaScript Reference
  href: ../api-js/toc.yml
```

In `docfx.json`, `"pdf": false` keeps daily HTML builds fast, while flipping one boolean enables offline PDF book generation whenever a customer deliverable needs it.

---

## 7. Customised theming: from lightweight overlays to full Mustache templates

Out of the box, DocFX's `modern` template looks clean, yet unmistakably generic. On an internal enterprise portal it leaves several rough edges: default typography and colours do not match corporate branding, "Improve this Doc" links assume a public GitHub repo, Mermaid diagrams require an external CDN, dense screenshots cannot be zoomed, and TypeDoc conceptual pages do not inherit C# API spacing.

DocFX solves this through a **left-to-right template overlay chain** in `docfx.json` (documented in [DocFX template customisation](https://dotnet.github.io/docfx/docs/template.html)):

```json
"template": [ "default", "modern", "brand" ]
```

Each layer inherits from the previous one and overrides only what it defines. Depending on how far you need to diverge from the stock layout, DocFX theming works cleanly at two distinct levels of depth:

1. **Tier 1 (lightweight CSS/JS overlay):** Leave all `.tmpl` and `.liquid` layouts untouched and hook strictly into `public/main.css` and `public/main.js`. Ideal when you want corporate styling and client-side enhancements with **zero template merge conflicts** across DocFX upgrades.
2. **Tier 2 (full custom Mustache template):** Override primary templates (`*.html.primary.tmpl`) and partials (`partials/*.tmpl.partial`) when your project demands completely bespoke page layouts, frontmatter-driven routing, custom Markdig containers, and tailored pre/post-build asset pipelines.

### Tier 1: Zero-fork CSS and JS overlay (`brand/`)

For the enterprise portal, a minimal 3-file overlay folder sitting alongside `docfx.json` delivered everything needed without forking `modern`:

```text
Documentation/
├── brand/
│   ├── layout/             # Kept empty - no layout fork needed
│   ├── partials/           # Kept empty - zero upgrade drift
│   └── public/
│       ├── main.css        # Auto-loaded by modern template on every page
│       ├── main.js         # Auto-loaded as an ES module; DocFX invokes default.start()
│       └── mermaid.min.js  # 3.3 MB local bundle (zero CDN dependency)
└── images/
    └── brand.png           # Navbar logo & browser favicon
```

Staying strictly inside `public/main.css` and `public/main.js` paid off immediately when upgrading DocFX from `2.78.5` to `2.80.1`: **zero template merge conflicts**.

#### Corporate light/dark tokens, API visual parity, and lightbox CSS (`main.css`)

DocFX's `modern` template is built on Bootstrap 5 and toggles light/dark themes via `[data-bs-theme="light"]` and `[data-bs-theme="dark"]`. The custom `brand/public/main.css` does three things in ~200 lines:

1. **Corporate typography and dual-theme palette:** Applies `Barlow Semi Condensed` with consistent body sizing (`1.05rem`), light weight (`300`), heading weight (`600`), and light/dark surfaces (`#17314d` on `#e5e5e5` light; `#e5e5e5` on `#1e1e1e` dark).
2. **Un-gating C# API styles for TypeDoc pages:** DocFX scopes its crisp `h2.section`, `h3[data-uid]`, and `dl.parameters` rules strictly to `body[data-yaml-mime=ManagedReference/ApiPage]`. Replicating those exact spacing and weight rules onto `article h2`, `article h3`, and `article dl.parameters` makes TypeDoc JavaScript pages visually indistinguishable from C# class pages.
3. **Zoom affordances and fullscreen lightbox styling:** Adds `cursor: zoom-in` hover micro-interactions on both screenshots and `.mermaid` blocks, plus the fullscreen `.img-zoom-overlay` and `.svg-zoom-container` styles:

```css
/* Documentation/brand/public/main.css */
[data-bs-theme="light"] {
  --bs-font-sans-serif: "Barlow Semi Condensed", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --bs-body-font-family: var(--bs-font-sans-serif);
  --bs-body-font-size: 1.05rem;
  --bs-body-font-weight: 300;
  --bs-body-line-height: 1.3;
  --bs-body-color: #17314d;
  --bs-body-bg: #e5e5e5;
  --bs-heading-color: inherit;
}

[data-bs-theme="dark"] {
  --bs-font-sans-serif: "Barlow Semi Condensed", system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  --bs-body-font-family: var(--bs-font-sans-serif);
  --bs-body-font-size: 1.05rem;
  --bs-body-font-weight: 300;
  --bs-body-line-height: 1.3;
  --bs-body-color: #e5e5e5;
  --bs-body-bg: #1e1e1e;
  --bs-heading-color: inherit;
}

/* Mirrors DocFX's ManagedReference/ApiPage spacing for conceptual TypeDoc Markdown pages */
article h2, article h2.section { margin-top: 3rem; }
article h3 { font-weight: 400; margin-top: 3rem; padding-bottom: 5px; }
article h2 + h3 { margin-top: 1rem; }
article dl > dt { font-weight: 400; }
article dl > dd { margin-left: 1rem; }
article dl.parameters > dt { margin: 1em 0; }
article dl.parameters > dt > code { margin-right: 0.2em; font-size: 1em; }

/* Zoom affordances for Mermaid diagrams & article screenshots */
.mermaid { cursor: zoom-in !important; transition: transform 0.15s ease, box-shadow 0.15s ease; border-radius: 8px; }
.mermaid:hover { transform: translateY(-2px); box-shadow: 0 10px 25px rgba(0, 0, 0, 0.08); }
article img { cursor: zoom-in; transition: filter 0.15s ease, transform 0.15s ease, box-shadow 0.15s ease; border-radius: 6px; }
article img:hover { filter: brightness(0.97); box-shadow: 0 4px 15px rgba(0, 0, 0, 0.12); transform: translateY(-1px); }

/* Fullscreen lightbox overlay (images + cloned Mermaid SVGs) */
.img-zoom-overlay {
  position: fixed; top: 0; left: 0; width: 100%; height: 100%;
  background-color: rgba(15, 17, 23, 0.92);
  display: flex; align-items: center; justify-content: center;
  z-index: 10000; cursor: zoom-out; opacity: 0; pointer-events: none;
  transition: opacity 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}
.img-zoom-overlay.active { opacity: 1; pointer-events: auto; }
.img-zoom-overlay img { max-width: 90%; max-height: 90%; border-radius: 8px; box-shadow: 0 15px 50px rgba(0, 0, 0, 0.6); }
.svg-zoom-container {
  width: 90%; height: 90%; background: #ffffff; padding: 30px; border-radius: 12px;
  display: flex; align-items: center; justify-content: center; box-sizing: border-box; overflow: hidden; cursor: zoom-out;
}
.svg-zoom-container svg { display: block; width: 100%; height: 100%; max-width: 100%; max-height: 100%; }
.svg-zoom-container .mermaid {
  cursor: zoom-out !important; transform: none !important; box-shadow: none !important;
  background: transparent !important; width: 100%; height: 100%;
  display: flex; align-items: center; justify-content: center;
}
```

#### Consolidating theme hooks: dynamic footer, air-gapped Mermaid, and lightbox (`main.js`)

Originally, the custom template only handled the dynamic copyright footer and JS API CSS. When the onboarding `minutes/` stream arrived with its own separate CSS and JS for offline [Mermaid](https://github.com/mermaid-js/mermaid) diagrams and an SVG/image lightbox, I ran into a subtle DocFX constraint: the `modern` template only auto-loads `public/main.css` and `public/main.js`.

Merging everything into a single **`async start()`** export inside `brand/public/main.js` turned out to be a huge win: **every** page across articles, onboarding minutes, and API docs gained offline Mermaid rendering and click-to-zoom lightbox support automatically:

```javascript
// Documentation/brand/public/main.js
function loadScript(url) {
  return new Promise((resolve, reject) => {
    const script = document.createElement('script');
    script.src = url;
    script.onload = resolve;
    script.onerror = reject;
    document.head.appendChild(script);
  });
}

export default {
  start: async () => {
    // 1. Dynamic copyright footer wrapping configured _appFooter
    const footerFill = document.querySelector('footer .flex-fill');
    if (footerFill) {
      const originalFooterHtml = footerFill.innerHTML;
      const appName = document.querySelector('.navbar-brand')?.innerText.trim() || '';
      footerFill.innerHTML = `&copy; 2007-${new Date().getFullYear()} ${appName}. All rights reserved.<br/>${originalFooterHtml}`;
    }

    // 2. Offline Mermaid engine (lazy-loaded only on pages containing diagrams; zero CDN dependency)
    const codeBlocks = document.querySelectorAll('pre code.lang-mermaid');
    if (codeBlocks.length > 0) {
      const mermaidUrl = new URL('./mermaid.min.js', import.meta.url).href;
      try {
        if (!window.mermaid) await loadScript(mermaidUrl);
        codeBlocks.forEach(codeBlock => {
          const div = document.createElement('div');
          div.className = 'mermaid';
          div.textContent = codeBlock.textContent;
          codeBlock.parentNode.parentNode.replaceChild(div, codeBlock.parentNode);
        });
        // Use 'strict' by default; only switch to 'loose' if trusted internal diagrams require clickable HTML links
        window.mermaid.initialize({ startOnLoad: false, theme: 'neutral', securityLevel: 'strict' });
        if (typeof window.mermaid.run === 'function') {
          await window.mermaid.run();
        } else if (typeof window.mermaid.init === 'function') {
          window.mermaid.init(undefined, '.mermaid');
        }
      } catch (e) {
        console.error('Failed to load or initialise Mermaid diagram engine:', e);
      }
    }

    // 3. Lightbox overlay (click or Escape to close; supports both images and cloned Mermaid SVGs)
    let overlay = document.querySelector('.img-zoom-overlay');
    let zoomedImg, zoomedSvgContainer;
    if (!overlay) {
      overlay = document.createElement('div');
      overlay.className = 'img-zoom-overlay';

      zoomedImg = document.createElement('img');
      overlay.appendChild(zoomedImg);

      zoomedSvgContainer = document.createElement('div');
      zoomedSvgContainer.className = 'svg-zoom-container';
      zoomedSvgContainer.style.display = 'none';
      overlay.appendChild(zoomedSvgContainer);

      document.body.appendChild(overlay);
      overlay.addEventListener('click', () => overlay.classList.remove('active'));
      document.addEventListener('keydown', e => {
        if (e.key === 'Escape') overlay.classList.remove('active');
      });
    } else {
      zoomedImg = overlay.querySelector('img');
      zoomedSvgContainer = overlay.querySelector('.svg-zoom-container');
    }

    document.querySelectorAll('article img').forEach(img => {
      img.addEventListener('click', function (e) {
        e.preventDefault();   // critical: stops parent <a> from also opening a new tab
        e.stopPropagation();
        zoomedSvgContainer.style.display = 'none';
        zoomedSvgContainer.innerHTML = '';
        zoomedImg.style.display = 'block';
        zoomedImg.src = this.src;
        zoomedImg.alt = this.alt || 'Zoomed Image';
        overlay.classList.add('active');
      });
    });

    const article = document.querySelector('article');
    if (article) {
      article.addEventListener('click', e => {
        const svg = e.target.closest('.mermaid')?.querySelector('svg');
        if (!svg) return;
        zoomedImg.style.display = 'none';
        zoomedImg.src = '';
        zoomedSvgContainer.style.display = 'flex';

        const clonedSvg = svg.cloneNode(true);
        clonedSvg.removeAttribute('width');
        clonedSvg.removeAttribute('height');
        Object.assign(clonedSvg.style, { width: '100%', height: '100%', maxWidth: '100%', maxHeight: '100%' });

        // Re-wrap in div.mermaid to preserve Mermaid's scoped CSS selectors
        const wrapper = document.createElement('div');
        wrapper.className = 'mermaid';
        wrapper.appendChild(clonedSvg);

        zoomedSvgContainer.innerHTML = '';
        zoomedSvgContainer.appendChild(wrapper);
        overlay.classList.add('active');
      });
    }
  }
};
```

### Tier 2: Full custom Mustache templates and asset pipelines (`ghostfx`)

When a CSS/JS overlay is no longer enough - for instance, when you need multiple distinct page layouts, custom HTML structure, or rich metadata-driven chrome - DocFX's Mustache template engine lets you replace layouts and partials cleanly while keeping the exact same build pipeline.

My open-source [GhostFx](https://github.com/jochenkirstaetter/ghostfx) theme (`"template": ["default", "modern", "ghostfx"]`) illustrates how far that second tier can go, pairing custom Mustache partials with Python pre- and post-build scripts:

```mermaid
flowchart LR
    A["Markdown Sources<br/><i>(YAML Frontmatter + Media)</i>"] --> B["Pre-Build Python<br/><i>Index, Tags, WebP/OG/QR, Audio</i>"]
    B --> C["docfx build<br/><i>default / modern / ghostfx</i>"]
    C --> D["Post-Build Python<br/><i>Clean raw/*.md + Git Guardrail</i>"]
    D --> E["Static Site Output<br/><i>(_site/ + Service Worker)</i>"]
```

Key theming capabilities unlocked at this tier:

- **Frontmatter-driven multi-layout routing (`conceptual.html.primary.tmpl`):** A single Mustache dispatcher inspects YAML frontmatter flags (`isHome`, `isPost`, `isPage`, `isTagPage`, `isTagsIndexPage`, `isAuthorPage`, `isErrorPage`) and routes each Markdown document to a dedicated layout partial (`post_layout`, `index_layout`, `tag_layout`, `author_layout`, `error_layout`).
- **Custom Markdig containers and alert mappings (`docfx.json`):** Enabling `customcontainers`, `diagrams`, `emphasisextras`, `abbreviations`, `medialinks`, `autolinks`, `yaml`, and `emojis` alongside custom alert classes (`GRID`, `STRIP`, `GALLERY`) lets authors compose responsive image grids (`::: grid`), horizontal scroll-snap strips (`::: strip`), and lightbox galleries (`::: gallery`) directly in Markdown:
  ```json
  "markdownEngineProperties": {
    "markdigExtensions": [
      "customcontainers", "diagrams", "emphasisextras",
      "abbreviations", "medialinks", "autolinks", "yaml", "emojis"
    ],
    "alerts": {
      "GRID": "grid alert-grid",
      "STRIP": "strip alert-strip",
      "GALLERY": "gallery alert-gallery"
    }
  }
  ```
- **Pre- and post-build automation around `docfx build`:**
  - Index and taxonomy generators (`generate-index.py`, `generate-tags.py`) compile landing feeds and tag archive pages straight from frontmatter.
  - Asset pipelines (`manage-hero-assets.py`, `qr_generator.py`) produce responsive WebP variants (`w300`–`w2000`) and offline 1200×630 Open Graph preview cards with frosted-glass plates and Level H QR codes (covered in [Mastering the Matrix: Elegant QR Code Generation](xref:mastering-the-matrix-qr-code-generation)).
  - Post-build scripts (`generate-clean-markdown.py`) emit frontmatter-stripped `.md` files into `_site/raw/` for client-side `[ View Markdown ]` and `[ Copy Markdown ]` actions (`markdown-actions.tmpl.partial`), while `generate-audio.py` prepares offline [Piper TTS](https://github.com/OHF-Voice/piper1-gpl) narration surfaced via `audio-player.tmpl.partial`.
  - Pre-deploy checks (`check-clean-posts.py`) enforce clean Git state and stamp `_assetVersion` into `docfx.json` and the Service Worker (`sw-v1.js`).
- **Modular client-side partials:** Keyboard-driven search (`Ctrl+K` via `search-modal.tmpl.partial`), interactive QR modals (`qr-modal.tmpl.partial`), Open Graph / Twitter / JSON-LD Schema metadata, and custom [Highlight.js](https://highlightjs.org/) grammars (e.g. Visual FoxPro via `vfp-syntax.tmpl.partial`), orchestrated alongside the publishing workflow I described in [From Solo Blogger to Editorial Board](xref:assembling-an-ai-publishing-agency).

The takeaway is choosing the lightest tier that fits your project: start with a zero-fork `public/main.css` + `public/main.js` overlay for low-maintenance upgrades, and step up to custom Mustache templates only when structural layout control genuinely pays off.

---

## 8. Integrating DocFX into the build, developer workflow, and static hosting

Documentation rots the instant building it requires remembering a five-command ritual. I wired the enterprise pipeline into three layers so both CI/MSBuild and developers get a frictionless experience.

### Pinned local tools (`.config/dotnet-tools.json`)

DocFX is never installed globally. Every repository pins its exact version in `.config/dotnet-tools.json`:

```json
{
  "version": 1,
  "isRoot": true,
  "tools": {
    "docfx": {
      "version": "2.80.1",
      "commands": [ "docfx" ],
      "rollForward": false
    }
  }
}
```

### MSBuild targets (`Scripts/Build.proj`) and bonus release minification

In `Scripts/Build.proj`, I wired documentation directly into the MSBuild automation alongside `Restore` and Release packaging, degrading gracefully whenever Node.js is not installed on a C#-only build machine:

```xml
<!-- Scripts/Build.proj (documentation & minification targets) -->
<Target Name="CleanJsApiDocs" DependsOnTargets="Initialization">
  <RemoveDir Directories="$(SourceRootPath)Documentation\api-js" />
</Target>

<Target Name="CleanDocs" DependsOnTargets="Initialization;CleanJsApiDocs">
  <RemoveDir Directories="$(SourceRootPath)Documentation\_site" />
</Target>

<Target Name="BuildJsApiDocs" DependsOnTargets="Initialization">
  <Exec Command="npm --version" IgnoreExitCode="true"
        StandardOutputImportance="Low" StandardErrorImportance="Low">
    <Output TaskParameter="ExitCode" PropertyName="_NpmExitCode" />
  </Exec>
  <PropertyGroup>
    <_NpmAvailable Condition="'$(_NpmExitCode)' == '0'">true</_NpmAvailable>
    <_NpmAvailable Condition="'$(_NpmAvailable)' == ''">false</_NpmAvailable>
  </PropertyGroup>

  <Exec Condition="'$(_NpmAvailable)' == 'true'"
        Command="npm run build-docs"
        WorkingDirectory="$(SourceRootPath)Documentation\_js-api" />

  <Copy Condition="'$(_NpmAvailable)' == 'true' And Exists('$(SourceRootPath)Documentation\index-api-js.md')"
        SourceFiles="$(SourceRootPath)Documentation\index-api-js.md"
        DestinationFiles="$(SourceRootPath)Documentation\api-js\index.md" />
</Target>

<Target Name="BuildDocs" DependsOnTargets="Initialization;BuildJsApiDocs">
  <Exec Command="dotnet tool run docfx metadata" WorkingDirectory="$(SourceRootPath)Documentation" />
  <Exec Command="powershell -NonInteractive -File &quot;$(SourceRootPath)Scripts\InjectApiTocIndex.ps1&quot; -DocRoot &quot;$(SourceRootPath)Documentation&quot;" />
  <Exec Command="dotnet tool run docfx build" WorkingDirectory="$(SourceRootPath)Documentation" />
</Target>

<!-- Bonus: reuse Terser from Documentation\_js-api to strip JSDoc & minify deployed Release JS -->
<Target Name="MinifyJs" AfterTargets="Build"
        Condition="'$(Configuration)' == 'Release' And '$(OutputPath)' != ''">
  <PropertyGroup>
    <_TerserExe>$(SourceRootPath)Documentation\_js-api\node_modules\.bin\terser.cmd</_TerserExe>
    <_JsScriptDir>$(PortalWebOutputDir)\Script</_JsScriptDir>
  </PropertyGroup>
  <ItemGroup Condition="Exists('$(_TerserExe)') And Exists('$(_JsScriptDir)')">
    <JsFilesToMinify Include="$(_JsScriptDir)\**\*.js" />
  </ItemGroup>
  <!-- mangle=false preserves global function names referenced by ASPX onclick handlers -->
  <Exec Condition="Exists('$(_TerserExe)') And '@(JsFilesToMinify)' != ''"
        Command="&quot;$(_TerserExe)&quot; &quot;%(JsFilesToMinify.Identity)&quot; --compress --output &quot;%(JsFilesToMinify.Identity)&quot;" />
</Target>
```

Writing rich JSDoc comments across all 53 JavaScript files while minifying with [Terser](https://terser.org/) during Release builds actually shipped *smaller* JS payloads to production. One caveat to keep in mind: because `Condition="Exists('$(_TerserExe)')"` silently skips minification when `Documentation/_js-api/node_modules` is absent on a clean build agent, CI pipelines should always run `Restore` before Release packaging.

### The PowerShell "Makefile" (`Make.ps1`) and safe clean scripts

For day-to-day engineering, `Make.ps1` at the repo root wraps MSBuild, `dotnet`, TypeDoc, and DocFX into composable tasks (saved with UTF-8 BOM for Windows PowerShell 5.1 compatibility).

Three details make it resilient on real developer laptops:
1. **Self-healing Node/npm discovery (`Ensure-NodeOnPath`):** Falls back to NVM folders and Visual Studio's bundled NodeJs runtime if `PATH` breaks. Rather than assuming a single Visual Studio edition (`Professional`), it queries [`vswhere.exe`](https://github.com/microsoft/vswhere) so `Community`, `Enterprise`, and `BuildTools` installations are discovered automatically (with manual edition paths as a final fallback).
2. **Deep `node_modules` integrity checks (`Test-JsApiModulesHealthy`):** Verifies actual CLI scripts inside `bin/` instead of blindly trusting `Test-Path node_modules`.
3. **Timestamp-aware `serve-docs` (`Invoke-ServeDocs`):** Rebuilds `_site/` only when an article, TOC, or config file is newer than `_site/index.html`, then launches `dotnet docfx serve --port 8080`.

```powershell
# Make.ps1 (self-healing JS toolchain + smart serve-docs excerpts)
function Ensure-NodeOnPath {
    if (Get-Command 'npm' -ErrorAction SilentlyContinue) { return }
    $candidates = @('C:\nvm4w\nodejs', 'C:\Program Files\nodejs')

    # Discover Visual Studio's bundled NodeJs across Community, Professional, Enterprise, and BuildTools
    $vswhere = Join-Path ${env:ProgramFiles(x86)} 'Microsoft Visual Studio\Installer\vswhere.exe'
    if (Test-Path $vswhere) {
        $vsPaths = & $vswhere -products * -sort -property installationPath
        foreach ($vs in $vsPaths) {
            $candidates += Join-Path $vs 'MSBuild\Microsoft\VisualStudio\NodeJs'
        }
    }
    # Optional fallback if vswhere is absent (adjust edition as needed)
    $candidates += 'C:\Program Files\Microsoft Visual Studio\2022\Professional\MSBuild\Microsoft\VisualStudio\NodeJs'

    if (Test-Path 'C:\ProgramData\nvm') {
        $nvmDirs = Get-ChildItem 'C:\ProgramData\nvm' -Directory -Filter 'v*' |
            Sort-Object Name -Descending | Select-Object -ExpandProperty FullName
        $candidates = @($nvmDirs) + $candidates
    }
    foreach ($dir in $candidates) {
        if ($dir -and (Test-Path (Join-Path $dir 'npm.cmd')) -and (Test-Path (Join-Path $dir 'node.exe'))) {
            $env:PATH = "$dir;$env:PATH"; return
        }
    }
}

function Test-JsApiModulesHealthy {
    $jsApiDir = Join-Path $Root 'Documentation\_js-api'
    foreach ($p in @(
        (Join-Path $jsApiDir 'node_modules\typedoc\bin\typedoc'),
        (Join-Path $jsApiDir 'node_modules\terser\bin\terser'),
        (Join-Path $jsApiDir 'node_modules\typescript\bin\tsc')
    )) { if (-not (Test-Path $p)) { return $false } }
    return $true
}

function Invoke-ServeDocs {
    # ... auto-generates missing api-js/ or api/ if absent ...
    $siteIndex = Join-Path $DocSite 'index.html'
    if (-not $needsRebuild -and (Test-Path $siteIndex)) {
        $siteTime = (Get-Item $siteIndex).LastWriteTimeUtc
        $srcFiles = @(Get-ChildItem (Join-Path $Root 'Documentation') -File)
        foreach ($sub in @('articles', 'minutes', 'pdf')) {
            $subPath = Join-Path $Root "Documentation\$sub"
            if (Test-Path $subPath) { $srcFiles += Get-ChildItem $subPath -Recurse -File }
        }
        $newer = $srcFiles |
            Where-Object { $_.Extension -in @('.md', '.yml', '.json') -and $_.LastWriteTimeUtc -gt $siteTime } |
            Select-Object -First 1
        if ($newer) { $needsRebuild = $true }
    }
    if ($needsRebuild -or -not (Test-Path $siteIndex)) {
        dotnet docfx build $DocfxJson
    }
    dotnet docfx serve $DocSite --port 8080
}
```

And both clean scripts explicitly guard `\node_modules\` so recursive `bin`/`obj` cleanup never silently guts `typedoc/bin` or `terser/bin` again:

```powershell
# Clean-Solution.ps1
Get-ChildItem -Path . -Include bin,obj -Recurse -Directory |
    Where-Object { $_.FullName -notmatch '\\node_modules\\' } |
    ForEach-Object { Remove-Item -Path $_.FullName -Recurse -Force }
```

```bat
:: Clean-Solution.bat
@echo off
FOR /d /r . %%d IN (bin,obj) DO (
    IF EXIST "%%d" (
        echo "%%d" | findstr /i "\\node_modules\\" >nul
        IF ERRORLEVEL 1 rd /s /q "%%d"
    )
)
IF EXIST "Documentation\_site"  rd /s /q "Documentation\_site"
IF EXIST "Documentation\api"    rd /s /q "Documentation\api"
IF EXIST "Documentation\api-js" rd /s /q "Documentation\api-js"
```

Finally, `.\Make.ps1 release` (`clean -> restore -> build Release -> deploy -> setup`) intentionally skips docs to keep installer builds fast, while chaining `.\Make.ps1 docs release` or `.\Make.ps1 docs serve-docs` works smoothly.

### Version control hygiene and static hosting

- **Ignore generated trees:** `.tfignore` / `.gitignore` excludes `api/`, `api-js/`, `_site/`, `_js-api/node_modules/`, and the archived `_done_/` Word folder, while tracking `docfx.json`, `toc*.yml`, `index*.md`, `articles/`, `minutes/`, `brand/`, `pdf/`, helper scripts, and `_js-api/*.ts` stubs.
- **Publish `_site/` to any static web server:** Because DocFX emits plain HTML, CSS, JavaScript, and a client-side JSON search index, it carries zero server-side runtime dependencies. You can deploy `_site/` to [GitHub Pages](https://pages.github.com/), Azure Static Web Apps, Firebase Hosting (which serves this site), Cloudflare Pages, Nginx, Apache, or an internal IIS server.
- **Intranet example - deploying `_site/` as an IIS root (`http://intranet-app/`):** On Windows intranets, pointing the IIS default site root from `C:\inetpub\wwwroot` to `C:\Data\Docs` served DocFX immediately, *until* I checked child virtual applications hosted under the same site (like `/cloud_versions`), which suddenly threw HTTP 404 / ASP.NET Event 1185 (Event code 4011: unhandled access exception). The culprit: the child application pools (`IIS APPPOOL\CloudApp`) lacked Read/Execute traversal permissions on the new parent directory. One language-independent [well-known SID](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers) ACL fix resolved it permanently:
  ```powershell
  # *S-1-5-32-568 = BUILTIN\IIS_IUSRS (works on both German and English Windows Server)
  icacls "C:\Data" /grant "*S-1-5-32-568:(RX)"
  icacls "C:\Data\Docs" /grant "*S-1-5-32-568:(OI)(CI)(RX)"
  ```

---

## 9. Nine real-world battle scars (so you do not hit them)

Every mature pipeline leaves scars. These nine lessons from the build-out saved me hours once codified:

| # | What broke | Root cause | Permanent fix |
|---|---|---|---|
| **1** | **Sidebar showed only 1 assembly** while search found all 19 | Two `metadata` groups shared `"output": "api"`; the second overwrote `api/toc.yml`. | Use a **single metadata group**; let DocFX resolve each project's TFM natively. |
| **2** | **Legacy Web Forms projects yielded 0 YAML files** | Roslyn/`dotnet` MSBuild crashes on legacy `System.Web` `.csproj`; `exclude: ["**/bin/**"]` blocked the `.dll` fallback. | Emit `<DocumentationFile>` via VS MSBuild, point `docfx.json` at the compiled `.dll`s, and exclude only `**/obj/**`. |
| **3** | **`**/*.csproj` hit `TooManyWarnings`** | Broad wildcard scanned reports, packages, and root files, logging *"Skip unsupported file"*. | Use explicit per-layer globs (`Engine/**/*.csproj`, `Domain/**/*.csproj`, etc.). |
| **4** | **`clean` broke `api/index.md` links** | Deleting generated `api/` wiped the hand-authored landing page. | Store `index-api.md` and `index-api-js.md` at `Documentation/` root and copy before build. |
| **5** | **`Make.ps1 docs` broke after `Clean-Solution.bat`** | `FOR /d /r . %%d IN (bin,obj)` deleted `node_modules\typedoc\bin` while leaving `.package-lock.json` behind, tricking `npm install` into saying *"up to date"*. | Exclude `\node_modules\` in both `.bat` and `.ps1` clean scripts and add `Test-JsApiModulesHealthy`. |
| **6** | **`npm` vanished after an `nvm-windows` upgrade** | Unattended v1-to-v2 migration stripped `NVM_SYMLINK` from `PATH`. | Added `Ensure-NodeOnPath` with fallback to NVM folders and Visual Studio's bundled NodeJs. |
| **7** | **AI XML-doc agents broke compilation** | Parallel agents clearing 7,366 warnings occasionally deleted opening `{` braces, put `<param>` tags above private fields (`CS1572`), or left unescaped `&`/`<`/`>` (`CS1570`). | Enforce a strict *"edit `///` lines only"* guardrail and run `--no-incremental` Release builds immediately after batch runs. |
| **8** | **Clicking a screenshot opened lightbox *and* a new tab** | Image click handler lacked `e.preventDefault()`, letting clicks bubble to wrapping `<a>` tags. | Call `e.preventDefault()` and `e.stopPropagation()` in the lightbox click listener. |
| **9** | **Mermaid diagrams failed to parse** | Unquoted XML-like labels (`<Tables>`, `<ContentObjects>`) were parsed as HTML tags. | Always quote Mermaid node labels (`A["..."]`) and replace `<Tag>` with `(Tag)`. |

---

## 10. By the numbers: before vs after

Across the primary web solution (`Portal`) and the first replicated companion repo (`SchemaSync`), the shift from static binaries to a build-integrated DocFX platform looked like this:

| Metric | Baseline (`Portal` + `Tools`) | After (`Portal` + `SchemaSync`) |
|---|---:|---:|
| **Documentation platform** | None (3 static binary files: 1 `.vsd`, 2 `.docx`) | **2 live DocFX portals** (+ **3rd** in `CoreComponents`) |
| **Built searchable HTML pages** | 0 | **3,101 HTML pages** (`2,612` Portal + `489` SchemaSync; up to `5,478` total files with full Web Forms DLLs) |
| **C# `///` XML doc lines** | ~55,692 (7,366 compiler warnings) | **94,016 lines (+68.8%)**, **0 XML doc warnings** |
| **.NET API reference (`api/`)** | 0 | **1,954 YAML pages** (`1,479` Portal + `475` SchemaSync) |
| **JavaScript API (`api-js/`)** | 0 | **53 TS stubs -> 1,008 MD pages** (**900+ functions**, **+211% JSDoc**) |
| **Legacy Word manuals migrated** | 70 scattered `.doc`/`.docx` files | **70 converted** via Pandoc + Lua -> **75 articles + 1,654 images** |
| **Handover videos unlocked** | 20+ hours of unsearchable `.mp4` | **19 sessions -> 41 MD files (102,556 words)** + **19 infographics** + **6 Mermaid diagrams** |
| **Total authored & converted prose** | 0 Markdown files | **133 Markdown files (~226,274 words, 1,677 images)** |

For context on effort: I estimated that doing the XML documentation sweep, DocFX setup, and TypeDoc JavaScript pipeline manually would have taken a senior `.NET` engineer roughly **420–615 hours** on its own (out of ~900 hours for the broader solution modernisation). Pairing clear architectural guardrails with AI coding agents compressed the entire modernisation - build, tests, logging, *and* documentation - into roughly **20–25 hours of wall-clock time**, while leaving human review firmly in charge of architecture, verification, and edge-case recovery.

A fair question is whether generating tens of thousands of `///` lines with AI risks comment drift or boilerplate. My pragmatic stance is straightforward: having a searchable, structured documentation baseline is vastly better than having none at all, which is why the initial automated sweep was worth doing. From there, preventing drift is baked directly into the repository's `AGENTS.md` instructions, requiring every subsequent code change or milestone to update affected XML comments, Markdown articles, and DocFX output alongside the implementation.

---

## 11. Scaling the blueprint and what comes next

The real proof that a documentation setup works is how smoothly it spreads to other repositories:

- **Repository #2 (`SchemaSync` - `.NET 10` WPF tool):** In a single afternoon, I pinned DocFX in `.config/dotnet-tools.json`, configured `docfx.json` (excluding third-party libraries), wrote 10 deep-dive conceptual articles covering its three-way merge engine and database adapters, and shipped **489 HTML pages with 0 warnings**, then wrote *"update Markdown articles and regenerate DocFX after milestones"* directly into `AGENTS.md`.
- **Repository #3 (`CoreComponents` - shared `.NET` interop & service suite):** I replicated the exact XML-doc-zero-warnings sweep (using 4 parallel subagents), `docfx.json` (including a legacy Office Add-in `.dll`), and `Make.ps1 docs` / `serve-docs`.
- **Next-generation 6-stream roadmap (`CoreComponents`):** That third repository is now evolving into a **6-stream unified DocFX portal**, proving how far DocFX can stretch as a central engineering hub:
  1. **C# API (`api/`)**: `dotnet docfx metadata` (`apiPage`, zero `CS1591` warnings)
  2. **REST / OpenAPI (`api-rest/`)**: build-time `openapi.json` via [ASP.NET Core OpenAPI (`Microsoft.Extensions.ApiDescription.Server`)](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/openapi/aspnetcore-openapi) + statically bundled [Scalar](https://github.com/scalar/scalar) viewer
  3. **gRPC & Named Pipes IPC (`api-grpc/`)**: [`protoc-gen-doc`](https://github.com/pseudomuto/protoc-gen-doc) Markdown + JSON-RPC 2.0 catalogue
  4. **TypeScript Add-in (`api-ts/`)**: `typedoc` + `typedoc-plugin-markdown` (reusing the exact `api-js` pattern)
  5. **Legacy Desktop Scripting Reference (`api-legacy/`)**: a custom Windows-1252-aware PowerShell parser extracting ~848 routines and 181 globals into `uid:`-annotated Markdown + `toc.yml`
  6. **ADRs, Specifications & Customer Admin Guides (`adrs/`, `specs/`, `guides/`)**: hand-authored Markdown with Mermaid diagrams and GitHub-style alerts

---

## Key takeaways

1. **Treat DocFX as a static publishing compiler:** Feed it small, idempotent pre-processors (Pandoc + Lua, TypeDoc + Node post-processors, Whisper + glossary tables, PowerShell ToC injectors, or Python blog scripts) rather than forcing every source into one manual workflow.
2. **Keep curated assets outside generated folders:** Store `index-api.md` and `toc-api.yml` at the documentation root so `clean` and `docfx metadata` never wipe your hand-crafted navigation.
3. **Choose the right template depth:** Use a 3-file `modern` overlay (`main.css`, `main.js`, offline `mermaid.min.js`) for zero-friction upgrades in enterprise portals, or layer full Mustache templates like `ghostfx` when you need bespoke publishing layouts.
4. **Harden the developer workflow:** Pin DocFX in `.config/dotnet-tools.json`, guard `\node_modules\` in clean scripts, and wire `docs` / `serve-docs` into MSBuild and PowerShell so building docs stays a one-liner.

### Further reading & references

**DocFX & .NET platform**
- [2026 C# Advent Calendar](https://csadvent.christmas)
- [DocFX Official Documentation](https://dotnet.github.io/docfx/) & [GitHub Repository (`dotnet/docfx`)](https://github.com/dotnet/docfx)
- [DocFX .NET API Documentation](https://dotnet.github.io/docfx/docs/dotnet-api-docs.html), [Markdown / DFM](https://dotnet.github.io/docfx/docs/markdown.html), [Template Customisation](https://dotnet.github.io/docfx/docs/template.html), and [PDF Export](https://dotnet.github.io/docfx/docs/pdf.html)
- [MSBuild `Directory.Build.props` (`Customize your build`)](https://learn.microsoft.com/en-us/visualstudio/msbuild/customize-by-directory)
- [`.NET` Local Tools (`dotnet-tools.json`)](https://learn.microsoft.com/en-us/dotnet/core/tools/local-tools-how-to-use) & [`vswhere`](https://github.com/microsoft/vswhere)
- [Windows Well-Known Security Identifiers (`S-1-5-32-568`)](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/understand-security-identifiers)

**Conversion, theming & publishing toolchains**
- [Markdig](https://github.com/xoofx/markdig), [Mermaid](https://github.com/mermaid-js/mermaid), and [Highlight.js](https://highlightjs.org/)
- [TypeDoc](https://typedoc.org/), [`typedoc-plugin-markdown`](https://typedoc-plugin-markdown.org/), [`typedoc-plugin-frontmatter`](https://typedoc-plugin-markdown.org/plugins/frontmatter), and [Terser](https://terser.org/)
- [Pandoc](https://pandoc.org/) & [Pandoc Lua Filters](https://pandoc.org/lua-filters.html)
- [OpenAI Whisper](https://github.com/openai/whisper), [Serilog](https://serilog.net/), [ASD-STE100](https://www.asd-ste100.org/), and [Piper TTS (`OHF-Voice/piper1-gpl`)](https://github.com/OHF-Voice/piper1-gpl)
- [GhostFx - Custom DocFX Mustache Theme Ecosystem](https://github.com/jochenkirstaetter/ghostfx)

**Next-generation roadmap**
- [ASP.NET Core OpenAPI Build-Time Generation](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/openapi/aspnetcore-openapi)
- [Scalar OpenAPI Reference Viewer](https://github.com/scalar/scalar)
- [`protoc-gen-doc` (Protocol Buffers Documentation Generator)](https://github.com/pseudomuto/protoc-gen-doc)

---

## Join the conversation

How far have you pushed DocFX beyond C# XML comments in your projects? Have you bridged legacy Word docs, JavaScript, or custom static publishing pipelines into a single docs-as-code portal?

Let me know your thoughts on [X (@JKirstaetter)](https://x.com/JKirstaetter), connect on [BlueSky (@jochen.kirstaetter.name)](https://bsky.app/profile/jochen.kirstaetter.name), find me on [Mastodon (@JKirstaetter)](https://mastodon.social/@JKirstaetter), or subscribe to the [RSS Feed](https://jochen.kirstaetter.name/rss/).

---

<small>Picture credits: AI-generated hero visual produced with Nano Banana, styled in modern technical editorial illustration.</small>
