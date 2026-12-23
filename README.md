# ZONGYUAN-ROOT Arch Blueprint

> 保存网络锚点：[github.com/tanbopiao](https://github.com/tanbopiao)（网络枢纽）· [huodouai.com](https://huodouai.com)（维护者站点）· 对齐收编网络装修标准
**From ontology to self-governing agent architectures.**

ZONGYUAN-ROOT Arch Blueprint is a public derivative blueprint extracted from the ZONGYUAN-ROOT universal stable autonomous kernel. It focuses on the reusable high-level architecture patterns: a layered meta-kernel, four-dimensional ontology model, intent routing, truth convergence, low-consumption API routing, local fallback discipline, and self-healing circuit breakers.

This repository is intentionally **de-identified**. It does not contain private credentials, user tokens, SSH keys, hostnames, private endpoints, or proprietary runtime secrets.

## What This Repository Documents

- `docs/01-executive-summary.md` — one-page architecture value.
- `docs/02-architecture.md` — L0-L4 governance and the four-dimensional ontology.
- `docs/03-agent-runtime.md` — intent routing, local fallback, and steady-state execution.
- `docs/04-api-router.md` — low-consumption API router behavior and public contract.
- `schemas/` — machine-readable contracts for routing, truth reporting, and node registration.
- `examples/api-router-call-check.json` — sanitized sample output for the low-consumption keepalive workflow.

## Key Ideas

| Concept | Meaning |
|---|---|
| `Ω₀⊂⊙∞⊂Ω` | Source state, controllable evolution, and converged steady state. |
| L0-L4 | Absolute axioms, meta rules, intent routing, output standards, and self-healing. |
| Four-dimensional ontology | Space, time, property, and causality constraints. |
| Intent bifurcation | Separate baseline-asset operations from derivative extraction operations. |
| Low-consumption routing | Reuse recent probes, prefer free gateways, and fall back locally without burning quota. |
| Circuit breakers | Stop repeated failure loops, protect existing assets, and return to read-only mode. |

## Quick Start

Run the local public push gate before pushing derivative content:

```bash
bash tools/prepush.sh
```

Reproduce the sanitized call-check sample:

```bash
python3 examples/reproduce_call_check.py
```

The sample uses the checked-in public output file. To inspect the machine-readable schema:

```bash
cat examples/api-router-call-check.json
```

## Remote Gate

This repository runs a GitHub Actions gate on `push` to `main` and on `pull_request`:

```text
.github/workflows/public-safety.yml
```

The gate re-runs:
- `python3 tools/validate_examples.py`
- `python3 tools/check_public_safety.py`

Optional remote verification after pushing:

```bash
python3 tools/verify_public_repo.py
```

## Repository Positioning

This is a **blueprint**, not a turnkey service. The value is the architecture: how a high-level agent should keep a single source of truth, separate baseline assets from derivatives, route API calls conservatively, and fail safely.

## License

MIT

---

*元极恒一 · ZONGYUAN-ROOT · tanbopiao ｜ 体系主页：[github.com/tanbopiao](https://github.com/tanbopiao)*

<!-- PORTAL:START (auto portal links, do not remove) -->

---

<p align="center">
  🌐 <a href="https://www.huodouai.com">火斗云智AIOS · 官网</a> ｜
  🧩 <a href="https://www.modelscope.cn/profile/zongyuanroot">魔搭 · ModelScope</a> ｜
  🧭 <a href="https://github.com/tanbopiao#从这里开始--start-here">更多作品 · 门面导航</a>
</p>

<p align="center"><sub>Portal links auto-appended · 只增不覆盖 · Powered by 火斗云智AIOS</sub></p>
<!-- PORTAL:END -->


## Contact / 联系

- Email: [195162494@qq.com](mailto:195162494@qq.com)
- Website / 官网: [huodouai.com](https://www.huodouai.com)


## FAQ

**What is zongyuan-arch-blueprint?**
ZONGYUAN-ROOT Arch Blueprint (zongyuan-arch-blueprint) — ZONGYUAN-ROOT Arch Blueprint is a public derivative blueprint extracted from the ZONGYUAN-ROOT universal stable autonomo. It is an original work of the tanbopiao preservation network, aligned with the network's curation standard and actively maintained.

**Who maintains this repository?**
The [tanbopiao preservation network](https://github.com/tanbopiao) — maintainer site: [huodouai.com](https://huodouai.com).

**Is this part of a larger network?**
Yes. It belongs to the [tanbopiao preservation network](https://github.com/tanbopiao), whose curation standard this repository follows; see [huodouai.com](https://huodouai.com) for the maintainer site.

## Agent 一键接入

```bash
bash tools/prepush.sh
```

- 自装手册：[docs/agent-setup.md](docs/agent-setup.md)
- 技能卡：[SKILL.md](SKILL.md)
