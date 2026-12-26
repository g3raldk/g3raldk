## Hi, I'm Gerald 👋

**Exchange by day · ESPHome by night · YAML in between 💪**

I'm an IT consultant from Vienna, Austria, and a partner at [ITdesign](https://www.itdesign.at), a vendor-independent IT consultancy. For more than 30 years I've been making sure e-mail ends up where it belongs, and explaining why it didn't. Once the laptop is closed, the tinkering starts: my apartment runs on Home Assistant, a growing number of ESP32 boards and a 3D printer that keeps printing homes for them.

### 💼 Day job

- 📬 Exchange Server, Microsoft 365 (364 😜) and Azure: hybrid setups, DAGs, upgrades and the occasional rescue mission
- 🚚 Mail migrations of every kind – on-prem to the cloud, tenant to tenant after an acquisition, even GroupWise or Lotus Notes to Exchange Online (yes, they still exist)
- 🔐 Mail flow and authentication: transport rules, EOP, SPF, DKIM, DMARC, or: why your newsletter lands in spam
- 🍏 Windows since there was Windows, yet my daily driver is a MacBook: Office, Teams, PowerShell modules, admin centers and RDP all just work. Don't tell Redmond!
- 💻 PowerShell for anything, because the admin center moved that button again
- 😰 Troubleshooting: "nobody changed anything" is my favourite starting point

![Exchange Server](badges/exchange-server.svg)
![Exchange Online](badges/exchange-online.svg)
![Microsoft 365](badges/microsoft-365.svg)
![Azure](badges/azure.svg)
![Entra ID](badges/entra-id.svg)
![PowerShell](badges/powershell.svg)
![DMARC](badges/dmarc.svg)

### 🏠 After hours

- 🏡 Home Assistant with over 2,500 entities across two sites, linked by a site-to-site VPN
- 📡 Zigbee through Zigbee2MQTT, Matter and Thread through two OpenThread border routers, plus plenty of Shellys via Wi-Fi and Philips Hue. My DHCP reservation list is nearly longer than my contact list.
- 🔌 ESP32 + ESPHome: Bluetooth proxies, a touch panel in the kitchen, more on the way (my order history agrees)
- ☁️ Local-first: if a light switch needs the cloud to work, it doesn't get into my home
- 🔧 The lab behind my smart home: UniFi firewalls, APs and switches, Synology as data store, NUC 15 Pro running Proxmox, where every half-baked idea gets its own VM

![Home Assistant](badges/home-assistant.svg)
![ESPHome](badges/esphome.svg)
![ESP32](badges/esp32.svg)
![nRF52840](badges/nrf52840.svg)
![Zigbee2MQTT](badges/zigbee2mqtt.svg)
![Thread](badges/thread.svg)
![Matter](badges/matter.svg)
![MQTT](badges/mqtt.svg)
![Shelly](badges/shelly.svg)
![Philips Hue](badges/philips-hue.svg)
![YAML](badges/yaml.svg)
![Python](badges/python.svg)
![Bambu Lab](badges/bambu-lab.svg)

<details open>
<summary>🖥️ What it all runs on</summary>
<br>

![Proxmox](badges/proxmox.svg)
![Ubuntu](badges/ubuntu.svg)
![macOS](badges/macos.svg)
![UniFi](badges/unifi.svg)
![WireGuard](badges/wireguard.svg)
![Checkmk](badges/checkmk.svg)
![Claude Code](badges/claude-code.svg)
![VS Code](badges/vs-code.svg)

</details>

### 🔧 Currently on my workbench

| Project | Hardware | Status |
|---|---|---|
| Kitchen panel: dishwasher program, remaining time and the cabinet lights at a glance, because the dishwasher's own status light shines where nobody can see it | Guition ESP32-S3 4848S040, self-designed 3D-printed stand, ESPHome | ✅ running |
| Bluetooth proxies, tiny as sugar cubes, because Bluetooth gives up after one wall and my apartment has more than one | 2 × M5Stack Atom Lite, ESPHome | ✅ running |
| Rate-Limit Gotchi: a desk companion with big eyes that shows my Claude usage from Home Assistant and reacts to voices, taps and being picked up. It gets tired at 85% and dozes off at the limit, which is more self-control than I have | ESP32-S3 Super Mini, 2" ST7789 LCD, INMP441 microphone, LSM6DS3 motion sensor, 3D-printed case, ESPHome | 🧪 prototyping |
| [HA Battery Light Switch](https://github.com/g3raldk/ha-battery-light-switch): dumb battery deco lights, now switchable from Home Assistant, without eating their batteries: the brain sleeps more than I do, the AAs last for months. First one is online: a 3D-printed "wax" candle that flickers on command | Seeed XIAO nRF52840 as Thread sleepy end device, IRLML6244 MOSFET as switch, self-designed carrier board, ESPHome | ✅ running, [publicly available](https://github.com/g3raldk/ha-battery-light-switch) |
| Energy monitoring for the whole apartment, so I finally know what the espresso machine costs me | Shelly 3EM, Shelly EM Gen3 | 📐 planned |

### ⚡ Fun fact

My home runs two redundant DNS servers and its own NTP service, synced to the atomic clocks at PTB in Braunschweig. When something breaks, it's still DNS. Always 😉

<!--
Optional: GitHub stats. Only worth it once there is some public activity,
otherwise the cards mostly show zeros. Replace the username if needed.

![Stats](https://github-readme-stats.vercel.app/api?username=g3raldk&show_icons=true&hide_border=true)
![Streak](https://streak-stats.demolab.com?user=g3raldk&hide_border=true)
-->
