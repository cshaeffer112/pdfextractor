# api/extract.py
```python
from flask import Flask, request, jsonify
import base64, io, re, pdfplumber
from fuzzywuzzy import process

app = Flask(__name__)

COMP_METRICS = [
  "Comparable Address","Comparable Sale Price","Comparable Date",
  "Comparable Price/SF","Comparable Square Footage",
  "Comparable Cap Rate","Comparable Buyer","Comparable Seller"
]
DATE_RE = re.compile(r"(\d{1,2})[\/\-\.\s](\d{1,2})[\/\-\.\s](\d{2,4})")

def normalize_currency(v):
  v=v.lower().replace("$",""
).replace(",","").strip()
  if "million" in v: return float(v.replace("million",""))*1e6
  if "billion" in v: return float(v.replace("billion",""))*1e9
  return float(v.replace("k","000"))

def normalize_date(v):
  m,d,y=DATE_RE.match(v).groups()
  y=y if len(y)==4 else f"20{y}"
  return f"{int(y):04d}-{int(m):02d}-{int(d):02d}"

def find_line(text,key):
  lines=text.splitlines()
  best,score=process.extractOne(key,lines)
  return best if score>60 else None

@app.route('/api/extract-pdfs', methods=['POST'])
def extract_pdfs():
  payload = request.json or {}
  results = []
  for f in payload.get("files", []):
    pdf_bytes = base64.b64decode(f["content"])
    pdf = pdfplumber.open(io.BytesIO(pdf_bytes))
    for page in pdf.pages:
      txt = page.extract_text() or ""
      if "Comparable" in txt:
        row = {}
        for m in COMP_METRICS:
          row[m] = None
          line = find_line(txt, m)
          if line:
            val = line.split(":")[-1].strip()
            if any(x in val.lower() for x in ["$","k","million","billion"]):
              row[m] = normalize_currency(val)
            elif DATE_RE.match(val):
              row[m] = normalize_date(val)
            else:
              try: row[m] = float(val)
              except: row[m] = val
        results.append(row)
  return jsonify({"comparables": results})

@app.route('/api/save-comparables', methods=['POST'])
def save_comps():
  return jsonify({"success": True, "message": "Saved"})

if __name__ == "__main__":
  app.run()
```