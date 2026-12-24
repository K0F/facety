# ZVUK JAKO GEOMETRIE PROSTORU: TAHÁK PRO PŘEDNÁŠEJÍCÍHO
## Přednáška III cyklu `facety` · Impulzní odezva od bytu ke katedrále (24. 12. 2026)
### Kryštof Pešek (kof) & Techné | Stopáž: 40 minut | 20 slajdů (HTML) / 18 slajdů (Beamer PDF)

---

## Před začátkem (technická kontrola za 60 sekund)
- Připojit výstup audia do sálu a zkontrolovat hlasitost na slajdu 04 (sinus `51,4 Hz` v Experimentu 01) a slajdu 13 (`Akord Gm` v Experimentu 04).
- Otevřít v prohlížeči `https://kryštof.pešek.com/facety/02_zvuk_a_geometrie_prostoru/slides.html` (klávesy `←`/`→`, `Mezerník`, `O` přehled, `F11` fullscreen).
- Volitelně mít v terminálu po ruce živou Carlu: `carla-single lv2 https://krystof.pesek.com/lv2/sv-vit-ir` (pro slajd 15).

---

## Časový harmonogram po blocích (40:00)

### [00:00 – 04:00] Slajdy 01–02: Titul, teze a návaznost na cyklus `facety`
- **Slajd 01 (Titul):** Uvést základní motiv: zvuk nikdy neslyšíme „sám o sobě“ — vždy slyšíme násobení (konvoluci) nástroje s geometrií, materiálem a vzduchem místnosti.
- **Slajd 02 (Pracovní teze):** Každý prostor je lineární časově invariantní operátor $y(t) = (x * h)(t)$. Impulzní odezva $h(t)$ je kompletní akustický otisk architektury — u dvou pražských prostorů porovnáme 1 800násobný skok v objemu.

### [04:00 – 11:00] Blok I — Fyzika pod $f_S$: půdorys, módy a ISO 3382-1 (Slajdy 03–05)
- **Slajd 03 (Dva pražské prostory):** Observatoř Soběslavská 23, byt 25 (`6.35.25`, `5,70 × 3,35 × 3,00 m`, $V = 57{,}3\text{ m}^3$, spřažená předsíň $66{,}6\text{ m}^3$, výkresy Ing. arch. M. Peška) vs. Katedrála sv. Víta (`124 × 60 × 33 m`, $V \approx 103\,000\text{ m}^3$).
- **Slajd 04 [EXPERIMENT 01 — Axiální módy Soběslavské]:** Zapnout živý tón a proklikat tlačítka `(1,0,0) 30,2 Hz` → `(0,1,0) 51,4 Hz` → `(0,0,1) 57,4 Hz` → `(0,0,2) 114,8 Hz` → `(4,0,0) 120,9 Hz`. Ukázat uzlové čáry v půdorysu: stačí pohnout mikrofonem o 40 cm a bas zmizí. Vysvětlit Schroederův kmitočet $f_S = 2000\sqrt{T_{60}/V}$ (`~160–189 Hz` v bytě vs. `17,4 Hz` v katedrále).
- **Slajd 05 (Pět čísel ISO 3382-1):** Stručně bez zbytečné teorie: `EDT` (subjektivní dojem), `T20/T30` (objektivní dozvuk), `C80` (hudební jasnost — `+` suché, `−` slité), `D50` (srozumitelnost řeči), `IACC_late` (prostorová šířka sterea).

### [11:00 – 18:00] Blok II — Jak změřit reálný prostor: terénní impulzy & Farina ESS (Slajdy 06–09)
- **Slajd 06 (Slepá extrakce z terénního archivu):** Ještě před měřením jsme prohledali 54 reálných 24bit/48 kHz nahrávek z `TASCAM DR-05X` (`/mnt/data/recordings/field/`) a vyextrahovali 33 izolovaných interiérových impulzů (ověřeno 50 Hz brumem a módy). Medián `T20` vyšel `0,34–0,41 s`.
- **Slajd 07 [EXPERIMENT 02 — Farinův exponenciální sweep]:** Pustit živý 4s poslechový sweep (`40 Hz → 12 kHz`). Vysvětlit, proč ne tlesknutí (nízká energie na basech), ale logaritmický sweep (`sweep_ir.c`, plochost `±0,006 dB`). Přepnout **zkreslení `HD2/HD3`** a ukázat, že nelineární zkreslení beden se po dekonvoluci odsune do záporného času $t_0 - \Delta t_2$ PŘED čistou IR!
- **Slajd 08 (In-situ měření Soběslavské, 24. 12. 2026):** Ukázat tabulku tří reálných průchodů (`SNR = 65,7 dB`, `R² = 0,996`, `T30 = 0,50 / 0,33 / 0,34 / 0,36 / 0,35 / 0,34 / 0,29 s`). Zdůraznit dva úderné výsledky:
  1. Slepý medián z 33 terénních nahrávek trefil přímý ESS sweep v `250–8000 Hz` na **`0,01–0,06 s`**.
  2. Zvukové vlny samy potvrdily výkresové rozměry `5,70 × 3,35 × 3,00 m` na desetiny hertzu (`30,0 / 51,3 / 115,7 / 120,8 Hz` vs. `30,2 / 51,4 / 114,8 / 120,9 Hz`).
- **Slajd 09 (Inženýrská realita měření):** Krátká a poctivá anatomie reálných bugů z jednoho odpoledne: `pw-record --format s24` rozbíjel bajty (řešení `s32le`), probuzení kodeku `CX20590` lupalo `0 dBFS` prvních `0,3 s` (řešení 1 s zahřátí + `--skip-head 0.6`), `AXAGON 1.00` + `+12 dB` boost clipnul (`HD3 = −14,2 dB`), a kritická vzdálenost $r_c \approx 0{,}72\text{ m}$ vysvětluje `C80 = +22 dB` u stolu.

### [18:00 – 25:00] Blok III — Když prostor změřit nejde: 3D BVH raytracing & vlhkost vzduchu (Slajdy 10–12)
- **Slajd 10 [EXPERIMENT 03 — Raytracing & ISO 9613-1 vlhkost při 21 °C]:** Vysvětlit, proč u sv. Víta neexistuje veřejný in-situ sweep a proč CAD modely Hradu mají jen vnější hmotu → vlastní C99 BVH raytracer (`raytrace_ir.c`, `550` trojúhelníků, 120–160 tisíc paprsků). Pohnout sliderem **vlhkosti `40 % → 60 % RH`** a pustit zvukový vzorek `8 kHz` rozdílu: v katedrále ($\bar{l} \approx 17\text{ m}$) prodlouží vlhkost `8 kHz` o **`+38 %`** (`1,21 → 1,67 s`), v bytě ($\bar{l} \approx 2{,}5\text{ m}$) jen o `+0,02 s`.
- **Slajd 11 (Dvě učebnicové DSP pasti při auralizaci):** Přiznat dvě chyby, které odhalilo přímé srovnání `RAW ETC T30` vs. `WAV T30`: (1) jedno-biquadový oktávový filtr (`12 dB/okt`) propouštěl pomalé středy do `8 kHz` (`5,58 s` místo `1,2 s`); (2) normalizace na stejnou energii v oktávě dělala z bílé IR růžovou (`−3 dB/okt`). Oprava: 16řádový Butterworth (`96 dB/okt`) + bílé spektrum + 129-tap koherentní FIR pro přímý paprsek.
- **Slajd 12 (Validace raytraceru proti měření):** Ukázat graf `ir_study_comparison.png`. Nad `2 kHz` sedí raytracer Soběslavské na setiny sekundy; v `125–1000 Hz` je reálný byt lépe zatlumený (`0,33–0,50 s` vs. `0,51–0,91 s`) díky dutinové podlaze a poréznímu vybavení.

### [25:00 – 33:00] Blok IV — Přenést nástroj mezi prostory: MIDI extrakce, WebAudio & Carla LV2 (Slajdy 13–15)
- **Slajd 13 [EXPERIMENT 04 — HLAVNÍ POSLECHOVÁ UKÁZKA]:** Spustit **`Play Sarabande`** (`22_sarabande.mid`, `A4 = 411,5 Hz`). Během hraní v klidu přepínat (klávesy nebo klik): **Suché → Observatoř ESS (měřená) → Observatoř RT (holá) → Sv. Vít blízký chór 8 m → Sv. Vít hlavní loď 40 % RH → 60 % RH**. Pak zastavit a pustit 2× **`Impulz`** (Observatoř vs. Sv. Vít) a **`Akord Gm`** — nechat 10 s doznít katedrálu v tichu sálu!
- **Slajd 14 (Co dělá prostor s hudební artikulací):** Srovnání $C_{80}$ (`+22 dB` byt vs. `−5,2 dB` hlavní loď vs. `+8,1 dB` blízký chór). Proč se barokní kontrapunkt a rychlé ozdoby v `103 000 m³` rozpouštějí v harmonickou clonu a jak vzdálenost mikrofonu (`8 m` vs. `48 m`) rozhoduje o srozumitelnosti víc než ekvalizér.
- **Slajd 15 [EXPERIMENT 05 — Particionovaná FFT konvoluce `UPOLS` & C99 A/B poslech]:** Přímá časová konvoluce `13,5 s` IR při 48 kHz = `31 miliard` operací/s (nehratelné). Rozdělení na `317` bloků po `2048` vzorcích (`sv_vit_ir.lv2`, Split SoA L/R v `fftw3f`) → **`5,74 %` CPU** na patnáctiletém ThinkPadu T520! Pustit synchronní A/B ukázku C99 `midplay` (Karplus-Strong cembalo) a přepnout uprostřed taktu z Observatoře do sv. Víta. *(Volitelně přepnout okno na běžící `carla-single`.)*

### [33:00 – 37:00] Blok V — Řetězec bez balastu, limity a pět pravidel (Slajdy 16–18)
- **Slajd 16 (Celý řetězec v čistém C99 a Unixu):** Od opusu přes `mid-rekonstruktor` a `midplay`, přes `raytrace-ir` / `sweep-ir`, až po `SuperCollider PartConv`, `LV2` do Carly a WebAudio na `boxC`. Žádné cloudové služby, žádná magie, plná reprodukovatelnost.
- **Slajd 17 (Akustická pokora — 4 limity):** Vlnová difrakce pod $f_S$, směrovost dvoupásmových beden vs. dodekaedr, zjednodušení 550trojúhelníkového meshe, a hlavně: **syntetická IR sv. Víta je transparentní fyzikální model, nikdy předstíraná nahrávka z katedrály**.
- **Slajd 18 (Pět pravidel akustické praxe):** Měř nejdřív malý známý prostor; ověřuj surový histogram proti WAVu; používej jeden mono zdroj mimo osu; nepleť přímý zvuk s difuzním polem; hlídej rozpočet CPU i dynamiku před převodníkem.

### [37:00 – 40:00] Závěr a diskuse (Slajdy 19–20)
- **Slajd 19 (Odkazy a repozitáře):** `kryštof.pešek.com/ir/`, `/mid/`, `git.pešek.com/kof/sv-vit-ir`, `~/.lv2/sv_vit_ir.lv2`.
- **Slajd 20 (Tři otázky do sálu):** Otevřít diskusi.

---

## Pohotovostní odpovědi na dotazy z publika

1. **„Proč jste neměřili přímo v katedrále sv. Víta?“**  
   *Odpověď:* Získat akustické měření prázdné katedrály vyžaduje oficiální povolení Správy Pražského hradu a noční přístup s všesměrovým dodekaedrem. Proto jsme jasně oddělili kalibrovanou empirii (Soběslavská `6.35.25` — terénní archivy i přímý Farinův sweep) od fyzikálního 3D BVH modelu katedrály a všechny odchylky otevřeně vyčíslili.

2. **„Nezkresluje interní mikrofon v ThinkPadu T520 naměřenou dobu dozvuku `T30`?“**  
   *Odpověď:* Frekvenční charakteristika mikrofonu ovlivní barvu samotné IR pro konvoluci (úbytek pod `100 Hz` a nad `10 kHz`), ale **neovlivní sklon poklesu `T30` v jednotlivých oktávových pásmech**, protože lineární filtr před i za místností pouze posune hladinu pásma nahoru či dolů, nikoli časový spád energie. Proto se `T30` z `t520` shodl s `TASCAM DR-05X` v `250–8000 Hz` na `0,01–0,06 s`.

3. **„Proč má LV2 plugin latenci `2048` vzorků (`42,7 ms`), nevadí to při živém hraní?“**  
   *Odpověď:* Suchý signál (Dry) prochází s **`0,0 ms` latencí**; `42,7 ms` platí pouze pro nástup dozvuku (Wet). Ve velké katedrále dorazí první odraz od klenby stejně až za `35–50 ms`, takže je to přirozený pre-delay a ušetří polovinu přenosové propustnosti RAM (`5,74 %` CPU místo `15–22 %`).

---
`--τέχνη & kof`
