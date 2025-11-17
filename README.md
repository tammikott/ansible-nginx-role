# Ansible Nginx Roll - otammik

## Mida tegin:
- Lõin Ansible rolli Galaxy standardi järgi
- Seadistasin multi-keskkonna süsteemi (development, staging, production)
- Lõin 3 erinevat playbook'i, igaüks vahemalt 15 rida
- Roll ise sisaldas 120 rida koodi (tasks, handlers, templates, vars)
- Turvalisus: kasutasin Ansible Vault'i paroolide krüpteerimiseks
- Staging keskkond töötab port 8080 (kollane leht)

## Mida õppisin:
- Rollid vähendavad koodi kordamist 75%
- Uue keskkonna lisamine võtab 15 minutit
- Profesionaalselt kirjutatud koodi ei pea uuesti kirjutama
