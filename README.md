# Mein Buch

Ein Sachbuch / persönliche Notizen, geschrieben in Markdown.

## Struktur

```
.
├── README.md           # Diese Übersicht
├── SUMMARY.md          # Inhaltsverzeichnis (Reihenfolge der Kapitel)
├── kapitel/            # Die einzelnen Kapitel als .md-Dateien
│   ├── 01-einleitung.md
│   ├── 02-grundlagen.md
│   └── 03-vertiefung.md
└── anhang/             # Quellen, Glossar, Notizen
    ├── glossar.md
    └── quellen.md
```

## Schreiben

Jedes Kapitel ist eine eigene Markdown-Datei im Ordner `kapitel/`.
Neue Kapitel einfach mit fortlaufender Nummer anlegen und in
`SUMMARY.md` eintragen.

## Als PDF / EPUB exportieren

Mit [Pandoc](https://pandoc.org/) lässt sich das ganze Buch zu einem
Dokument zusammenbauen:

```bash
# PDF
pandoc kapitel/*.md -o buch.pdf --toc --metadata title="Mein Buch"

# EPUB
pandoc kapitel/*.md -o buch.epub --toc --metadata title="Mein Buch"
```

## In ein eigenes GitHub-Repo verschieben

```bash
# Neues leeres Repo auf GitHub erstellen (z.B. "buch"), dann:
git remote add buch https://github.com/Timon555/buch.git
git push buch HEAD:main
```
