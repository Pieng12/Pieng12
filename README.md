<img src="./profile-banner.png" width="100%" alt="">

<div align="center">
  <h1>Jonathan Del Piero Manik</h1>
  <p><strong>Web &amp; Mobile Development · Game Development · 3D Animation</strong></p>
  <p>Information Technology student at Universitas Sumatera Utara, Indonesia</p>
  <p><img src="https://readme-typing-svg.demolab.com/?font=JetBrains+Mono&amp;weight=700&amp;size=20&amp;duration=2400&amp;pause=250&amp;color=2D9146&amp;center=true&amp;vCenter=true&amp;repeat=false&amp;width=220&amp;height=32&amp;lines=Keep+trying." width="220" height="32" alt="Keep trying."></p>
  <p>
    <a href="#projects"><strong>🧩 Projects</strong></a> ·
    <a href="#github-activity"><strong>📊 Activity</strong></a> ·
    <a href="#about-me">👋 About</a> ·
    <a href="https://www.instagram.com/jonathanmanik_/">Instagram</a>
  </p>
</div>

## Projects

### 📡 ResQMesh · Offline SOS Relay

**Thesis prototype** · An Android app that relays SOS messages between nearby phones over Bluetooth Low Energy, even when the phones have no internet connection.

<details>
<summary><strong>Follow an SOS through the mesh</strong> · Flutter, Kotlin, BLE, SQLite</summary>

```mermaid
flowchart TD
    Source(["Create SOS on Android"]) --> Store["Save to SQLite"]
    Store -->|17 bytes over BLE| Relay["Nearby phones store and relay"]
    Relay -->|BLE relay| Gateway["Opt-in internet gateway"]
    Gateway -->|WorkManager sync| Server[("Server")]
    Server -. ACK .-> Gateway
    Gateway -. BLE ACK .-> Relay

    classDef offline fill:#102e26,stroke:#3fb68d,color:#e5fff1,stroke-width:1.5px
    classDef online fill:#102a45,stroke:#63aaf2,color:#eaf5ff,stroke-width:1.5px
    class Source,Store,Relay offline
    class Gateway,Server online
    linkStyle default stroke:#658c7c,stroke-width:1.6px
    linkStyle 4,5 stroke:#4c96d7,stroke-width:2px
```

Green nodes operate offline over Bluetooth. The blue nodes handle internet sync. Dashed arrows show the acknowledgment (ACK) returning to the mesh.

- **Packet design** · Compresses an SOS into a 17-byte BLE payload. A persistent relay queue keeps forwarding it until an acknowledgment is received, with deduplication and adaptive backoff.
- **Android integration** · Native Kotlin handles BLE scanning and advertising. The app stores messages in SQLite and uses WorkManager for optional gateway sync.
- **Research tools** · The built-in monitor records experiment trials, hop counts, and signal strength, with CSV and JSON export. Physical-device validation of background recovery is ongoing.

[Research monitor](https://github.com/Pieng12/manet/blob/main/docs/research_monitor.md) · [Related Kotlin BLE library](https://github.com/Pieng12/Library-mesh)

</details>

[View ResQMesh source ↗](https://github.com/Pieng12/manet)

### 🏨 Penginapan Cahaya Pangururan · Online Reservations

A lodging website where guests can check room availability, book a stay, and pay online through Midtrans Snap.

<details>
<summary><strong>Explore the reservation and payment flows</strong> · Laravel, Blade, Midtrans Snap</summary>

- **Room reservations** · Checks availability for the selected dates and creates a booking with a payment deadline.
- **Payment gateway** · Generates a Midtrans Snap checkout token and handles payment notifications via webhook to update the booking and transaction status.
- **Receptionist workflow** · Supports walk-in reservations and tracks direct payments or deposits alongside online bookings.

[Checkout code](https://github.com/Pieng12/Web-Penginapan-Cahaya-Pangururan/blob/main/app/Http/Controllers/PaymentController.php) · [Webhook handler](https://github.com/Pieng12/Web-Penginapan-Cahaya-Pangururan/blob/main/app/Http/Controllers/MidtransWebhookController.php)

</details>

[View Penginapan Cahaya source ↗](https://github.com/Pieng12/Web-Penginapan-Cahaya-Pangururan)

### 📋 eAudit · Offline-to-Online Auditing

An audit workflow that lets users continue working offline and bring their work online when a connection is available again.

### 📦 Pinjemin · Rental Marketplace

A Laravel marketplace that takes a rental from checking availability through booking, payment review, handover, and return.

<details>
<summary><strong>Explore the booking and payment flows</strong> · Laravel, PHP, Blade</summary>

- **Concurrent bookings** · MySQL feature tests cover simultaneous approvals to prevent double-booking the last available unit.
- **Payment workflow** · Supports payment proof review, refunds, and owner payouts.
- **Handover and return** · Records item condition during the rental lifecycle.

[Booking concurrency tests](https://github.com/Pieng12/Pinjemin/blob/transaction/tests/Feature/BookingConcurrencyTest.php) · [Booking and payment routes](https://github.com/Pieng12/Pinjemin/blob/transaction/routes/web.php)

</details>

[View Pinjemin source ↗](https://github.com/Pieng12/Pinjemin)

### 🗂️ Pahlawan Indonesia Semantic · Linked Data Catalog

A searchable catalog of Indonesia’s national heroes, with data modeled in RDF.

<details>
<summary><strong>Explore the data model</strong> · Laravel, EasyRDF, RDF</summary>

- **Structured data** · An RDF dataset captures facts about each hero. Laravel uses EasyRDF to run SPARQL queries.
- **Search** · Visitors can look up heroes by name, category, or island of origin.

[RDF dataset](https://github.com/Pieng12/Pahlawan-Indonesia-Semantic/blob/main/public/rdf/pin.rdf) · [SPARQL queries](https://github.com/Pieng12/Pahlawan-Indonesia-Semantic/blob/main/app/Http/Controllers/HeroController.php)

</details>

[View catalog source ↗](https://github.com/Pieng12/Pahlawan-Indonesia-Semantic)

## GitHub activity

### 📅 Contribution calendar

<p align="center">
  <a href="https://github.com/Pieng12"><img src="https://ghchart.rshah.org/2ea043/Pieng12" width="663" alt="Green heatmap of Pieng12’s daily GitHub contributions over the past year"></a>
</p>

Each square is a day. [Open my GitHub profile to inspect individual dates ↗](https://github.com/Pieng12).

### 💻 Public repositories and languages

<p align="center">
  <a href="https://github.com/Pieng12?tab=repositories"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.github.com%2Fsearch%2Frepositories%3Fq%3Duser%3APieng12&amp;query=%24.total_count&amp;label=Repositories&amp;color=238636&amp;logo=github&amp;style=for-the-badge" alt="Public repository count for Pieng12. Click to browse repositories."></a>
</p>

<p align="center">
  <img src="https://github-readme-stats-fast.vercel.app/api/top-langs?username=Pieng12&amp;layout=compact&amp;langs_count=8&amp;card_width=460&amp;bg_color=0d1117&amp;title_color=7ee787&amp;text_color=c9d1d9&amp;border_color=30363d" width="460" alt="Breakdown of languages by code size across public repositories by Pieng12">
</p>

## About me

I’m interested in cross-platform apps, modern web architecture, and the Semantic Web. Away from app development, I prototype gameplay with Unreal Engine Blueprints and explore 3D animation and environment design in Unreal Engine and Blender. I’m currently learning cloud integration and advanced environment workflows.

<details>
<summary><strong>🧰 Tech stack</strong></summary>

**🌐 Web & data**  
<img src="https://skillicons.dev/icons?i=js,laravel,python,mysql,firebase&amp;theme=dark" height="36" alt="JavaScript, Laravel, Python, MySQL, Firebase">

**📱 Mobile**  
<img src="https://skillicons.dev/icons?i=flutter,dart,kotlin&amp;theme=dark" height="36" alt="Flutter, Dart, Kotlin">

**🎮 Games & 3D**  
<img src="https://skillicons.dev/icons?i=unreal,blender&amp;theme=dark" height="36" alt="Unreal Engine Blueprints and Blender">

**🛠️ Tools**  
<img src="https://skillicons.dev/icons?i=git,vscode&amp;theme=dark" height="36" alt="Git and Visual Studio Code">

</details>

