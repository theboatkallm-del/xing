# Xing online

Loja shqiptare me letra për 4 lojtarë me ortak (vendi 1 me 3, vendi 2 me 4), me shokët online ose me kompjuterin. Tre variante: me 4, 6 ose 12 letra.

## Rregullat që zbaton loja

- **Shpërndarja.** 52 letra, 12 për çdo lojtar: 3 herë nga 4, 2 herë nga 6, ose 1 herë 12. Në tokë 3 letra të mbyllura dhe 1 e hapur. Lojtari pas ndarësit pret letrat dhe hedh i pari; ndarësi lëviz një vend çdo raund, në drejtim të akrepave të orës.
- **Letra e ndarësit.** Letra e fundit e ndarësit zbulohet që në fillim dhe shfaqet derisa ai ta hedhë.
- **Çuni i hapur.** Nëse letra e hapur e tokës është çun, e merr ai që preu, në tokë vendoset një letër tjetër dhe atij i jepen aq më pak letra sa të ketë 12.
- **Marrja.** Me letër të së njëjtës vlerë si e sipërmja, ose me çun. Të mbyllurat i sheh vetëm skuadra që merr tokën e parë.
- **Xingu.** Kur në tokë është vetëm një letër dhe hidhet e njëjta vlerë: 10 pikë, çun mbi çun 20 pikë (te 12 letra: 1 Xing). Çuni mbi një letër tjetër e merr pa Xing. Numërohet edhe me letrën e fundit.
- **Fundi i raundit.** Letrat që mbeten në tokë i merr skuadra që mori e fundit.
- **Pikët (4 dhe 6 letra).** Çdo as 1, çdo çun 1, 2♣ 2, 10♦ 3, shumica (27+ letra) 3; te 26–26 askush. Deri në 101.
- **12 letra.** Vetëm Xinget, deri në 11.
- **Kur të dyja skuadrat e kalojnë cakun në të njëjtin raund**, caku shtyhet me 50 pikë (ose me 5 Xinge te 12 letra), derisa njëra ta kalojë vetëm.

## Si është ndërtuar

| Pjesa | Skedari | Çfarë bën |
|---|---|---|
| Rregullat | `shared/rules.js` | Shpërndarja, marrja, Xingu, pikët, lojtari kompjuter. |
| Dhoma | `server/room.js` | Mban lojën, kontrollon çdo hedhje, kohëmatësit, rilidhjen. |
| Serveri | `server/index.js` | Shërben faqen dhe lidhjet WebSocket. |
| Faqja | `public/` | Hyrja, dhoma e pritjes, tavolina. |
| Testi | `test/sim.js` | Luan 45 lojëra të plota (15 për çdo variant) dhe kontrollon rregullat. |

Serveri është i vetmi që di të gjitha letrat. Edhe kompjuteri sheh vetëm atë që do të shihte një lojtar në vendin e tij.

## Ta nisësh në kompjuter

```powershell
npm install
```

```powershell
npm start
```

```powershell
npm test
```

## Ta vendosësh në internet (Render)

Web Service i ri nga kjo depo: Build command `npm install`, Start command `npm start`, Health check path `/health`.

## Aplikacioni Android

1. Te `mobile/server.json` vendos adresën e serverit nga Render.
2. Ngarkoje te GitHub; `.github/workflows/android.yml` e ndërton APK-në.
3. Te **Actions**, ndërtimi i fundit, **Artifacts**: `xing-apk`.

Identifikuesi i aplikacionit: `al.lojaxing.app`.
