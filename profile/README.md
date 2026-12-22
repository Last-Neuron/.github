<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
    <img src="assets/banner-light.svg" width="100%" alt="The Last Neuron, an independent AI lab">
  </picture>
</p>

<p align="center">
  We build agentic systems that understand people, and protect the software they rely on.
</p>

## Chaos Kitten

<p align="center">
  <a href="https://github.com/Last-Neuron/chaos-kitten">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/chaos-kitten-dark.svg">
      <img src="assets/chaos-kitten-light.svg" width="100%" alt="The open-source security scanner for the agentic era. An orange kitten pushes a vase off a terminal that shows a scan of the practice API: 27 findings in 28.1 seconds, among them command injection, SQL injection, one user reading another user's data and a poisoned MCP tool.">
    </picture>
  </a>
</p>

It tests your running APIs, MCP servers and LLM endpoints before attackers do. It works without any AI model, and every finding comes with the request, the response and a `curl` command that reproduces it.

<p>
  <a href="https://pypi.org/project/chaos-kitten/"><img src="https://img.shields.io/pypi/v/chaos-kitten?style=flat-square&label=pypi&labelColor=1c2233&color=b5d3f5" alt="PyPI version"></a>
  <a href="https://www.npmjs.com/package/chaos-kitten"><img src="https://img.shields.io/npm/v/chaos-kitten?style=flat-square&label=npm&labelColor=1c2233&color=b5d3f5" alt="npm version"></a>
  <a href="https://github.com/Last-Neuron/chaos-kitten/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-b5d3f5?style=flat-square&labelColor=1c2233" alt="License: MIT"></a>
</p>

Try it on the practice API that comes with it, which has holes on purpose:

```bash
pipx install "chaos-kitten[demo]"
chaos-kitten demo          # terminal 1
chaos-kitten scan --demo   # terminal 2
```

If you have Node.js and [uv](https://docs.astral.sh/uv/), skip the install and put `npx` in front of the last two lines.

**[Website](https://chaos-kitten.vercel.app/)** · **[Live demo](https://chaos-kitten.vercel.app/demo/)** · **[Docs](https://chaos-kitten.vercel.app/docs/)** · **[Source](https://github.com/Last-Neuron/chaos-kitten)**

## Bondhu

<p align="center">
  <a href="https://heybondhu.tech">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/bondhu-dark.svg">
      <img src="assets/bondhu-light.svg" width="100%" alt="Bondhu. Meet your digital বন্ধু, the Bengali word for friend.">
    </picture>
  </a>
</p>

An AI companion for adults that adapts to your personality and remembers some of what you tell it. It's in early access at **[heybondhu.tech](https://heybondhu.tech)**.

## Get involved

- **Contribute:** Chaos Kitten takes anything from a typo fix to a new check. Start with the [contributing guide](https://github.com/Last-Neuron/chaos-kitten/blob/main/CONTRIBUTING.md).
- **Ask or suggest:** [Discussions](https://github.com/Last-Neuron/chaos-kitten/discussions) is open to everyone.
- **Found a security hole in it?** Please [report it privately](https://github.com/Last-Neuron/chaos-kitten/security/advisories/new).
