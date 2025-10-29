# Bash Notes

Kurze, praxistaugliche Notizen zu **Bash**: Best Practices, Variablen & Parameter-Expansion, Arrays, Kontrollstrukturen, Schleifen, Funktionen, Fehlerbehandlung (`trap`), Argument-Parsing (`getopts`), I/O-Umleitungen, Regex/Globs, `find|xargs`, sowie `grep|sed|awk` Basics – plus Script-Template & Einzeiler.

**Inhalt:**  
[Quickstart](#quickstart) · [Best Practices](#best-practices) · [Variablen & Parameter-Expansion](#params) · [Arrays & Maps](#arrays) · [Kontrollstrukturen](#control) · [Schleifen & Dateien lesen](#loops) · [Funktionen & Exit-Codes](#functions) · [Fehlerbehandlung & trap](#errors) · [Argumente mit getopts](#getopts) · [I/O, Pipes & Heredocs](#io) · [Subshells & Command-Substitution](#subshells) · [Globs & Regex](#regex) · [Dateien & Pfade](#files) · [Text: grep · sed · awk](#text) · [Logging & Farben](#logging) · [Einzeiler](#one-liners) · [Tooling (ShellCheck/shfmt)](#tooling) · [Troubleshooting](#troubleshooting)

---

<a id="quickstart"></a>
## 🚀 Quickstart (Script-Template)

```bash
#!/usr/bin/env bash
# shellcheck disable=SC2155
set -Eeuo pipefail
IFS=$'\n\t'

SCRIPT_NAME=${0##*/}
readonly SCRIPT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")" && pwd)"

cleanup() { [[ -n "${TMPDIR:-}" && -d "$TMPDIR" ]] && rm -rf "$TMPDIR"; }
on_error() { echo "✖ ${SCRIPT_NAME}: Fehler in Zeile ${BASH_LINENO[0]} (Status $?)" >&2; }
trap on_error ERR
trap cleanup EXIT

TMPDIR="$(mktemp -d)"
readonly TMPDIR

usage() {
  cat <<EOF
Usage: $SCRIPT_NAME [-v] [-o OUT] file…
  -o OUT   Ausgabe-Datei/Ordner
  -v       Verbose
  -h       Hilfe
EOF
}

verbose=false; out=""
while getopts ":o:vh" opt; do
  case "$opt" in
    o) out=$OPTARG ;;
    v) verbose=true ;;
    h) usage; exit 0 ;;
    \?) echo "Unbekannte Option: -$OPTARG" >&2; exit 2 ;;
    :)  echo "Option -$OPTARG benötigt ein Argument" >&2; exit 2 ;;
  esac
done
shift $((OPTIND-1))

$verbose && echo "→ Start in $SCRIPT_DIR (TMP: $TMPDIR)"
# … dein Code …
```

**Ausführbar machen & testen**
```bash
chmod +x ./script.sh
./script.sh -h
```

---

<a id="best-practices"></a>
## ✅ Best Practices

- `#!/usr/bin/env bash` + `set -Eeuo pipefail` (+ strenges `IFS`)
- Immer **doppelt quoten**: `"$var"`; `read -r` verwenden
- Prefer `[[ … ]]` statt `[ … ]` (bessere Operatoren, kein globbing)
- Fehler früh abbrechen, `trap` für Aufräumen
- Null-delimited Pipelines: `-print0 | xargs -0` / `readarray -d ''`
- Statisch vs. lokal: `local var=…` in Funktionen

---

<a id="params"></a>
## 🔤 Variablen & Parameter-Expansion

```bash
name="${NAME:-world}"      # Default
: "${REQUIRED?Muss gesetzt sein}"   # erzwingt Variable
len=${#name}               # Länge
base=${path##*/}           # Prefix abschneiden (greedy)
dir=${path%/*}             # Suffix abschneiden
low=${s,,}  up=${s^^}      # to lower/upper
triml=${s#prefix}  trimr=${s%suffix}
rep=${s/foo/bar}           # erstes foo → bar
all=${s//foo/bar}          # alle ersetzen
```

---

<a id="arrays"></a>
## 🧮 Arrays & assoziative Arrays

```bash
arr=(a "b c"); arr+=("d")
echo "${arr[1]}"          # b c
printf '%s\n' "${arr[@]}"

declare -A map=([key]=val)
map[user]="alice"
echo "${map[user]}"
for k in "${!map[@]}"; do echo "$k → ${map[$k]}"; done
```

---

<a id="control"></a>
## 🧭 Kontrollstrukturen

```bash
if [[ -f "$f" && -s "$f" ]]; then echo "ok"; fi

case "$ext" in
  jpg|png) echo "Bild";;
  mp4)     echo "Video";;
  *)       echo "Other";;
esac
```

---

<a id="loops"></a>
## 🔁 Schleifen & Dateien lesen

```bash
for f in *.mp4; do echo "$f"; done

# Sicheres Lesen (keine Backslash-Interpretation, Whitespaces erhalten)
while IFS= read -r line; do
  printf '>%s\n' "$line"
done < "input.txt"

# In Array laden
mapfile -t lines < <(grep -v '^#' file.list)
```

---

<a id="functions"></a>
## 🧩 Funktionen & Exit-Codes

```bash
sum() { local a=$1 b=$2; echo $((a + b)); }
res="$(sum 3 9)"   # command substitution

cmd; rc=$?; [[ $rc -ne 0 ]] && echo "Fehler $rc" >&2
```

---

<a id="errors"></a>
## 🧯 Fehlerbehandlung, `trap` & temporäre Dateien

```bash
set -Eeuo pipefail
cleanup(){ rm -rf "${TMPDIR:-}"; }
trap 'echo "Fehler in Zeile ${BASH_LINENO[0]}";' ERR
trap cleanup EXIT INT TERM

TMPDIR="$(mktemp -d)"
tmpf="$(mktemp "$TMPDIR/file.XXXX")"
```

---

<a id="getopts"></a>
## 🎛️ Argumente parsen mit `getopts`

```bash
out="" flag=false
while getopts ":o:fh" opt; do
  case "$opt" in
    o) out=$OPTARG ;;
    f) flag=true ;;
    h) echo "Usage: …"; exit 0 ;;
    :) echo "Option -$OPTARG braucht ein Argument" >&2; exit 2 ;;
    \?) echo "Unbekannte Option -$OPTARG" >&2; exit 2 ;;
  esac
done
shift $((OPTIND-1))
```

---

<a id="io"></a>
## 🔌 I/O, Pipes, Redirections & Heredocs

```bash
cmd >out.txt 2>err.txt          # getrennte Ausgaben
cmd &>all.txt                   # Stdout+Stderr zusammen
cmd >>append.log

# gesamte Script-Ausgabe umlenken:
exec >"$TMPDIR/run.log" 2>&1

# Here-Doc (literal, keine Expansion dank Quotes)
cat >config.ini <<'EOF'
[main]
path=/opt/app
EOF

# Here-String
grep -i user <<<"$content"
```

---

<a id="subshells"></a>
## 🪆 Subshells & Command-Substitution

```bash
# Subshell (Klammern) – Umgebung bleibt draußen unverändert
( cd /tmp && touch foo )

# Command substitution: $(…) bevorzugen
files="$(find . -maxdepth 1 -type f | wc -l)"
```

---

<a id="regex"></a>
## 🧪 Globs & Regex mit `[[ … ]]`

```bash
shopt -s extglob nullglob       # erweiterte Globs, leere Matches → leer

s="user-123"
if [[ $s =~ ^user-[0-9]+$ ]]; then
  echo "Match id=${BASH_REMATCH[0]}"
fi

# Globs
for f in **/*.log; do :; done   # benötigt: shopt -s globstar
```

---

<a id="files"></a>
## 📁 Dateien & Pfade (find/xargs)

```bash
# Null-delimited sicher übergeben
find . -type f -name '*.jpg' -print0 | xargs -0 -I{} cp -v "{}" "$TMPDIR/"

# In-place Umbenennen: foo_0001.jpg → foo_0001_old.jpg
find . -maxdepth 1 -name '*.jpg' -print0 |
  while IFS= read -r -d '' f; do mv -v -- "$f" "${f%.jpg}_old.jpg"; done
```

---

<a id="text"></a>
## ✍️ Text-Basics: grep · sed · awk

```bash
grep -Rin --color=auto "pattern" .

# sed: Ersetzung global, Extended Regex
sed -E 's/([0-9]{4})-([0-9]{2})-([0-9]{2})/\3.\2.\1/g' input.txt > out.txt

# awk: CSV (Komma), Spalte 3 summieren (ohne Header)
awk -F, 'NR>1 {sum+=$3} END{print sum}' data.csv
```

---

<a id="logging"></a>
## 📣 Logging & Farben

```bash
red=$'\e[31m'; green=$'\e[32m'; yellow=$'\e[33m'; reset=$'\e[0m'
log() { printf '%s[%s]%s %s\n' "$green" "$(date +%H:%M:%S)" "$reset" "$*"; }
warn(){ printf '%s[WARN]%s %s\n' "$yellow" "$reset" "$*" >&2; }
err() { printf '%s[ERR ]%s %s\n' "$red"    "$reset" "$*" >&2; }

log "Start"; warn "vorsicht"; err "kaputt"
```

---

<a id="one-liners"></a>
## 🧰 Nützliche Einzeiler

```bash
# 1) Nummeriert Dateien im Ordner: img_0001.jpg …
i=1; for f in *.jpg; do printf -v n '%04d' "$i"; mv -v -- "$f" "img_${n}.jpg"; ((i++)); done

# 2) Prüfen, was geändert würde (trockenlauf mit rsync)
rsync -avh --dry-run src/ dst/

# 3) Nur fehlerhafte Zeilen zeigen
cmd 2> >(grep -iE 'error|fail' >&2)

# 4) Duplikat-Zeilen (sortiert) mit Zähler
sort file.txt | uniq -c | sort -nr | head
```

---

<a id="tooling"></a>
## 🛠️ Tooling: ShellCheck & shfmt

```bash
# Ubuntu/Mint
sudo apt update && sudo apt install -y shellcheck shfmt

# Lint
shellcheck script.sh

# Format (2 Spaces)
shfmt -i 2 -ci -bn -w script.sh
```

---

<a id="troubleshooting"></a>
## 🐞 Troubleshooting

- Skript „macht komische Dinge“ → **Quoting** prüfen (`"$var"`), `set -x` temporär aktivieren.
- Schleife bricht an Leerzeichen → immer `while IFS= read -r …`.
- Pipeline verliert Exit-Code → `set -o pipefail` (ist oben enthalten).
- Regex matcht nicht → `[[ $s =~ regex ]]` (ohne Quotes), ERE verwenden.
- `xargs` bricht bei Spaces → `-print0`/`-0` nutzen.

> Tipp: Für wiederkehrende Snippets eine eigene `~/bin/bash-helpers.sh` pflegen und per `. helpers.sh` einbinden.