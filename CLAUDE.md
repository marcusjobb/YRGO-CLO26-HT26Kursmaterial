# CLAUDE.md — YRGO CLO26 studeranderepo

## ⛔ Det här är studeranderepot

Claude får **aldrig** committa eller pusha direkt hit, oavsett uppgift och oavsett hur snabbt det verkar.

## Enda sättet att publicera

Kör från lärarrepots `courses/CLO26/`, alltid torrkörning först och `--apply` bara när Marcus sagt till:

```bash
python3 _scripts/kopiera_vecka.py <kurs> <kursvecka>    # en vecka, t.ex. kurs-03-fordjupad-oop 2
python3 _scripts/synka_studerande.py                    # hela repot mot planen (kurs.json)
```

## Varför

Lärarmaterial (tentafrågor, lösningar, bedömningsstöd, GDPR-känslig data) har tre gånger råkat publiceras
till studerande via direkta commits.

## Öppnade du det här repot av misstag?

Byt till lärarrepot: `~/git/school/yrgo/clo26/courses/`.
