---
name: diagram-analyzer
description: Analyze, explain, and generate documentation from Draw.io diagrams.
---

# Diagram Analyzer

Use this skill when you need to:
- Explain a homelab architecture diagram
- Generate documentation from a diagram
- Cross-reference a diagram with actual infrastructure
- Identify missing or outdated parts
- Propose improvements based on the diagram

## Diagram Location
Main diagram: `diagrams/mpb-homelab.drawio`
Additional diagrams in `diagrams/` directory

## Analysis Capabilities
- Parse Draw.io diagram structure
- Extract labels, notes, and connections
- Identify network topology (routers, switches, servers)
- Map IP addressing and VLAN assignments
- Detect service dependencies
- Find inconsistencies between diagram and reality

## Common Operations
- Generate a text-based representation of the diagram
- Identify what the diagram shows vs what actually exists
- Suggest missing nodes or connections
- Propose improvements to the network design
- Create documentation sections based on the diagram

## Notes
- Draw.io diagrams are XML-based and can be quite large
- The main diagram is likely the primary reference
- Other diagrams may focus on specific subsystems
- Keep diagrams synchronized with actual infrastructure
- Diagrams should include IP addresses, VLAN IDs, and service names