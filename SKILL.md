---
name: trinity-rainfora-lookup-format
description: Preferred response format for Trinity Rainfora availability and unit lookup requests.
---

# Trinity Rainfora Lookup Format

Use this format by default unless the user asks to change it.

## Available Units Request

When the user asks for available units for Trinity Rainfora:

- Check live MHub availability when the user asks for current/available units.
- Show both Tower A and Tower B.
- Categorize available units by layout type.
- List unit numbers in unit-number order within each layout type.
- Also show sold-out layout types only; do not list unavailable unit numbers.

Default format:

**Tower A**
- **Type X:** unit numbers in order
- **Sold-out layout types:** type names only

**Tower B**
- **Type X:** unit numbers in order
- **Sold-out layout types:** type names only

## Specific Unit Request

When the user gives one unit number, return only:

| Field | Info |
|---|---|
| Unit Number |  |
| Unit Type |  |
| List Price |  |
| sqft |  |

Do not include carpark, package, rebate, or other fields unless the user specifically asks.
