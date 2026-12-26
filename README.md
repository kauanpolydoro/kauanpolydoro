<h1 align="center">
  <picture>
    <source media="(max-width: 480px)" srcset="assets/kauan-polydoro-mobile.png" />
    <img width="100%" src="assets/kauan-polydoro.png" alt="Kauan Polydoro, Senior Backend Software Engineer" />
  </picture>
</h1>

<p align="center">
  <a href="https://cv.kauan-polydoro.com.br/"><strong>Portfolio</strong></a> ·
  <a href="https://cv.kauan-polydoro.com.br/resume/">Résumé</a> ·
  <a href="https://www.linkedin.com/in/kauan-polydoro/">LinkedIn</a> ·
  <a href="mailto:kauan.polydoro@gmail.com">Email</a>
</p>

I'm the primary author of the **TypeScript** backend for the warehouse management system (WMS) at **i9 Supply**.
Since 2017, I've worked on [21 logistics projects](https://cv.kauan-polydoro.com.br/#footprint), from inventory rules in **Oracle PL/SQL** to distributed services and **Rust** connectors for industrial equipment.

[![21 projects by system. 15 involved warehouse management (WMS), 10 warehouse control (WCS) and 3 yard management (YMS).](assets/projects.svg)](https://cv.kauan-polydoro.com.br/#footprint)

Each column represents one project.
Five paired WMS with WCS, and two paired WMS with yard management (YMS).

## Warehouse automation

My work spans receiving, storage, inventory control, picking and shipping.
For automated moves, the WMS records the load, origin and destination in a transport order.

<p align="center">
  <a href="https://cv.kauan-polydoro.com.br/#projects">
    <picture>
      <source media="(max-width: 960px)" srcset="assets/warehouse-mobile.svg" />
      <img src="assets/warehouse.svg" alt="The WCS reads transport orders from the WMS and reports status updates. Adapters translate commands and equipment events over TCP/IP, OPC UA or HTTP." />
    </picture>
  </a>
</p>

The warehouse control system (WCS) coordinates equipment, tracks each load and updates the order status.
I work on routing, recirculation and recovery when equipment reports a fault.

I designed the middleware that gives the WCS a common interface for commands, events and errors across conveyors, sorters, stacker cranes and AGVs.
I wrote the TCP/IP and OPC UA connectors in Rust and built an equipment simulator so we can test integrations without access to the machines.

[**Sorter simulator**](https://cv.kauan-polydoro.com.br/#sorter-title) · [Project portfolio](https://cv.kauan-polydoro.com.br/#projects)

## Engineering decisions

**Transactional consistency**

I persist routing decisions and their outbox entries within the same transaction.
Command delivery and physical execution are tracked independently, since a missing acknowledgement can leave the actual state of the equipment uncertain.

**Architectural boundaries**

I keep business rules independent of persistence, messaging and equipment protocols.
A change in a controller's communication protocol should remain isolated within its adapter.
Dependency boundaries are enforced automatically in CI.

**Legacy modernization**

I approach modernization by identifying business invariants and transaction boundaries before extracting rules from PL/SQL.
We migrate incrementally to TypeScript and PostgreSQL, preserving operational behavior through end-to-end tests.

**Production observability**

I design for incident investigation.
Given a load identifier, I want to reconstruct which business rule selected its destination, which commands were issued, what the equipment reported and where the physical and logical states diverged.

## Technology stack

[![Backend with TypeScript, Node.js, Bun and Rust. Data with PostgreSQL, Oracle, PL/SQL and SQL Server. Integration with RabbitMQ, Redis, OPC UA and TCP/IP. Observability with OpenTelemetry, Prometheus, Grafana and Loki.](assets/stack.svg)](https://cv.kauan-polydoro.com.br/#expertise)

## Education

[![Systems Analysis and Development at Opet (2015-2017), Postgraduate Degree in Web Development with Modern Frameworks at UTFPR (2021-2023), and MBA in Software Engineering at the University of São Paulo (2024-2026).](assets/education.svg)](https://cv.kauan-polydoro.com.br/#education)

[**Academic background**](https://cv.kauan-polydoro.com.br/#education) · [Node.js certificate](https://app.rocketseat.com.br/certificates/62e0453c-198f-47c4-af06-9cc00525ab1d)
