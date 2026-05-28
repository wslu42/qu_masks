# Mini Foundry Collaboration Hub

This repository is a public collaboration space for communicating mini-foundry workflows, design-intake expectations and process assumptions with external partners and customers.

The goal of this repository is to make early technical communication more structured, transparent, and reusable. It is intended for public-facing examples, templates, documentation, and non-confidential project coordination.

## What this repository is for

This repo is used to share:

* Public project templates for customer design intake
* Example folder structures for foundry-style collaboration
* Non-confidential design and process assumptions
* Public design-rule notes and layout-preparation guidance
* Frequently asked questions for new collaborators

## What this repository is NOT for

This repo should not be used to share:

* Customer-confidential layout files
* Proprietary process recipes
* Mask data, GDS/OAS files, or full design databases
* Unreleased device performance data
* Private customer names, business terms, or pricing
* Export-controlled or restricted technical information
* Any data covered by NDA unless it has been explicitly cleared for public release

## Suggested workflow

1. Start with the relevant template in this repository.
2. Create a project folder using a non-confidential project name.
3. Fill in public-level assumptions, goals, and open questions.
4. Move sensitive files and private discussions to the approved private channel.
5. Use this repository only as the public-facing reference layer.

## Example project folder

```text
public_examples/example_customer_alpha/
├── 00_project_overview.md
├── 01_design_intake.md
├── 02_process_assumptions.md
└── 03_simulation_notes.md
```

## Public/private boundary

When in doubt, keep the information private. Public examples should use synthetic data, sanitized diagrams, generic customer names, and simplified device descriptions.

A good public statement:

> The test vehicle includes CPW resonators with multiple linewidths to evaluate process sensitivity.

A bad public statement:

> Customer X submitted a 6-qubit chip using their proprietary coupler geometry on Layer 17 with target frequency 5.12 GHz.

## Contact

For private design files, NDA-covered discussions, or customer-specific process information, please use the approved private communication channel.
