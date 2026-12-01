# 11. 3D Printing

**In short:** You send photos and measurements. Claude designs the part **inside the worker sandbox**, checks it, and slices it for the **Bambu Lab P1S** with locked profiles. Fixed code checks the G-code. **You** open the file in Bambu Studio and start the print. The Spark never has the printer's access code and can't reach the printer.

---

## 11.1 The flow

```mermaid
flowchart LR
    A["📱 Photos +<br/>caliper measurements"] --> B["🧰 Worker sandbox<br/>Claude designs"]
    B --> C["✅ Model checks<br/>watertight · preview PNG"]
    C --> D["🔪 OrcaSlicer CLI<br/>locked P1S profiles"]
    D --> E["🛡️ G-code check<br/>(fixed code)"]
    E --> F[("/workspace/prints/<br/>file + summary")]
    F --> G["💻 You: Bambu Studio<br/>on your Mac"]
    G --> H["🖨️ P1S"]

    style E fill:#fff3cd,stroke:#b8860b
    style G fill:#e3f2fd,stroke:#1565c0
```

| Step | Who | Where |
|---|---|---|
| Photos and measurements | You | iPhone |
| Design, model checks, slicing | Claude | Worker sandbox (GPU if needed) |
| G-code check + summary | Fixed code (no AI) | Worker sandbox |
| **Sending to the printer and starting it** | **You** | Mac (Bambu Studio) → P1S |

---

## 11.2 Getting photos in

| Way | When | Notes | Source |
|---|---|---|---|
| **Attach in the Claude app** (Remote Control) | Most jobs | "Claude sees attached photos directly." The photos go to Anthropic, which is fine for photos of objects | [^rc] |
| **`scp` from Blink** to `/workspace/inbox` | Many photos, or keeping them local for on-Spark AI generation | Blink has `scp` built in | [^blink] |
| ~~Taildrop~~ | — | **Doesn't work here:** Taildrop can't send to tagged devices, and the Spark is `tag:spark` | [^taildrop] |

### Privacy and format
| Issue | Fix | Source |
|---|---|---|
| iPhone photos include **GPS location** when the Camera has location access | Share → **Options → Location off**, or Settings → Privacy & Security → Location Services → **Camera → Never** | [^apple-loc] |
| Leftover metadata in files you `scp` | The inbox script runs `exiftool -all=` on every file | [^exiftool] |
| Claude Code's Read tool **refuses `.heic`** | The inbox script converts HEIC → JPEG with `pillow-heif` | [^tools][^heif] |
| Images Claude reads are sent to Anthropic | Expected for design work. For fully local jobs, the photos are used only by on-Spark models (§11.3) | [^rc] |

### Real dimensions
A photo has **no real-world scale**; photogrammetry tools need a known distance or markers to set it[^scale]. So:
- **Functional parts:** measure the key dimensions with **calipers** and type them in. Photos are only a visual reference.
- **Organic shapes:** give **one** real dimension (e.g. "120 mm tall"), and the model is scaled to it.

---

## 11.3 Designing the model

| | Functional parts (brackets, enclosures, replacements) | Decorative / organic (figurines) |
|---|---|---|
| **Tool** | **build123d** (Python code-CAD) | **TRELLIS.2** image-to-3D on the Spark GPU |
| **How** | Claude writes parametric code from your measurements | One photo → a mesh, then scaled and repaired |
| **License** | Apache-2.0 | MIT (some parts under their own licenses) |
| **ARM64** | ✅ Official aarch64 wheels for its OpenCascade dependency | ⚠️ Needs custom CUDA builds for this GPU. **Experimental** |
| **Output** | STEP + 3MF, exact sizes | GLB mesh. Often **not watertight**; it can include open surfaces |
| **Sources** | [^b123d][^ocp] | [^trellis][^sm121] |

### Tools Claude uses
| Tool | Role | Notes | Source |
|---|---|---|---|
| `build123d` (+ CadQuery as an alternative) | Write and export the CAD model | Runs with no screen | [^b123d][^cq] |
| `build123d-mcp` | Keeps a CAD session open, renders PNG/SVG previews, exports STEP | Runs with no screen; Apache-2.0 | [^b123d-mcp] |
| `trimesh`, `manifold3d` | Check watertightness; repair simple problems | aarch64 wheels available | [^trimesh][^manifold] |
| `pyrender` (EGL) | Render preview PNGs for you | ⚠️ **Verify on your box:** EGL inside a rootless container depends on the GPU setup | [^pyrender] |

### Not used for now
| Tool | Why not (yet) | Source |
|---|---|---|
| FreeCAD | Works in scripted mode (`FreeCADCmd`), but its most popular MCP server **needs the desktop interface**, which the sandbox doesn't have | [^fc-headless][^fc-mcp] |
| SolidCraft | Real, ARM64, with an MCP server that needs no screen. But it's **two months old, pre-1.0**, with unusually fast growth. **Evaluate later** | [^solidcraft] |
| Hunyuan3D-2.1 | Strong image-to-3D with some reports of it running on Spark, but **its license excludes the EU, UK and South Korea**. Check your location first | [^hunyuan] |

---

## 11.4 Model checks (before slicing)

| Check | Why |
|---|---|
| **Watertight / manifold** (trimesh `is_watertight`, manifold3d) | Slicers misbehave on open meshes. Generated meshes often have them[^trellis] |
| **Fits the P1S**: at most **256 × 256 × 250 mm** | Build volume is 256 mm³; Bambu Studio caps printable height at 250 mm[^p1s] |
| **Preview PNGs** (front, side, top, iso) | You see the part before printing |

---

## 11.5 Slicing

| Fact | Source |
|---|---|
| **OrcaSlicer** has an official headless CLI and **aarch64 Linux** builds (AppImage, Flatpak) | [^orca-cli][^orca-rel] |
| Example: `orca-slicer part.3mf --load-settings "process.json;machine.json" --load-filaments pla.json --slice 0 --export-3mf out.3mf` | [^orca-cli] |
| ⚠️ **Verify on your box:** that the exported 3MF contains the G-code Bambu Studio expects for the P1S | [^orca-cli] |

**Rules**
- **Profiles are locked.** Printer, process and filament JSONs are reviewed by you, owned by root, and mounted **read-only** into the container.
- **Only Claude's own models are sliced.** Any 3MF that arrives with its **own settings or post-processing scripts is refused**. A crafted 3MF could run code through a post-processing script (PrusaSlicer CVE-2023-47268)[^cve-prusa].

---

## 11.6 G-code check (fixed code, no AI)

The sliced file is unzipped and every `Metadata/plate_*.gcode` is read line by line. **If any check fails, nothing goes to `/workspace/prints/`.**

| Check | Limit | Source |
|---|---|---|
| Nozzle temperature (`M104`/`M109`) | ≤ the filament profile's max, and never above **300 °C** | [^p1s] |
| Bed temperature (`M140`/`M190`) | ≤ the filament profile's max, and never above **100 °C** | [^p1s] |
| XY moves | Within **0–256 mm** | [^p1s] |
| Z moves | ≤ **250 mm** | [^p1s] |
| Banned commands | `M500` (save settings), `M502` (factory reset), `M997` (firmware update), `M303` (PID autotune) | [^m500][^m997] |

⚠️ Whether the P1S firmware itself clamps out-of-range temperatures isn't documented, so this check doesn't rely on it.

**Output** in `/workspace/prints/<name>/`:
- `<name>.gcode.3mf`
- `summary.md`: print time, filament use, the profiles used, the check results
- `preview-*.png`

---

## 11.7 Handoff: you start every print

```mermaid
sequenceDiagram
    autonumber
    actor You as 📱💻 You
    participant W as 🧰 Worker
    participant M as 💻 Mac (Bambu Studio)
    participant P as 🖨️ P1S

    W-->>You: "Ready: bracket_v2 — 38 min, 12 g PLA" + previews (Claude app)
    You->>W: look at previews, ask for changes if needed
    You->>M: scp agent@spark:/workspace/prints/bracket_v2/bracket_v2.gcode.3mf .
    You->>M: open in Bambu Studio, check plate
    You->>P: Print (from Bambu Studio)
    Note over You,P: Be there for the first layer
```

**Why this handoff:**
- Since firmware **01.08.02.00 (June 2025)**, the P1 series **rejects control commands that don't come from authorized software**. Third-party tools must go through **Bambu Connect**, which has **no Linux version** yet[^p1-fw][^bambu-3p].
- The workaround, **Developer Mode**, turns off that check **for every device on the network**, and Bambu leaves securing the network to you[^devmode]. **We don't use it.**
- Starting from **Bambu Studio on your Mac** keeps the printer in its normal, authorized mode, and the Spark **never holds the access code**.

**Keep Bambu Studio updated.** Versions up to 2.1.1.52 load a network plugin without validating it (CVE-2025-57521)[^cve-bambu].

---

## 11.8 Network

```mermaid
flowchart LR
    subgraph Iso["Isolated network (Spark + printer)"]
        S["DGX Spark<br/>inbound: deny all<br/>(Tailscale + Mac only)"]
        P["🖨️ P1S"]
    end
    Mac["💻 Mac"] -- "Bambu Studio → print" --> P
    W["🧰 worker container"] -. "❌ nftables: proxy only" .-> P
    P -. "❌ UFW: no inbound" .-> S
```

| Rule | Enforced by |
|---|---|
| The worker **can't reach** the printer | nftables egress lock (UID `agent` → proxy and local ports only) |
| The printer **can't reach** Spark services | UFW deny-inbound on the Spark |
| Your Mac **can** reach the printer | Your router: allow Mac → printer |
| Firmware stays current (**≥ 01.10.00.00**, which has security patches) | You, through Bambu Studio or Handy[^p1-fw] |

⚠️ **Verify on your box:** if the printer is on a different network or VLAN than your Mac, Bambu Studio's **LAN discovery may not find it**. Either put the Mac on the same network for printing, or use the printer's normal cloud-connected mode, which sends through Bambu's cloud.

---

## 11.9 Physical safety

- **Be there for the first layer**, and don't start prints when nobody's home.
- **A smoke detector** near the printer.
- Remember Bambu's **August 2023 cloud outage**: when service came back, printers **started queued jobs unprompted**, and some users reported damage[^outage]. Don't leave jobs queued, and keep the bed clear when you're not printing.

---

## 11.10 Allowlist additions for the worker

| Host | For |
|---|---|
| `^conda\.anaconda\.org$` | conda-forge packages (OCP/CadQuery alternatives) |
| *(already allowed)* `pypi.org`, `files.pythonhosted.org`, `*.githubusercontent.com`, `huggingface.co` | build123d, trimesh, OrcaSlicer releases, TRELLIS.2 weights |

---

[^rc]: Claude Code, *Remote Control* — https://code.claude.com/docs/en/remote-control
[^blink]: Blink Shell, *Unix roundup (scp)* — https://docs.blink.sh/advanced/unix-roundup
[^taildrop]: Tailscale, *Taildrop* — https://tailscale.com/kb/1106/taildrop
[^apple-loc]: Apple, *Manage location metadata in Photos* — https://support.apple.com/guide/personal-safety/ips0d7a5df82/web
[^exiftool]: ExifTool documentation — https://exiftool.org/exiftool_pod.html
[^tools]: Claude Code, *Tools reference* (Read tool image formats) — https://code.claude.com/docs/en/tools-reference
[^heif]: pillow-heif — https://github.com/bigcat88/pillow_heif
[^scale]: RealityScan help, *Scaling a scene* — https://rshelp.capturingreality.com/en-US/tutorials/scaling.htm
[^b123d]: build123d, *Import/export* — https://build123d.readthedocs.io/en/stable/import_export.html
[^ocp]: PyPI, *cadquery-ocp-novtk* (aarch64 wheels) — https://pypi.org/project/cadquery-ocp-novtk/#files
[^cq]: PyPI, *CadQuery* — https://pypi.org/project/cadquery/
[^b123d-mcp]: build123d-mcp — https://github.com/pzfreo/build123d-mcp
[^trimesh]: PyPI, *trimesh* — https://pypi.org/project/trimesh/
[^manifold]: PyPI, *manifold3d* — https://pypi.org/project/manifold3d/#files
[^pyrender]: pyrender, *Offscreen rendering* — https://pyrender.readthedocs.io/en/latest/examples/offscreen.html
[^trellis]: Microsoft, *TRELLIS.2* — https://github.com/microsoft/TRELLIS.2
[^sm121]: NVIDIA Developer Forums, *DGX Spark sm_121 software support* — https://forums.developer.nvidia.com/t/dgx-spark-sm121-software-support-is-severely-lacking-official-roadmap-needed/357663
[^fc-headless]: FreeCAD documentation, *Headless FreeCAD* — https://github.com/FreeCAD/FreeCAD-documentation/blob/main/wiki/Headless_FreeCAD.md
[^fc-mcp]: freecad-mcp — https://github.com/neka-nat/freecad-mcp
[^solidcraft]: SolidCraft — https://github.com/tangency-labs/solidcraft
[^hunyuan]: Tencent, *Hunyuan3D-2.1 license* — https://raw.githubusercontent.com/Tencent-Hunyuan/Hunyuan3D-2.1/main/LICENSE
[^p1s]: Bambu Lab, *P1S* (specs) — https://us.store.bambulab.com/products/p1s
[^orca-cli]: OrcaSlicer wiki, *CLI mode* — https://www.orcaslicer.com/wiki/cli/cli_mode
[^orca-rel]: OrcaSlicer releases — https://github.com/OrcaSlicer/OrcaSlicer/releases
[^cve-prusa]: NVD, *CVE-2023-47268* — https://nvd.nist.gov/vuln/detail/CVE-2023-47268
[^m500]: Marlin, *M500* — https://marlinfw.org/docs/gcode/M500.html
[^m997]: Marlin, *M997* — https://marlinfw.org/docs/gcode/M997.html
[^p1-fw]: Bambu Lab wiki, *P1 firmware release history* — https://wiki.bambulab.com/en/p1/manual/p1p-firmware-release-history
[^bambu-3p]: Bambu Lab wiki, *Third-party integration* — https://wiki.bambulab.com/en/software/third-party-integration
[^devmode]: Bambu Lab wiki, *Enable Developer Mode* — https://wiki.bambulab.com/en/knowledge-sharing/enable-developer-mode
[^cve-bambu]: NVD, *CVE-2025-57521* — https://nvd.nist.gov/vuln/detail/CVE-2025-57521
[^outage]: Bambu Lab blog, *Cloud outage investigation (Aug 2023)* — https://blog.bambulab.com/cloud-temporary-outage-investigation
