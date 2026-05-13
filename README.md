# AIO_LCD

A custom-built LCD for a PC's Thermalright AIO that displays images, GIFs, videos, or the time, giving the AIO a more premium and functional look.

## Overview

- **Host PC → WiFi → Raspberry Pi Zero 2 W → HDMI driver → Round LCD**
- Upload content from the PC (image / GIF / MP4).
- Pi stores the last uploaded file and auto-plays it on boot.
- If nothing is uploaded, the screen stays black (no desktop, no UI).

## Features

- Looping playback for GIFs and MP4s.
- Last-content resume on boot.
- Simple HTTP upload endpoint on the Pi.
- Minimal PC-side uploader script.
- Designed for clean internal mounting in an AIO shroud.

## Wiring
<img width="671" height="322" alt="image" src="https://github.com/user-attachments/assets/608fee65-8e63-471a-8464-7e8389dba1ad" />



## 3D Models
<img width="692" height="494" alt="Screenshot 2026-05-13 13 17 22" src="https://github.com/user-attachments/assets/785bb32b-b14a-4c99-b82f-4211c48aacc3" />
<img width="468" height="502" alt="Screenshot 2026-05-13 13 17 13" src="https://github.com/user-attachments/assets/ff51c5d7-2c61-44ce-9c2d-84fc9f1e6a97" />
<img width="793" height="399" alt="Screenshot 2026-05-13 13 17 03" src="https://github.com/user-attachments/assets/c13acb7e-2de7-43d9-a94e-780e926591a6" />
<img width="744" height="625" alt="Screenshot 2026-05-13 13 16 47" src="https://github.com/user-attachments/assets/bc3557cc-0604-4fbe-a288-ee8f60db1fc5" />
<img width="829" height="452" alt="Screenshot 2026-05-13 13 16 34" src="https://github.com/user-attachments/assets/eab3daec-c6cf-4b2e-9561-2722d41b5f1c" />
<img width="806" height="471" alt="Screenshot 2026-05-13 13 15 52" src="https://github.com/user-attachments/assets/a342b7bd-d301-471b-98c5-5af14e5f45bf" />
<img width="717" height="713" alt="Screenshot 2026-05-13 13 15 36" src="https://github.com/user-attachments/assets/4b68c3e8-21a7-42df-a7a8-3f92f905fb66" />
<img width="787" height="713" alt="Screenshot 2026-05-13 13 15 27" src="https://github.com/user-attachments/assets/6334be69-8a79-42ba-9fd6-fd8d0700155d" />
<img width="577" height="694" alt="Screenshot 2026-05-13 13 15 07" src="https://github.com/user-attachments/assets/702afb1f-cde4-465b-9531-77b97219a4c3" />
<img width="693" height="712" alt="Screenshot 2026-05-13 13 14 54" src="https://github.com/user-attachments/assets/2d53b1ff-bd80-4df9-83a1-8ec38a3962f0" />

<img width="653" height="581" alt="Screenshot 2026-05-13 13 14 09" src="https://github.com/user-attachments/assets/a472c4ff-53ae-4bb5-bc95-eef3d3e09aa9" />

<img width="354" height="252" alt="Screenshot 2026-05-13 13 14 27" src="https://github.com/user-attachments/assets/674d9e68-4a1c-4556-a511-acb920b9160f" />


## BOM

| Item                       | Description                               | Qty | Price  | Link |
|---------------------------|-------------------------------------------|-----|--------|------|
| Mini‑HDMI cable           | Ultra‑thin HDMI cable for Pi → LCD        | 1   | £3.28  |[LINK](https://www.aliexpress.com/item/1005010428345434.html)|
| Micro‑USB cable           | Power delivery for Pi and LCD             | 2   | £0.75  |[LINK](https://www.aliexpress.com/item/1005006135009963.html)|
| Raspberry Pi Zero 2W      | Computer that drives the LCD              | 1   | £14.40  |[LINK](https://thepihut.com/products/raspberry-pi-zero-w?variant=31901049749566&country=GB&currency=GBP&utm_medium=product_sync&utm_source=google&utm_content=sag_organic&utm_campaign=sag_organic&gad_source=1&gad_campaignid=11284298573&gclid=CjwKCAjwnN3OBhA8EiwAfpTYevEBa2KHGgwrYWmlaEMBvTMTWnJW67xdDjyH5iX81vgLJoVPeRDztxoCtM0QAvD_BwE)|
| 9‑Pin to Dual USB Adapter | Adapter for motherboard → USB power       | 1   | £0.76  |[LINK](https://www.aliexpress.com/item/1005008162615589.html)|
| LCD                       | Display for AIO                           | 1   | £30.99 |[LINK](https://www.aliexpress.com/item/1005011869877146.html)|
|TOTAL                        |                                           |    | £50.18 |      

