# POS Incident Drill

Retail support teams need to spot a failed checkout terminal quickly, isolate it from healthy devices, and verify that service is restored. This small browser demo walks through that sequence using three fictional stores and one virtual POS terminal per store.

Everything runs offline in the browser. Open `index.html` directly. There is no installation, local server, internet connection, account, or API key required.

![30-second walkthrough showing an outage, the affected terminal in Issues Only, and a cleared list after recovery](pos-incident-drill.gif)

## Run locally

Open `index.html` in a modern browser such as Microsoft Edge, Chrome, or Firefox. On Windows, you can also run this from the demo folder in PowerShell:

```powershell
Start-Process .\index.html
```

## Walk through the incident

| Step | What you should see |
| --- | --- |
| **1. Simulate POS Outage** | Demo Store Birch’s POS-02 goes **Offline**. The totals change to **2 online** and **1 open issue**. |
| **2. Issues Only** | The list shows only POS-02. The totals still describe all three stores. |
| **3. Recover** | The totals return to **3 online** and **0 open issues**. The filtered list is empty. Turn off **Issues Only** to see all three terminals online. |

Reload the page to start over. The simulation is stored in memory and resets on reload.
