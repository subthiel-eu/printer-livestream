# 🖨️ Drucker-Livestream: Bambu Lab → eigene Website

**Self-hosted Livestream für Bambu-Lab-3D-Drucker** — die Kamera des Druckers landet
als WebRTC/MSE-Stream auf deiner eigenen Website, gesteuert über den Jobnamen:
Nur Drucke mit dem Präfix `live_` sind öffentlich. Inklusive **Selbstheilung**
nach Container-Neustarts und optionalem YouTube-Restream für viele Zuschauer.

*English: Self-hosted livestream pipeline for Bambu Lab printers (go2rtc + n8n +
Traefik) with job-name-based privacy gating and a self-healing reconcile loop.
The docs are in German — the code speaks for itself.*

Live zu sehen auf **[subthiel.eu/live](https://subthiel.eu/live)** — die Geschichte
dahinter gibt's im [Blog](https://shop.subthiel.eu/blogs/neuigkeiten).

```
[Bambu H2S/X1/P1] --RTSPS:322--> [go2rtc] --Traefik/TLS--> stream.example.com --> Browser (WebRTC/MSE)
[Bambu H2S/X1/P1] --MQTT:8883--> [n8n]    --REST--> [go2rtc]        (Stream an/aus je nach Jobname)
                                 [n8n]    --GET /webhook/printers--> Website (Status-JSON)
                                 [n8n]    --Schedule 1 min--> Reconcile (Selbstheilung)
```

## Was ist drin?

| Datei | Zweck |
|---|---|
| `docker-compose.yml` | go2rtc-Stack mit Traefik-Labels (nur `/api/ws` + `/api/frame.jpeg` öffentlich) |
| `n8n-workflow.json` | Kompletter n8n-Workflow: MQTT-Trigger, `live_`-Gating, Status-Webhook, **Reconcile-Zweig**, YouTube-Zweig |
| `frontend-example/index.html` | Minimaler Standalone-Player (MSE über WebSocket) + Statusanzeige |

## Die Kernideen

1. **Privacy by Jobname:** n8n lauscht per MQTT auf die Drucker-Reports. Nur wenn
   ein Job mit `live_` beginnt, legt n8n den go2rtc-Stream per REST-API an —
   endet der Job, wird er wieder gelöscht. Eine gespeicherte Stream-URL liefert
   danach 404. Deine Werkstatt ist nie ungewollt öffentlich.
2. **Kein Secret verlässt das Netz:** go2rtc läuft ohne Ports zur Außenwelt
   (außer WebRTC-Medien); Traefik published ausschließlich die zwei lesenden
   Endpunkte. Access-Codes stehen nur im n8n-Workflow.
3. **Selbstheilung:** go2rtc hält Streams nur im RAM. Startet der Container
   mitten in einem Druck neu (Stromausfall, Update …), stellt ein minütlicher
   Reconcile-Zweig in n8n den Stream automatisch wieder her — PUT nur, wenn er
   fehlt, damit laufende Zuschauer-Verbindungen nicht abreißen.
   ([Das war ein Serverausfall-Learning.](https://shop.subthiel.eu/blogs/neuigkeiten))
4. **Skalierung optional:** Ein FFmpeg-Restreamer schickt den Stream zusätzlich
   zu YouTube Live — ein Upload, YouTube macht das Fan-out.

## Quickstart

1. **Drucker:** LAN-Mode-Zugangscode notieren (Display → Einstellungen → LAN Only
   Mode muss *nicht* aktiv sein, der Access-Code reicht).
2. **go2rtc:** `docker-compose.yml` anpassen (Domain, LAN-IP-Kandidaten,
   Traefik-Namen) und deployen.
3. **n8n:** `n8n-workflow.json` importieren, `REPLACE_SERIAL` / `REPLACE_IP` /
   `REPLACE_ACCESS_CODE` in **allen drei** Code-Nodes ersetzen, MQTT-Credential
   je Drucker anlegen (`mqtts://<drucker-ip>:8883`, User `bblp`, Passwort =
   Access-Code, „Reject Unauthorized" aus), Workflow aktivieren.
4. **Website:** `frontend-example/index.html` als Startpunkt nehmen — Status-JSON
   pollen, Video per MSE/WebRTC anbinden.
5. **Testdruck:** Datei mit Präfix `live_` drucken → Stream geht automatisch an.

## 📖 Die komplette Schritt-für-Schritt-Anleitung

Dieses Repo ist der Code. Die **ausführliche Anleitung als PDF** — mit
Port-Forwarding (WebRTC durch die Firewall), Cloudflare-DNS-Setup,
YouTube-Restream-Einrichtung, Multi-AMS-Filament-Auflösung und einem
Troubleshooting-Kapitel aus echten Ausfällen — gibt es im Subthiel-Shop:

**→ [PDF-Guide im Shop](https://shop.subthiel.eu/products/drucker-livestream-guide)**

Damit unterstützt du auch die Weiterentwicklung dieses Setups. 🧡

## Voraussetzungen

- Bambu-Lab-Drucker mit Kamera (getestet: H2S; X1/P1-Serie mit identischem
  MQTT-Schema)
- Docker-Host im selben Netz wie der Drucker (z. B. Unraid, NAS, Mini-PC)
- Laufender Traefik (oder anderer Reverse Proxy — Labels entsprechend übersetzen)
- n8n-Instanz (self-hosted)
- Eigene Domain

## Lizenz

MIT — siehe [LICENSE](LICENSE). Über einen Stern ⭐ oder einen Besuch im
[Shop](https://shop.subthiel.eu) freuen wir uns.
