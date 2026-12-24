# Lagrange

## English overview

A honeypot and malware lab built with Java and Spring Boot. A fake Linux server lets attackers in and records what they do, a simulated computer runs the malware they bring, and signed rules let protected Linux machines block it before it starts. This is the design stage: there is no code yet.

## Che cos'è

Un sistema immunitario per computer Linux, in quattro pezzi:

1. una trappola che si fa attaccare e cattura i virus;
2. un laboratorio che li fa partire dentro un computer finto, scritto in Java;
3. un vaccino firmato, ricavato da quello che si è visto;
4. guardiani che bloccano quei virus sui computer da proteggere.

È un progetto di studio e di difesa. Non contrattacca, non sostituisce un antivirus e non contiene virus veri.

**Stato:** in progettazione, senza codice. Il progetto completo è nel [documento di design](docs/superpowers/specs/2026-12-24-lagrange-design.md).
