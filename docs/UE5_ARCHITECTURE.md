# BALORA CITY — Unreal Engine 5 arxitekturasi

> YOUR WORLD. YOUR LIFE. YOUR LEGACY.

Bu hujjat brauzer prototipidan (`index.html`) Unreal Engine 5 dagi to'liq o'yinga o'tish rejasi.
Brauzer prototipi o'yin mexanikasini tasdiqlash uchun. UE5 versiyasi esa yuqori sifatli grafika, konsol va kompyuter uchun.

## 1. Brend arxitekturasi

| Yo'nalish | Nomi |
|---|---|
| Asosiy o'yin | BALORA CITY |
| O'yin dunyosi | LUX WORLD |
| Avtomobillar | BALORA DRIVE |
| Biznes | BALORA BUSINESS |
| Multiplayer | BALORA ONLINE |
| Yaratish (UGC) | BALORA CREATOR |

Ranglar: qora, oltin (#D8AE4A / #F6D77C), kumush (#E7E9EF). Uslub: premium, realistik, zamonaviy.
"GTA", Rockstar va boshqa o'yinlarning nomlari, belgilari, xaritalari, musiqasi va qahramonlari ishlatilmaydi.

## 2. Prototip → UE5 moslik jadvali

| Brauzer prototipidagi tizim | UE5 dagi hal qilish |
|---|---|
| `player` + `makePerson` | `ABCCharacter` (ACharacter), MetaHuman yoki o'zimizning skelet, Motion Matching |
| Uchinchi shaxs kamerasi, devorga urilmaslik | `USpringArmComponent` + probe kanali |
| `Car` klassi (tezlanish, tormoz, grip, qo'l tormozi, shikast) | `ABCVehicle` (`AWheeledVehiclePawn`) + `UChaosWheeledVehicleMovementComponent`, `UBCDamageComponent` |
| Mashinaga o'tirish/tushish (F) | `UBCInteractionComponent` + `IBCInteractable` interfeysi |
| Svetofor yo'q trafik, tugun grafi | ZoneGraph + Mass Traffic (City Sample naqshi), `UBCTrafficSubsystem` |
| Piyodalar trotuarda, mashinadan qochadi | Mass Crowd + Smart Objects, StateTree xulq-atvori |
| Kun/tun sikli | `UBCTimeOfDaySubsystem` + Sky Atmosphere, Volumetric Clouds, Lumen |
| Garaj (saqlash, chiqarish, ta'mir, evakuator) | `ABCGarage` aktori + `UBCOwnershipSubsystem` (server tomonda) |
| Missiya holat mashinasi (talk → deliver → done/retry) | `UBCMissionSubsystem` + Data Asset bilan tasvirlangan missiyalar |
| Mini-xarita, GPS (BFS yo'l) | `UBCMapSubsystem`, ZoneGraph bo'yicha yo'l, UMG/CommonUI |
| Uch til (uz/ru/en) | UE Localization Dashboard, String Tables |
| `localStorage` saqlash | `USaveGame` (lokal) + bulutli saqlash (PostgreSQL backend) |

## 3. Modullar (C++)

```
Source/
  BaloraCity/            — asosiy o'yin moduli (GameMode, GameState, PlayerController)
  BCCharacter/           — qahramon, animatsiya, interaktivlik
  BCVehicles/            — Chaos transport, tuning, shikast, ovoz (MetaSounds)
  BCWorld/               — kun/tun, ob-havo, hududlar (LUX CITY, GOLD COAST, ...)
  BCAI/                  — Mass Crowd, Mass Traffic, StateTree, politsiya/tez yordam
  BCEconomy/             — pul, bank, mulk, biznes, ish o'rinlari (server-avtoritativ)
  BCMissions/            — missiya ma'lumotlari, dialoglar, tanlovlar
  BCOnline/              — akkaunt, do'stlar, sessiyalar, savdo, anti-cheat ilmoqlari
  BCUI/                  — CommonUI: menyu, telefon, xarita, inventar
  BCContentPolicy/       — matn/UGC filtri, moderatsiya navbati
```

Qoida: har bir tizim alohida modul, Blueprint faqat dizaynerlar sozlaydigan joylar uchun.

## 4. Dunyo (World Partition)

LUX WORLD hududlari: LUX CITY, GOLD COAST, GREEN VALLEY, MOUNTAIN PEAK, INDUSTRIAL BAY, ELITE DISTRICT, AIRPORT CITY, PORT CITY.

- World Partition + Data Layers (kun/tun, voqealar).
- HLOD har bir hudud uchun; Nanite binolar va landshaft uchun.
- Ichki makonlar (interyer) Level Instance sifatida; uzoqdan yuklanadi.
- 1-bosqichda faqat bitta tuman: brauzer prototipidagi 6×6 kvartal (80 m qadam, 16 m yo'l) sxemasi saqlanadi, shunda o'yin balansi o'zgarmaydi.

## 5. Islomiy kontent siyosati (majburiy)

Taqiqlanadi: spirtli ichimlik, qimor, behayo kontent, giyohvand moddalarni targ'ib qilish, so'kinish, dinni masxara qilish.
Targ'ib qilinadi: ota-onaga hurmat, halollik, halol biznes, yordam berish, tinch yo'l bilan hal qilish.

Prototipda bunga amal qilingan:
- Begona (trafikdagi) mashinaga o'tirib bo'lmaydi — "begona mulkka tegmaymiz".
- Piyodalarga zarar yetmaydi — mashina yaqinlashsa qochib ketishadi.
- Missiya — halol ish (ovqat yetkazish), dialoglar hurmatli.
- Kafe menyusi faqat halol taomlar.

UE5 da: barcha dialog, ovoz va missiyalar `BCContentPolicy` tekshiruvidan o'tadi; UGC (BALORA CREATOR) uchun avtomatik filtr + inson moderatsiyasi.

## 6. Onlayn (BALORA ONLINE)

- Dedicated server (UE Dedicated Server build), iqtisodiy amallar faqat serverda.
- Backend: PostgreSQL (akkaunt, inventar, mulk, bozor), API xizmati alohida.
- Savdo: ikki tomonlama tasdiq, server tranzaksiyasi, audit jurnali.
- Anti-cheat: server-avtoritativ harakat tekshiruvi + platforma anti-cheat yechimi.
- Shikoyat va moderatsiya paneli.

## 7. Platformalar

Umumiy yadro + platformaga xos boshqaruv, grafika profillari (Scalability), UI masshtabi.
Kompyuter → konsollar → mobil. Grafika barcha platformalarda bir xil bo'lishi va bir vaqtda chiqishi va'da qilinmaydi.
Konsol SDK lari faqat Sony/Microsoft dasturchi litsenziyasi bilan olinadi.

## 8. Bosqichlar

| Bosqich | Mazmuni | Holat |
|---|---|---|
| 0 | Brauzer prototipi: qahramon, tuman, 5 mashina, trafik, piyodalar, kafe, garaj, 1 missiya, kun/tun, menyu | ✅ Tayyor |
| 1 | UE5 loyiha: qahramon, kamera, Chaos mashina, interaktivlik | UE5 o'rnatilgach |
| 2 | Birinchi LUX CITY tumani (prototip xaritasi asosida) | — |
| 3 | NPC, trafik, ob-havo, muhit | — |
| 4 | Garaj, mulk, iqtisod, biznes | — |
| 5 | Hikoya va missiyalar (ikki qahramon) | — |
| 6 | Multiplayer va backend | — |
| 7 | Mobil optimizatsiya | — |
| 8 | Konsol moslashuvi va QA | — |

## 9. UE5 ni boshlash uchun kerak bo'ladi

1. Epic Games Launcher → Unreal Engine 5 (≈ 100 GB bo'sh joy).
2. Visual Studio 2022 ("Game development with C++" to'plami).
3. Kuchli kompyuter: 32 GB RAM, RTX 3060 yoki undan yuqori, SSD.
4. 3D assetlar: o'zimiz yaratamiz yoki litsenziyali (Fab marketplace, Quixel Megascans — litsenziya shartlariga rioya qilgan holda).

UE5 o'rnatilgandan keyin 1-bosqichni boshlaymiz: C++ modullar skeleti, `ABCCharacter`, `ABCVehicle`, `UBCInteractionComponent`.
