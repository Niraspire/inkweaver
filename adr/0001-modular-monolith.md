# ADR-0001: Modular Monolith for Initial Architecture

- Status: Accepted (initial)
- Date: 2026-12-28

## Context

Produk memiliki domain logic kompleks, tetapi belum memiliki kebutuhan deployment independen atau scale terpisah.

## Decision

Gunakan modular monolith. Pisahkan domain berdasarkan module boundaries dan contracts. Infrastruktur bisa dipisahkan kemudian jika profiling dan kebutuhan operasional membuktikan perlunya.

## Consequences

Positive: lebih cepat dikembangkan, dites, dan di-debug; tidak ada biaya distributed systems terlalu dini.  
Negative: disiplin import boundaries dan ownership modul harus dijaga.
