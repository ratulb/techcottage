---
layout: page
title: About
permalink: /about/
---

## About the Author

**ratulb** — System architect with 24 years of experience in designing secure, high-performance distributed systems. Polyglot programmer (Rust, Java, Scala, Python, Mojo). Currently building **[Tenmo](https://github.com/ratulb/tenmo)**, a tensor/autograd library in Mojo.


[GitHub Profile](https://github.com/ratulb)

<!--[Hiring or referring? See my resume →]({{ '/resume/' | relative_url }})-->

## Tech Cottage

A collection of notes, experiments, and deep dives into **Mojo**, **Rust**, **Kubernetes**, **Solana**, **gRPC**, and systems programming — originally published on [rbsomeg.blogspot.com](https://rbsomeg.blogspot.com/).

## Projects

### Tensor Libraries & ML
- [Tenmo](https://github.com/ratulb/tenmo) — Tensor library and neural network framework in Mojo — autograd, SIMD kernels, GPU. 3× faster than PyTorch CPU on MNIST benchmarks.
- [mbpe](https://github.com/ratulb/mbpe) — A fast trainable byte-pair encoding engine in Mojo.
- [chargpt](https://github.com/ratulb/chargpt) — A character level GPT using tenmo and mbpe
- [MNIST Datasets](https://ratulb.github.io/mnist_datasets/)
- [Pure CIFAR-10](https://ratulb.github.io/pure_cifar_10/)

### Mojo Systems & Data Stack
- [mxtree](https://github.com/ratulb/mxtree) — Strict XML, typed JSON, and canonical XML for Mojo: bounded parsing, aliasing handles, byte-stable output.
- [mxlang](https://github.com/ratulb/mxlang) — Resumable workflow interpreter in Mojo: XML programs with explicit effects, snapshots, and bounded execution.
- [mxpersist](https://github.com/ratulb/mxpersist) — Persistence contracts for the mx stack: document schemas, instance validation, migration planning, catalog metadata, store traits, and faults.
- [mxdb-pg](https://github.com/ratulb/mxdb-pg) — PostgreSQL driver for the mx stack: wire protocol, SCRAM authentication, typed rows, pooling, document/durable/lease stores, DDL generation, and schema boot.
- [mx-http](https://github.com/ratulb/mx-http) — HTTP and Unix-domain-socket transport for the mx stack: client/server, composite routing, node table, and a cross-thread driver runtime.

### Kubernetes & Infrastructure
- [k8s-easy-install](https://github.com/ratulb/k8s-easy-install) — One-script Kubernetes cluster setup via SSH menu (haproxy/nginx/envoy). No Ansible, no manual per-machine login.
- [k8s-chaos-harness](https://github.com/ratulb/k8s-chaos-harness) — Benchmark for testing whether an LLM can diagnose and repair real etcd failures on live Kubernetes clusters.
- [kube-etcd-switch](https://github.com/ratulb/kube-etcd-switch) — Hassle-free switch between stacked and external etcd. State/snapshot backup, restore, and disaster recovery for Kubernetes clusters.
- [k8s-cluster-from-source](https://github.com/ratulb/k8s-cluster-from-source) — Build a Kubernetes cluster from latest sources in LXD containers step by step, without kubeadm.

### Writing
- [Tokens to Transformers in Mojo](https://ratulb.github.io/tokens-to-transformers/) — Build a GPT-2 from scratch in Mojo, from bytes to training loop. Chapter 1 is ready.
- [Tokens to Agents](https://ratulb.github.io/tokens-to-agents/) ([source](https://github.com/ratulb/tokens-to-agents)) — An evolving guide to modern AI systems, from tokens to agents.
- [Agents on a Leash](https://ratulb.github.io/agents-on-a-leash/) ([source](https://github.com/ratulb/agents-on-a-leash)) — A practical book on designing agentic systems: what to build, what to forbid, and how to prove it works.
- [Rust Programming](https://ratulb.github.io/rust_programming) — Programming problems in rust
- [Arrows](https://crates.io/crates/arrows) — A distributed Rust actor framework

  
### Blockchain
- [Solana](https://github.com/ratulb/solana_program_and_rust_client) — Solana smart contract with a Rust off-chain client.

### Tools
- [LLM Mediator](https://llm-mediator.vercel.app/) - A [⚛️](https://react.dev/) React front-end mediator layer for LLM interactions.
