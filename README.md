<p align="center"><img src="icons/logo.png" alt="Hunt Keys logo" width="140"></p>

# Hunt Keys

**Open the app: https://gabrielsnowboy.github.io/Hunt-Keys/**

A typing trainer for Microsoft Defender advanced hunting. You type 100 real KQL queries that follow one phishing investigation, from finding a device to confirming it was compromised. After each query you see what it does, how to read the results, and a deeper query to add on.

## What you'll practice

1. Find the device
2. Know the device
3. Trace the email
4. Prove the click
5. Follow the click onto the device
6. Look for footholds
7. Check the identity
8. Confirm and scope

The **Confirm compromise** tab explains what evidence moves a case from "clicked" to "compromised".

## Install it

- **Android (Chrome or Edge):** open the app and tap **Install app**, or use the browser menu and choose **Add to Home screen**.
- **iPhone or iPad (Safari):** tap **Share**, then **Add to Home Screen**.
- **Windows or Mac (Chrome or Edge):** click **Install app**, or the install icon in the address bar.

It works offline after the first visit. Your progress and case details stay in your own browser and are never uploaded.

## Use your own values

Open **Case details** to replace the example device, user, domain and IP with values from your own investigation. Copy any finished query into Advanced hunting in the Microsoft Defender portal.

## Notes

- Table and column names follow Microsoft's advanced hunting schema reference.
- Email and click tables need Microsoft Defender for Office 365. Entra sign-in risk data needs Entra ID P2.
- Advanced hunting keeps about 30 days of data.
