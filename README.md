<img src="./profile-banner.png" width="100%" alt="">

<div align="center">
  <h1>Jonathan Del Piero Manik</h1>
  <p><strong>Web &amp; Mobile Development · Game Development · 3D Animation</strong></p>
  <p>Information Technology student at Universitas Sumatera Utara, Indonesia</p>
  <p>
    <a href="#projects"><strong>Explore projects ↓</strong></a> ·
    <a href="#about-me">About me</a> ·
    <a href="https://www.instagram.com/jonathanmanik_/">Instagram ↗</a>
  </p>
</div>

## Projects

### ResQMesh · Offline SOS Relay

**Thesis prototype** · An Android app that relays SOS messages between nearby phones over Bluetooth Low Energy, even when the phones have no internet connection.

<details>
<summary><strong>Explore the mesh architecture</strong> · Flutter, Kotlin, BLE, SQLite</summary>

```mermaid
flowchart TD
    Source["Android phone"] -->|SOS over BLE| Relay["Nearby phones"]
    Relay -->|Relay over BLE| Gateway["Opt-in gateway"]
    Gateway -->|Internet sync| Server["Server"]
    Server -. ACK .-> Gateway
    Gateway -. ACK over BLE .-> Relay
```

- **Packet design** · Compresses an SOS into a 17-byte BLE payload. A persistent relay queue keeps forwarding it until an acknowledgment is received, with deduplication and adaptive backoff.
- **Android integration** · Native Kotlin handles BLE scanning and advertising. The app stores messages in SQLite and uses WorkManager for optional gateway sync.
- **Research tools** · The built-in monitor records experiment trials, hop counts, and signal strength, with CSV and JSON export. Physical-device validation of background recovery is ongoing.

[Research monitor](https://github.com/Pieng12/manet/blob/main/docs/research_monitor.md) · [Related Kotlin BLE library](https://github.com/Pieng12/Library-mesh)

</details>

[View ResQMesh source ↗](https://github.com/Pieng12/manet)

### Penginapan Cahaya Pangururan · Online Reservations

A lodging website where guests can check room availability, book a stay, and pay online through Midtrans Snap.

<details>
<summary><strong>Explore the reservation and payment flows</strong> · Laravel, Blade, Midtrans Snap</summary>

- **Room reservations** · Checks availability for the selected dates and creates a booking with a payment deadline.
- **Payment gateway** · Generates a Midtrans Snap checkout token and handles payment notifications via webhook to update the booking and transaction status.
- **Receptionist workflow** · Supports walk-in reservations and tracks direct payments or deposits alongside online bookings.

[Checkout code](https://github.com/Pieng12/Web-Penginapan-Cahaya-Pangururan/blob/main/app/Http/Controllers/PaymentController.php) · [Webhook handler](https://github.com/Pieng12/Web-Penginapan-Cahaya-Pangururan/blob/main/app/Http/Controllers/MidtransWebhookController.php)

</details>

[View Penginapan Cahaya source ↗](https://github.com/Pieng12/Web-Penginapan-Cahaya-Pangururan)

### eAudit · Offline-to-Online Auditing

An audit workflow that lets users continue working offline and bring their work online when a connection is available again.

### Pinjemin · Rental Marketplace

A Laravel marketplace that takes a rental from checking availability through booking, payment review, handover, and return.

<details>
<summary><strong>Explore the booking and payment flows</strong> · Laravel, PHP, Blade</summary>

- **Concurrent bookings** · MySQL feature tests cover simultaneous approvals to prevent double-booking the last available unit.
- **Payment workflow** · Supports payment proof review, refunds, and owner payouts.
- **Handover and return** · Records item condition during the rental lifecycle.

[Booking concurrency tests](https://github.com/Pieng12/Pinjemin/blob/transaction/tests/Feature/BookingConcurrencyTest.php) · [Booking and payment routes](https://github.com/Pieng12/Pinjemin/blob/transaction/routes/web.php)

</details>

[View Pinjemin source ↗](https://github.com/Pieng12/Pinjemin)

### Pahlawan Indonesia Semantic · Linked Data Catalog

A searchable catalog of Indonesia’s national heroes, with data modeled in RDF.

<details>
<summary><strong>Explore the data model</strong> · Laravel, EasyRDF, RDF</summary>

- **Structured data** · An RDF dataset captures facts about each hero. Laravel uses EasyRDF to run SPARQL queries.
- **Search** · Visitors can look up heroes by name, category, or island of origin.

[RDF dataset](https://github.com/Pieng12/Pahlawan-Indonesia-Semantic/blob/main/public/rdf/pin.rdf) · [SPARQL queries](https://github.com/Pieng12/Pahlawan-Indonesia-Semantic/blob/main/app/Http/Controllers/HeroController.php)

</details>

[View catalog source ↗](https://github.com/Pieng12/Pahlawan-Indonesia-Semantic)

[Browse all repositories ↗](https://github.com/Pieng12?tab=repositories)

## About me

I’m interested in cross-platform apps, modern web architecture, and the Semantic Web. Away from app development, I prototype gameplay with Unreal Engine Blueprints and explore 3D animation and environment design in Unreal Engine and Blender. I’m currently learning cloud integration and advanced environment workflows.

- **Web & data** · JavaScript, Laravel, Python, MySQL, Firebase
- **Mobile** · Flutter, Dart, Kotlin
- **Game development & 3D** · Unreal Engine Blueprints, Blender
- **Tools** · Git, VS Code
