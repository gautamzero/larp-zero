# CLAUDE.md
# LARP Intel Arc A-Series Compatibility Project

## 1. Project Overview

### Objective

Investigate and develop Intel Arc A-Series (Alchemist) GPU compatibility for LARP, specifically the Intel Arc A750.

The primary objective is to make LARP correctly render the Xbox Series S version of the game on Windows using Intel Arc A750 hardware.

This is a graphics compatibility engineering project involving:

- DirectX 12
- GPU capability detection
- Shader translation
- Shader compiler internals
- Graphics pipeline creation
- Barycentric coordinate reconstruction
- Intel GPU architecture
- GPU debugging and performance analysis

The project must prioritize technical correctness over simply bypassing compatibility checks.

### Target Hardware

| Component | Configuration |
|---|---|
| GPU | Intel Arc A750 (Alchemist) |
| GPU VRAM | 8 GB |
| CPU | AMD Ryzen 7 5700X |
| RAM | 32 GB |
| OS | Windows 11 |
| GPU Driver | 32.0.101.9175 |
| Motherboard | B550M |
| PSU | Corsair RM650x 650W |
| Target Profile | Xbox Series S |

### Original Software

- Project: LARP / LarpCity
- Current test build: v1.3.1-arc-rc.2
- Official repository: https://github.com/larpcity/larp
- Official releases: https://github.com/larpcity/larp/releases

Do not assume that the upstream repository, release binaries, and current source code are identical. Always identify the exact source revision being investigated.

---

## 2. Engineering Principles

Follow these principles throughout the project.

1. Understand before modifying.
2. Prefer evidence-based solutions over assumptions.
3. Preserve upstream functionality.
4. Keep experimental modifications isolated.
5. Make small, incremental changes.
6. Test every meaningful change.
7. Document technical decisions.
8. Never hide failures or compatibility limitations.
9. Avoid unnecessary modifications to unrelated components.
10. Never claim successful compatibility without actual rendering validation.

Do not optimize prematurely.

Do not introduce speculative workarounds without understanding their correctness and consequences.

---

## 3. Primary Technical Investigation

The known compatibility issue involves:

`SV_Barycentrics`

The Intel Arc A750 reports:

`D3D12_OPTIONS3.BarycentricsSupported = FALSE`

The current Intel test build requires this capability for certain translated pixel shaders.

The environment variable:

`LARP_ALLOW_NO_BARYCENTRICS=1`

bypasses the initial compatibility rejection but does not provide functional rendering for affected pipelines.

### Investigate the following areas

- GPU capability detection.
- D3D12_OPTIONS3.
- Shader translation architecture.
- Intermediate representation (IR).
- Pixel shader input declarations.
- Barycentric interpolation.
- Perspective-correct interpolation.
- Graphics pipeline creation.
- Shader compilation and validation.
- Intel-specific shader workarounds.

### Potential research directions

Investigate whether the shader translator can support an alternative implementation using:

- Software barycentric reconstruction.
- Vertex attributes.
- Perspective-correct interpolation.
- Screen-space coordinate reconstruction.
- Alternative interpolation strategies.
- Shader IR transformations.

Do not assume these approaches are interchangeable.

Determine what information is available in the original shader and whether the translator retains sufficient information to reconstruct the required values.

---

## 4. Development Workflow

Follow this workflow for every significant task.

### Phase 1: Investigation

Before modifying code:

1. Inspect the relevant source files.
2. Trace the execution path.
3. Identify affected functions and modules.
4. Understand existing implementation decisions.
5. Identify possible side effects.
6. Document findings.

### Phase 2: Design

Before implementation:

1. Describe the proposed solution.
2. Explain why it should work.
3. Identify technical risks.
4. Define a testable proof of concept.
5. Identify expected limitations.

For significant architectural changes, create an Architecture Decision Record (ADR) under:

`docs/decisions/`

### Phase 3: Implementation

- Make the smallest meaningful change.
- Keep experimental code isolated.
- Preserve existing behavior by default.
- Use feature flags or configuration options where appropriate.
- Avoid unrelated refactoring.
- Add useful diagnostic logging.
- Add tests wherever practical.

### Phase 4: Validation

Validate changes incrementally:

1. Source compilation.
2. Unit tests.
3. Shader translation tests.
4. Graphics pipeline creation.
5. D3D12 device initialization.
6. Actual game rendering.
7. Stability testing.
8. Performance testing.

A successful compilation does not establish GPU compatibility.

A successful launcher does not establish rendering compatibility.

Only actual rendering validation can establish functional support.

### Phase 5: Documentation

Update relevant documentation after implementation.

Record:

- What changed.
- Why it changed.
- Files modified.
- Tests performed.
- Test results.
- Known limitations.
- Next steps.

---

## 5. Git Version Control Rules

Git is mandatory for all source-code modifications.

### Branching Strategy

Use the following branches:

- `main`: Stable, tested project state.
- `develop`: Integration branch for completed experiments.
- `feature/*`: Individual development tasks.
- `experiment/*`: Experimental implementations.
- `fix/*`: Bug fixes.

Examples:

- `experiment/software-barycentrics`
- `feature/intel-a-series-support`
- `fix/d3d12-capability-detection`

Never conduct experimental development directly on `main`.

### Commit Guidelines

Make small, logically grouped commits.

Use Conventional Commits:

- `feat:` New functionality.
- `fix:` Bug fixes.
- `refactor:` Code restructuring.
- `test:` Tests.
- `docs:` Documentation.
- `perf:` Performance improvements.
- `build:` Build system changes.
- `chore:` Maintenance.

Examples:

`feat(shader): add experimental barycentric reconstruction`

`test(shader): add perspective interpolation cases`

`docs: document Intel Arc A-series compatibility investigation`

Every commit should represent a coherent and understandable change.

### Git Safety Rules

Before making modifications:

1. Run `git status`.
2. Check the current branch.
3. Review existing uncommitted changes.
4. Never overwrite existing user modifications.
5. Never discard changes without explicit approval.

Before significant changes:

1. Create a feature or experiment branch.
2. Commit the current working state when appropriate.
3. Implement changes incrementally.

Never run these commands without explicit user approval:

- `git reset --hard`
- `git clean -fd`
- `git push --force`
- `git checkout -- .`
- `git restore .`

Never rewrite shared Git history without explicit approval.

Never automatically push changes to GitHub.

Ask before merging into `main`.

### GitHub

Use a personal fork of the official LARP repository.

Keep upstream as a separate remote named `upstream`.

Use `origin` for the personal fork.

Example:

- `origin`: Personal GitHub fork.
- `upstream`: Official LARP repository.

Do not push experimental code directly to the official upstream repository.

---

## 6. Testing and Benchmarking

Maintain reproducible test results.

For each experiment, record:

- Git commit hash.
- LARP source version.
- GPU driver version.
- Windows build.
- GPU model.
- Shader or pipeline tested.
- Environment variables.
- Build configuration.
- Test outcome.
- Error logs.

Store test documentation under:

`docs/testing/`

Do not overwrite previous test results.

Keep successful and unsuccessful experiments documented.

### Compatibility Status

Use these classifications:

- NOT INVESTIGATED
- INVESTIGATING
- EXPERIMENTAL
- PARTIALLY WORKING
- RENDERING VALIDATED
- STABLE

Do not label a feature as supported merely because it passes initialization.

---

## 7. Code Quality

- Follow existing project coding conventions.
- Prefer existing dependencies and abstractions.
- Avoid introducing unnecessary dependencies.
- Keep functions focused.
- Use descriptive names.
- Handle errors explicitly.
- Avoid silent fallbacks.
- Document complex graphics algorithms.
- Add comments explaining mathematical assumptions.
- Preserve existing NVIDIA, AMD, and Intel Arc B-series functionality.

Any Intel Arc A-series-specific implementation should be isolated so it cannot unintentionally change behavior on other GPU architectures.

---

## 8. Build and Artifact Management

Keep generated files out of Git unless they are explicitly required.

Do not commit:

- Executables.
- DLLs.
- Object files.
- Build directories.
- Temporary files.
- Shader caches.
- Game installation files.
- Large diagnostic dumps.
- Personal configuration files.
- API keys or credentials.

Use `.gitignore` appropriately.

Keep original LARP binaries separate from experimental builds.

Never overwrite the original installation.

---

## 9. Security and Data Integrity

- Use official source repositories.
- Verify downloaded release artifacts where checksums are available.
- Do not execute unknown scripts or binaries without inspection.
- Do not disable security protections.
- Do not replace Windows system DLLs.
- Do not expose private game files or personal information in GitHub commits.
- Never include credentials, tokens, or secrets in source code.

---

## 10. Claude Code Operating Instructions

You are responsible for maintaining project consistency across development sessions.

At the beginning of each session:

1. Read this file.
2. Read `README.md`.
3. Inspect `git status`.
4. Identify the current branch and commit.
5. Review relevant investigation documents.
6. Understand the current implementation status.
7. Identify the next unfinished task.

Before starting a new task, briefly explain:

- What you are investigating.
- Which files are relevant.
- What you intend to change.
- How you will validate the result.

Do not modify code when the task is investigation-only.

Do not make large changes without explaining the technical rationale.

When encountering an unknown API, shader semantic, or GPU behavior, research it rather than inventing an explanation.

If a solution is not technically feasible, explain why and propose alternative research directions.

At the end of every session, provide:

### Session Summary

- Work completed.
- Files changed.
- Git commits created.
- Tests performed.
- Test results.
- Known issues.
- Next recommended task.

Update relevant documentation so the next session can continue without repeating the investigation.

---

## 11. Definition of Done

The ultimate objective is achieved only when:

1. Intel Arc A750 is correctly detected.
2. Required shader translation succeeds.
3. Required D3D12 graphics pipelines are created.
4. The game world renders correctly.
5. Geometry, textures, and materials are visually correct.
6. No widespread rendering corruption exists.
7. The game runs stably enough for experimentation.
8. The implementation is documented.
9. Changes are committed to Git.

Remember:

**The objective is genuine Intel Arc A-series graphics compatibility, not simply bypassing GPU capability checks.**