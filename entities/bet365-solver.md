---
name: bet365-solver
type: entity
category: tool
first_seen: 2027-01-02
last_updated: 2027-01-02
sources:
  - 0xARYA-bet365-solver.md
---

# bet365-solver

## What it is

The bet365-solver is a Rust project designed to generate the `X-Net-Sync-Term` header required by bet365 for its sportsbook, members area, and casino login pages. It achieves this by deconstructing and analyzing bet365's JavaScript obfuscation without executing the original script, effectively reverse-engineering the browser fingerprinting mechanism.

## How it works

The core of the bet365-solver lies in its ability to decompile and understand bet365's custom JavaScript virtual machine (VM). This VM interprets obfuscated JavaScript bytecode, which is used to fingerprint the browser and generate the necessary `X-Net-Sync-Term` header. The solver identifies the VM's opcodes by observing their effects on registers, rather than relying on fixed opcode numbers, as these can vary between bet365's different sections (casino, members, sportsbook).

Once the VM's behavior is understood, the solver can extract necessary information like encryption keys and constants from the JavaScript. It then reconstructs the header generation logic in Rust, mimicking the VM's execution flow to produce the correct `X-Net-Sync-Term` header. This process involves handling specific VM quirks, such as the handling of long strings and the register-based instruction pointer, to ensure accurate header generation.

## TWSC experience

Not yet tested by TWSC.

## Known limitations

The solver must replicate a bug in the sportsbook's script that truncates long lists of push topics to 1,023 characters; otherwise, it will not function correctly. Additionally, the solver notes that the `X-Net-Sync-Term` header's encryption key is consistent across visitors and the counter is sent unencrypted, implying that anyone who can find the key within the script can decrypt the header.

## Related

The bet365-solver interacts with browser fingerprinting mechanisms and JavaScript obfuscation techniques. While not explicitly mentioned in the provided source, related concepts in the TWSC knowledge base that are relevant to understanding its functionality include [browser-fingerprinting](../concepts/browser-fingerprinting.md) and [VM-based JavaScript obfuscation](../concepts/vm-based-javascript-obfuscation.md).


## Sources

- [https://github.com/0xARYA/bet365-solver](https://github.com/0xARYA/bet365-solver)
