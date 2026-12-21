# CTBenchmarks.jl

<!-- 
For instructions on how to customize this README.template.md and use the centralized workflow,
please see the user guide: https://github.com/orgs/control-toolbox/discussions/67
-->

The CTBenchmarks.jl repo is part of the [control-toolbox ecosystem](https://github.com/control-toolbox).

| **Category** | **Badge** |
|:----------------------|:----------|
| **Documentation** | [![Stable Docs](https://img.shields.io/badge/docs-stable-blue.svg)](https://control-toolbox.org/CTBenchmarks.jl/stable/) [![Dev Docs](https://img.shields.io/badge/docs-dev-8A2BE2.svg)](https://control-toolbox.org/CTBenchmarks.jl/dev/) [![Ask DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-blue.svg)](https://deepwiki.com/control-toolbox/CTBenchmarks.jl) |
| **CI / Build** | [![Build Status](https://github.com/control-toolbox/CTBenchmarks.jl/actions/workflows/CI.yml/badge.svg?branch=main)](https://github.com/control-toolbox/CTBenchmarks.jl/actions/workflows/CI.yml?query=branch%3Amain) |
| **Test Coverage** | [![Coverage](https://codecov.io/gh/control-toolbox/CTBenchmarks.jl/branch/main/graph/badge.svg)](https://codecov.io/gh/control-toolbox/CTBenchmarks.jl) |
| **Release / Version** | [![Release](https://img.shields.io/github/v/release/control-toolbox/CTBenchmarks.jl.svg)](https://github.com/control-toolbox/CTBenchmarks.jl/releases) |
| **License** | [![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://github.com/control-toolbox/CTBenchmarks.jl/blob/main/LICENSE) |
| **Code Style / Quality** | [![Code Style: Blue](https://img.shields.io/badge/code%20style-blue-4495d1.svg)](https://github.com/JuliaDiff/BlueStyle) [![Aqua.jl](https://raw.githubusercontent.com/JuliaTesting/Aqua.jl/master/badge.svg)](https://github.com/JuliaTesting/Aqua.jl) |

## About control-toolbox

The **control-toolbox** ecosystem brings together [Julia](https://julialang.org) packages for mathematical control and its applications.

Three packages cover optimal control together: a modeller, a solver and a collection of problems. They complement each other, and each of them can also be used on its own.

<div align="center">
<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/control-toolbox/OptimalControlModels.jl"><img src="https://raw.githubusercontent.com/control-toolbox/control-toolbox.github.io/main/docs/public/assets/img/packages/OptimalControlModels.svg" alt="OptimalControlModels.jl logo" width="120"></a><br>
      <b><a href="https://github.com/control-toolbox/OptimalControlModels.jl">OptimalControlModels.jl</a></b><br>
      <em>Modeller</em><br><br>
      <a href="https://control-toolbox.org/OptimalControlModels.jl/stable/"><img src="https://img.shields.io/badge/docs-stable-blue.svg" alt="Documentation of OptimalControlModels.jl"></a>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/control-toolbox/OptimalControl.jl"><img src="https://raw.githubusercontent.com/control-toolbox/control-toolbox.github.io/main/docs/public/assets/img/packages/OptimalControl.svg" alt="OptimalControl.jl logo" width="120"></a><br>
      <b><a href="https://github.com/control-toolbox/OptimalControl.jl">OptimalControl.jl</a></b><br>
      <em>Solver</em><br><br>
      <a href="https://control-toolbox.org/OptimalControl.jl/stable/"><img src="https://img.shields.io/badge/docs-stable-blue.svg" alt="Documentation of OptimalControl.jl"></a>
    </td>
    <td align="center" valign="top" width="33%">
      <a href="https://github.com/control-toolbox/OptimalControlProblems.jl"><img src="https://raw.githubusercontent.com/control-toolbox/control-toolbox.github.io/main/docs/public/assets/img/packages/OptimalControlProblems.svg" alt="OptimalControlProblems.jl logo" width="120"></a><br>
      <b><a href="https://github.com/control-toolbox/OptimalControlProblems.jl">OptimalControlProblems.jl</a></b><br>
      <em>Collection of problems</em><br><br>
      <a href="https://control-toolbox.org/OptimalControlProblems.jl/stable/"><img src="https://img.shields.io/badge/docs-stable-blue.svg" alt="Documentation of OptimalControlProblems.jl"></a>
    </td>
  </tr>
</table>
</div>

- [OptimalControlModels.jl](https://github.com/control-toolbox/OptimalControlModels.jl) is a **modeller**: it describes optimal control problems, quantum control included, with a functional API or an abstract syntax close to the mathematics, for any solver or tool.
- [OptimalControl.jl](https://github.com/control-toolbox/OptimalControl.jl) is a **solver**: it solves optimal control problems defined by ordinary differential equations, by direct and indirect methods, on CPU and GPU.
- [OptimalControlProblems.jl](https://github.com/control-toolbox/OptimalControlProblems.jl) is a **collection of optimal control problems**, for testing and benchmarking. Each problem is available in one or more modelings (**OptimalControl**, **OptimalControlModels**, **JuMP**, **ModelingToolkit**), ready to be solved with the solver of your choice.

## Contributing

[issue-url]: https://github.com/control-toolbox/CTBenchmarks.jl/issues
[first-good-issue-url]: https://github.com/control-toolbox/CTBenchmarks.jl/contribute

If you think you found a bug or if you have a feature request / suggestion, feel free to open an [issue][issue-url].  
Before opening a pull request, please start an issue or a discussion on the topic. 

Contributions are welcome, check out [how to contribute to a Github project](https://docs.github.com/en/get-started/exploring-projects-on-github/contributing-to-a-project). If it is your first contribution, you can also check [this first contribution tutorial](https://github.com/firstcontributions/first-contributions). You can find first good issues (if any 🙂) [here][first-good-issue-url]. You may find other packages to contribute to at the [control-toolbox organization](https://github.com/control-toolbox).

If you want to ask a question, feel free to start a discussion [here](https://github.com/orgs/control-toolbox/discussions). This forum is for general discussion about this repository and the [control-toolbox organization](https://github.com/control-toolbox).

>[!NOTE]
> If you want to add an application or a package to the control-toolbox ecosystem, please follow this [set up tutorial](https://github.com/orgs/control-toolbox/discussions/65).

---

## Developer Resources

The [ct-conventions](https://github.com/control-toolbox/ct-conventions) repository (coding rules, method, plan template) is pinned to a SemVer release tag in `AGENTS.md` ("Pinned version"). Read it from a local clone in `.ct-conventions/`, which git ignores; `AGENTS.md` gives the clone command.

It is not a git submodule: `Pkg.add` on Julia 1.10 fails on a package whose tree contains one (`cannot get submodules without a working tree`). To bump it, change the tag in `AGENTS.md` (the "Pinned version" line and the clone command), then re-clone.
