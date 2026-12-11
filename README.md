# Haulight open beta

Roleplay for Euro Truck Simulator 2 and American Truck Simulator: driver needs, an F9 tablet, a working day and a dispatcher.

![Haulight](banner.jpg)

**Download:** [Releases](https://github.com/therealfrss/haulight-beta/releases/latest) · **Bugs and ideas:** Discord [TO CONFIRM: invite link]

```
HAULIGHT 0.2.1 BETA
Roleplay for Euro Truck Simulator 2 and American Truck Simulator

This is a beta: you will find bugs. Please tell us (see "Found a problem" below).

YOU NEED
- Windows 10 or 11 (64-bit) and the game on Steam
- Tested on ETS2 [TO CONFIRM: version] and ATS [TO CONFIRM: version]
- The game running on DirectX 12 (the installer switches it)
- ReShade 6.8.0 with add-on support (the installer downloads it from reshade.me)

INSTALL
1. Close the game.
2. Unzip the whole folder (don't run it from inside the zip).
3. Double-click Install.bat. It asks before it replaces anything.
4. Start the game from Steam with "Play Euro Truck Simulator 2 (64-bit)".
5. First time only: open Mod Manager, enable "Haulight HUD" and reload the profile.
6. In the game, F9 opens the tablet. Home opens the ReShade menu; the Haulight tab has the settings.

UNINSTALL
Uninstall.bat removes Haulight. ReShade and the DirectX 12 setting stay.

WHAT IT DOES
- Your driver has needs: hunger, thirst, toilet, hygiene, fatigue and morale. When one gets critical, your view blurs.
- The F9 tablet: needs, wallet, job, dispatcher, messages and CB radio, GPS with route and 3D map, company, service,
  accounting, my cab, logbook, passport, goals. In English or Romanian.
- The working day: tachograph, breaks anywhere with the parking brake on, weekly pay and a driver score.
- Nelu the dispatcher offers real jobs from the Freight Market or Quick Jobs. Nelu is a made-up character.
- Haulight never writes to your game save and never touches your in-game money.

KNOWN ISSUES
- DirectX 12 only. On DirectX 11 the tablet doesn't show.
- Another graphics mod that uses dxgi.dll (another ReShade or preset) stops Haulight from loading.
- Sleep and breaks that move the game clock need the game's console (g_developer and g_console in config.cfg).
  Without it the clock stays, everything else works.
- The game's own fatigue meter is separate from ours.
- Walking around the truck is experimental.
- Not tested with TruckersMP.

FOUND A PROBLEM
1. Close the game.
2. Double-click Send-Logs.bat. It puts Haulight-logs-<date>.zip on your Desktop.
3. Send the zip to the #bugs channel on Discord: [TO CONFIRM: invite link] with two lines: what you did and what happened.
```

## Română

```
HAULIGHT 0.2.1 BETA
Roleplay pentru Euro Truck Simulator 2 și American Truck Simulator

E un beta: o să găsești greșeli. Spune-ne de ele (vezi „Ai găsit o problemă” mai jos).

CE ÎȚI TREBUIE
- Windows 10 sau 11 (64 de biți), jocul cumpărat pe Steam
- Testat pe ETS2 [DE CONFIRMAT: versiune] și ATS [DE CONFIRMAT: versiune]
- Jocul pornit pe DirectX 12 (instalarea îl trece singură)
- ReShade 6.8.0 cu suport pentru add-on-uri (instalarea îl ia singură de pe reshade.me)

INSTALARE
1. Închide jocul.
2. Dezarhivează tot folderul (nu porni din arhivă).
3. Dublu clic pe Install.bat. Te întreabă înainte să înlocuiască ceva.
4. Pornește jocul din Steam cu „Play Euro Truck Simulator 2 (64-bit)”.
5. Prima dată: Mod Manager, bifează „Haulight HUD”, apoi reîncarcă profilul.
6. În joc, F9 deschide tableta. Tasta Home deschide meniul ReShade, tab-ul Haulight are setările.

DEZINSTALARE
Uninstall.bat scoate Haulight. ReShade și setarea DirectX 12 rămân.

CE FACE
- Șoferul are nevoi: foame, sete, toaletă, igienă, oboseală, moral. Când una ajunge critică, vederea se încețoșează.
- Tableta de pe F9: nevoi, portofel, cursă, dispecer, mesaje și stație CB, GPS cu rută și hartă 3D, firmă, service,
  contabilitate, cabina mea, jurnal, pașaport, obiective.
- Ziua de lucru: tahograf, pauze oriunde cu frâna de mână trasă, salariu săptămânal și scor de șofer.
- Dispecerul Nelu îți dă curse reale din Freight Market sau Quick Jobs. Nelu e un personaj inventat.
- Haulight nu scrie niciodată în save-ul jocului și nu îți atinge banii din joc.

PROBLEME CUNOSCUTE
- Merge doar pe DirectX 12. Pe DirectX 11 tableta nu apare.
- Dacă ai alt mod de grafică care folosește dxgi.dll (alt ReShade, alt preset), Haulight nu pornește lângă el.
- Somnul și pauzele care mută ceasul jocului au nevoie de consola jocului pornită (g_developer și g_console în
  config.cfg). Fără ea, ceasul nu se mută, restul merge.
- Indicatorul de oboseală al jocului e separat de al nostru.
- Mersul pe jos e experimental.
- Nu e testat cu TruckersMP.

AI GĂSIT O PROBLEMĂ
1. Închide jocul.
2. Dublu clic pe Send-Logs.bat. Pune pe Desktop un fișier Haulight-logs-<data>.zip.
3. Trimite zip-ul la canalul #bug-uri de pe Discord: [DE CONFIRMAT: link invitație], cu două rânduri: ce ai făcut și ce s-a întâmplat.
```
