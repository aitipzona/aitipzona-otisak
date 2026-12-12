# AITipZona — daily fingerprint / dnevni otisak

**EN.** Every day, before the first kick-off, [aitipzona.com](https://aitipzona.com/en/) writes down its probabilities for the whole daily offer in one text file and publishes that file on the site. This repository keeps one short record per day in `otisci/`: the SHA-256 of that file, the number of matches and the address of the file. The commit time is set by GitHub, not by us, so anyone can check that the numbers were written before the matches and were not changed afterwards.

How to verify a day: download the file named in the record (`https://aitipzona.com/data/otisak/YYYY-MM-DD.txt`), compute its SHA-256 and compare it with the line `sha256` in `otisci/YYYY-MM-DD.txt`. Then compare the commit time of that record with the kick-off times listed in the file.

Records are never edited. If a record is late (committed after the first kick-off of the day), the commit time shows it — we do not hide it. The first record, 2026-12-12, was a test of the mechanism and was committed after that day's first matches.

**HR.** Svaki dan, prije prvog početka, [aitipzona.com](https://aitipzona.com/) zapiše svoje vjerojatnosti za cijelu dnevnu ponudu u jednu tekstnu datoteku i objavi je na stranici. Ovo spremište čuva po jedan kratak zapis dnevno u mapi `otisci/`: SHA-256 te datoteke, broj parova i adresu datoteke. Vrijeme upisa određuje GitHub, ne mi, pa svatko može provjeriti da su brojke zapisane prije utakmica i da nisu naknadno mijenjane.

Kako provjeriti dan: preuzmi datoteku navedenu u zapisu, izračunaj njezin SHA-256 i usporedi s retkom `sha256` u `otisci/GGGG-MM-DD.txt`. Zatim usporedi vrijeme upisa zapisa s počecima utakmica navedenima u datoteci.

Zapisi se nikad ne mijenjaju. Ako zapis kasni (upisan nakon prvog početka toga dana), vrijeme upisa to pokazuje — ne skrivamo. Prvi zapis, 12.12.2026., bio je proba mehanizma i upisan je nakon prvih utakmica toga dana.
