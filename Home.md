# M2 Design Document: Gecko Enclosure Humidity Advisor

CS 370 Term Project. Authors: Gerritt Ewing, Zoe Ebert. Status: draft, snapshot of 2026-10-28.

The same content is available as a PDF: [`docs/M2_DesignDoc.pdf`](https://github.com/Crinsp/CS370-Term-Project/blob/main/docs/M2_DesignDoc.pdf). The working draft that the team edits is [`docs/DESIGN.md`](https://github.com/Crinsp/CS370-Term-Project/blob/main/docs/DESIGN.md); these pages are a readable copy of the PDF snapshot and may lag behind it.

Items marked **[Pi: unverified]** still need real evidence from the Pi. Items marked **[proposed]** await confirmation from both partners.

**User:** Rosalie Endris, keeper of a gecko. The device is advisory only: it senses, logs, analyzes and displays on a LAN dashboard. It never controls the humidifier, and it works with the network cable unplugged. Two sensors cooperate in one pipeline: a DHT11 (temperature and humidity, GPIO) and a TSL2591 (light, I2C). They run at different rates and interfaces, and the hub reconciles them into one fused snapshot.

## Pages

1. [Architecture](Architecture): diagram with rates, IPC contract, liveness states
2. [Mechanism mapping](Mechanism-mapping): menu items E and D
3. [Failure-mode table](Failure-mode-table)
4. [Storage and data](Storage-and-data): record layout, rates, retention, power loss
5. [Constraints and substitutions](Constraints-and-substitutions), with the Pi evidence for both sensors
6. [Evaluation plan](Evaluation-plan)
7. [Ownership map and AI-use plan](Ownership-and-AI-use-plan)
