# Bakalarska-praca
Bakalárska semestrálna práca na tému Detekcia AI-generovaných hlasových nahrávok

# Opis projektu
AI Voice Detector analyzuje zvukové nahrávky a klasifikuje ich ako REAL (model neindikoval spoofovaný hlas) alebo FAKE (podozrenie na syntetický alebo spoofovaný hlas). Hlavným modelom je DF Arena 1B. Webové rozhranie zobrazuje skóre spoof a bonafide, rozhodovaciu hranicu, dĺžku nahrávky, čas spracovania, odhad jazyka pomocou Whisper Small a amplitúdovú obálku prvých najviac 60 sekúnd zvuku.

Modely bežia na vzdialenom serveri v Google Colabe. Lokálna aplikácia komunikuje s FastAPI cez dočasný Cloudflare Tunnel a používa API kľúč. Na lokálnom počítači nie je potrebná GPU ani lokálna inštalácia PyTorch na prevádzku webového klienta.

# Požiadavky
-Počítač s Python 3 (odporúča sa Python 3.12 pre nové lokálne prostredie), pip a webovým prehliadačom.
-Internetové pripojenie a účet Google s prístupom do Google Colabu.
-GPU runtime v Colabe, napríklad NVIDIA Tesla T4 (na tejto GPU prebehlo testovanie).
-VS Code alebo iný textový editor; PowerShell na Windows alebo ekvivalentný terminál.
-Cloudflare Tunnel (cloudflared pre Linux v Colabe); FFmpeg pre spracovanie audia v Colabe. FFmpeg môže byť potrebný aj lokálne pre niektoré audio formáty.
-Prístup k modelom na Hugging Face a dostatočné miesto na ich stiahnutie.

# Výsledky experimentov
| Model | Accuracy | F1-score | ROC AUC |
|---|---:|---:|---:|
| DF Arena 1B | 87,70 % | 88,89 % | 94,84 % |
| Bgeorge (10 s) | 54,00 % | 24,54 % | 68,26 % |
| Vansh180 (10 s) | 40,57 % | 1,36 % | 25,86 % |


DF Arena 1B: Precision 84,51 %, Recall 93,75 %, F1-score 88,89 %, Specificity 81,03 %, Balanced accuracy 87,39 %, približné EER 10,55 %. Výsledky platia pre konkrétne testované dáta a konfigurácie. Hranica 0,36 bola zvolená na rovnakých dátach.
