# BALORA CITY

> YOUR WORLD. YOUR LIFE. YOUR LEGACY.

Ochiq dunyo o'yini — brauzerda o'ynaladigan 3D prototip (0.1). Kompyuterda ham, telefonda ham ishlaydi.

## Prototipda nima bor

- Qahramon: yurish, yugurish, sakrash, uchinchi shaxs kamerasi (devorlardan o'tmaydi).
- LUX CITY tumani: 36 kvartal, yo'llar, piyodalar yo'lagi, chiroqlar, Lux Park, Balora Tower, Gold Coast sohili, charxpalak, yaxta.
- 5 ta o'z mashinasi: Balora Familia, Vento, Aurum, Terra, Cargo — har birining tezligi, tezlanishi, burilishi farq qiladi.
- Mashinaga o'tirish/tushish, qo'l tormozi bilan sirpanish, to'qnashuv va shikast.
- Trafik (yo'l bo'ylab yuradi, to'siq oldida to'xtaydi) va piyodalar (mashinadan qochadi).
- Kirsa bo'ladigan bino: Balora Café (ichkarida Karim aka).
- Balora Garaj: mashinani qo'yish, chiqarish, ta'mirlash, evakuator.
- Missiya "Birinchi buyurtma": vaqt va ovqat butunligi bilan.
- Kun/tun sikli, yulduzlar, tungi derazalar va chiroqlar.
- Menyu, pauza, sozlamalar (til, grafika, ovoz, kun uzunligi, sezgirlik), boshqaruv yordamchisi.
- O'zbek, rus, ingliz tillari. Natija avtomatik saqlanadi.

## Ishga tushirish

Faylni to'g'ridan-to'g'ri emas, kichik server orqali oching:

```
python -m http.server 8790 --directory .
```

So'ng brauzerda: http://127.0.0.1:8790

## Fayllar

- `index.html` — o'yinning o'zi (three.js r128).
- `assets/logo.webp`, `assets/cover.webp` — brend rasmlari.
- `docs/UE5_ARCHITECTURE.md` — Unreal Engine 5 ga o'tish arxitekturasi va bosqichlar.
