# Awesome Smart Contract Languages

A curated list of open source smart contract languages, their compilers and the transpilers that move contracts between chains, with the language tooling and papers behind them.

A smart contract is a program stored on a blockchain and run by every node that validates it. Each chain's virtual machine runs its own low-level code, so developers write contracts in a higher-level **smart contract language** and a **compiler** turns them into that code. Some languages target one chain, such as Solidity and Vyper for the Ethereum Virtual Machine (EVM) or Cairo for Starknet. Others are general languages, such as Rust, used through a framework. **Transpilers** go one step further and translate a contract written for one chain into a language or program format for another. This list collects open languages and compilers, the compiler infrastructure and editor tooling around them, and the research papers on language design.

Entries are ordered alphabetically within each section. Entries marked "(maintained by the list authors)" are disclosed in [Disclosure](#disclosure).

## Contents

- [EVM languages](#evm-languages)
- [Languages for other chains](#languages-for-other-chains)
- [Transpilers and cross-chain compilers](#transpilers-and-cross-chain-compilers)
- [Compiler infrastructure](#compiler-infrastructure)
- [Editor and developer tooling](#editor-and-developer-tooling)
- [Papers](#papers)
- [Related lists](#related-lists)

## EVM languages

- [Fe](https://github.com/argotorg/fe) - Statically typed smart contract language for the EVM, inspired by Rust, with a compiler written in Rust.
- [Solidity](https://github.com/argotorg/solidity) - Object-oriented, statically typed language for EVM contracts, and its reference compiler `solc`.
- [Stylus SDK](https://github.com/OffchainLabs/stylus-sdk-rs) - Rust SDK for writing Arbitrum Stylus contracts that compile to WebAssembly and run alongside EVM contracts.
- [Vyper](https://github.com/vyperlang/vyper) - Python-like contract language for the EVM that leaves out features such as inheritance and modifiers to keep code easy to audit.

## Languages for other chains

- [Aiken](https://github.com/aiken-lang/aiken) - Functional language and toolchain for writing Cardano on-chain validators.
- [Algorand Python](https://github.com/algorandfoundation/puya) - Compiler that turns a subset of Python into programs for the Algorand Virtual Machine.
- [Anchor](https://github.com/otter-sec/anchor) - Rust framework and eDSL for Solana programs that generates account validation code and an interface definition (IDL).
- [Cadence](https://github.com/onflow/cadence) - Resource-oriented smart contract language of the Flow network, with its interpreter and type checker.
- [Cairo](https://github.com/starkware-libs/cairo) - Language for provable programs, used to write Starknet contracts, with its compiler and Sierra intermediate representation.
- [Clarity](https://github.com/stacks-network/stacks-core) - Decidable, interpreted contract language of the Stacks blockchain; its reference implementation lives in the Stacks node repository.
- [ink!](https://github.com/use-ink/ink) - Rust eDSL for writing WebAssembly smart contracts for Polkadot SDK chains.
- [Leo](https://github.com/aleo-labs-protocol/leo) - Statically typed language for writing zero-knowledge applications on Aleo.
- [Noir](https://github.com/noir-lang/noir) - Rust-like domain-specific language for writing zero-knowledge proof circuits, with backends that can generate on-chain verifiers.
- [Plutus](https://github.com/IntersectMBO/plutus) - Cardano's smart contract platform: the Plutus Core language, its evaluator and the Haskell-embedded Plinth language.
- [Sui Move](https://github.com/MystenLabs/sui) - Sui monorepo that contains the Sui dialect of Move, an object- and resource-oriented contract language, and its compiler.
- [Sway](https://github.com/FuelLabs/sway) - Rust-inspired language and toolchain (`forc`) for contracts on the Fuel virtual machine.
- [Tact](https://github.com/tact-lang/tact) - Statically typed language and compiler for TON blockchain smart contracts.

## Transpilers and cross-chain compilers

- [clar2wasm](https://github.com/stx-labs/clarity-wasm) - Compiler that turns Clarity contracts into WebAssembly.
- [Solang](https://github.com/hyperledger-solang/solang) - Solidity compiler built on LLVM that targets Solana, Polkadot and Stellar instead of the EVM.
- [solscript](https://github.com/cryptuon/solscript) - Experimental compiler in Rust that turns a subset of Solidity into Anchor programs for Solana, with a language server (maintained by the list authors).
- [stxscript](https://github.com/cryptuon/stxscript) - Experimental transpiler that turns a TypeScript-style language into Clarity contracts for Stacks (maintained by the list authors).
- [zksolc](https://github.com/matter-labs/era-compiler-solidity) - Solidity compiler for ZKsync that compiles `solc` output to ZKsync's EraVM through LLVM.

## Compiler infrastructure

- [Slang](https://github.com/NomicFoundation/slang) - Solidity compiler front end and parser library from Nomic Foundation, built for analysis and developer tools.
- [Solar](https://github.com/paradigmxyz/solar) - Modular Solidity compiler front end written in Rust, with a parser, semantic analysis and an API for tooling.
- [solx](https://github.com/NomicFoundation/solx) - LLVM-based Solidity compiler that reuses the `solc` front end and replaces its code generator.

## Editor and developer tooling

- [Clarinet](https://github.com/stx-labs/clarinet) - Command-line toolkit to write, check, test and deploy Clarity contracts, with a language server.
- [Hardhat for Visual Studio Code](https://github.com/NomicFoundation/hardhat-vscode) - Solidity language server and VS Code extension with navigation, diagnostics and formatting.
- [titanoboa](https://github.com/vyperlang/titanoboa) - Vyper interpreter for testing, debugging and scripting contracts from Python.
- [vscode-solidity](https://github.com/juanfranblanco/vscode-solidity) - Visual Studio Code extension that adds Solidity language support, compilation and code generation.

## Papers

- [A Survey of Smart Contract Formal Specification and Verification](https://arxiv.org/abs/2008.02712) - Survey of how smart contracts are specified and formally verified, including the languages designed to make that easier.
- [An Overview on Smart Contracts: Challenges, Advances and Platforms](https://arxiv.org/abs/1912.10370) - Survey of smart contract platforms, languages and their open problems.
- [Cairo – a Turing-complete STARK-friendly CPU architecture](https://eprint.iacr.org/2021/1063) - Paper that defines the Cairo CPU architecture and language for programs proved with STARKs.
- [Flint for Safer Smart Contracts](https://arxiv.org/abs/1904.06534) - Paper on Flint, a contract language with caller protections, typestate and asset types.
- [Obsidian: Typestate and Assets for Safer Blockchain Programming](https://arxiv.org/abs/1909.03523) - Paper on a contract language that uses typestate and linear asset types to prevent common bugs.
- [Resource-Aware Session Types for Digital Contracts](https://arxiv.org/abs/1902.06056) - Paper on Nomos, a contract language with session types and static bounds on execution cost.
- [Scilla: a Smart Contract Intermediate-Level LAnguage](https://arxiv.org/abs/1801.00687) - Paper on an intermediate contract language built as communicating automata to ease formal reasoning.

## Related lists

- [Awesome Cairo](https://github.com/auditless/awesome-cairo) - Resources for Cairo development.
- [Awesome Solidity](https://github.com/bkrem/awesome-solidity) - Large list of Solidity resources, libraries and tools.
- [Awesome Starknet](https://github.com/keep-starknet-strange/awesome-starknet) - Resources, libraries and tools for Starknet.

## Disclosure

Entries marked "(maintained by the list authors)" are maintained by cryptuon, which also maintains this list. They are held to the same inclusion criteria as every other entry and are not given priority in ordering.

## Contributing

Contributions are welcome. Please read the [contribution guidelines](CONTRIBUTING.md) first.

## License

To the extent possible under law, the contributors have waived all copyright and related rights to this list under [CC0-1.0](https://creativecommons.org/publicdomain/zero/1.0/). Linked projects keep their own licences.
