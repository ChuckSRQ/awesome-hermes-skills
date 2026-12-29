# Patient Portal / CCD Document Extraction

Use this when extracting data from a patient portal (MyHealthONE, Epic MyChart, Cerner, etc.) that renders a Continuity of Care Document (CCD) or Visit Summary. These documents are very long (often 80K+ characters) and contain structured sections: Patient Info, Problems, Allergies, Medications, Procedures, Social History, Plan of Treatment, Results (labs), Vital Signs, Encounters, Hospital Course, Payers, Care Team.

## When to use

- the user has a patient portal open in Chrome with a Visit Summary or CCD document
- You need to extract specific sections (labs, vitals, medications, provider notes) from a long clinical document
- The portal is behind authentication and `web_extract` cannot reach it

## First step: find the open tab

the user frequently has the portal already open. Always check `list_tabs()` first before navigating to a URL.

```python
browser-harness <<'PY'
tabs = list_tabs()
for t in tabs:
    print(t['title'], '|', t['url'])
PY
```

Look for tabs with titles like "Visit Summary", "Share Records Details", "Health Records", or URLs containing `myhealthone.com`, `mychart`, etc. Switch to the matching tab with `switch_tab(targetId)`. If the user names a specific Chrome or portal account, verify the portal's visible account indicator matches it before reading health information; a matching page URL alone does not prove the right account is active. Never claim Chrome displayed an approval prompt unless one was actually visible.

## Extraction pattern: section-based, not full dump

CCD documents are too long for a full `document.body.innerText` dump (often 80K+ chars, truncated by tool limits). Instead, extract specific sections by searching for section headings.

```python
browser-harness <<'PY'
# Get the full text length first
length = js("document.body.innerText.length")
print(f"Document length: {length}")

# Extract specific sections by heading
text = js("document.body.innerText")

# Find section boundaries
import re
sections = ['Patient Info', 'Problems', 'Allergies', 'Hospital Discharge Medications',
            'Procedures', 'Social History', 'Plan Of Treatment', 'Results',
            'Vital Signs', 'Encounters', 'Hospital Course', 'Payers', 'Care Team']

for section in sections:
    idx = text.find(section)
    if idx >= 0:
        # Find the next section heading after this one
        next_idx = len(text)
        for other in sections:
            if other == section:
                continue
            pos = text.find(other, idx + len(section))
            if pos > idx and pos < next_idx:
                next_idx = pos
        chunk = text[idx:next_idx].strip()
        print(f"\n{'='*60}")
        print(f"SECTION: {section} ({len(chunk)} chars)")
        print(f"{'='*60}")
        print(chunk[:3000])  # First 3000 chars of section
PY
```

## MyHealthONE specifics

### URL patterns
- Visit Summary: `https://www.myhealthone.com/share-records/share-records-details-visit#ID0EK3BI`
- Lab result detail: `https://www.myhealthone.com/health-records/health-visit-detail/health-lab-result-details?labEventId=L2478153_CMP`
- Provider report detail: `https://www.myhealthone.com/health-records/health-visit-detail/provider-report-details?reportId=E.PDOC20261103-0106&encounterId=E72005095396`

### Document structure
The Visit Summary renders as a single long page with these sections in order:
1. Patient Info (name, DOB, address, phone, sex)
2. Care Team Seen (list of providers)
3. Encounters (dates, encounter ID)
4. Provider notes (embedded as text blocks, one per provider)
5. Social History (smoking, alcohol, drugs, occupation)
6. Plan of Treatment
7. Results (labs, cultures, imaging)
8. Vital Signs (time series)
9. Hospital Course
10. Payers (insurance)
11. Care Team (detailed)
12. About This Document

### Find the newest result, not just the CCD results

A CCD/Visit Summary may omit a newer individual lab result or lag behind the lab list. For a request for latest labs, inspect Health Records > Lab Results separately. Wait until loading finishes, confirm the descending sort and date range, then open the newest finalized entries. Capture patient match, collection time, posting time, status, value, unit, range, and abnormal flag from each detail page. Check pagination when needed. State the newest collection time actually visible and note that the portal may take 1-4 days to show records; absence of a later result is not proof no later draw occurred. Cross-check against CCD values/ranges, but do not let an older summary replace a newer detail result.

### Labs section
Lab results are rendered as structured text within the Results section:
- Each lab panel has a header with the panel name and date
- Individual analytes are listed with value, unit, and reference range
- Abnormal values are flagged with "H" (high) or "L" (low)
- Culture results show "No growth in X hours" with 5-day monitoring note

### Vital Signs section
Vital signs are time-stamped entries, often 50+ entries for a multi-day stay. Extract the most recent and the admission values. Key fields: Temp, Pulse, Resp, BP, O2 Sat, Weight, Height.

### Provider notes
Each provider note is a separate block with:
- Provider name and credentials
- Date/time
- Subjective (HPI, ROS)
- Objective (physical exam, vitals, labs)
- Assessment/Plan
- Electronically signed by line

### Chart discrepancies to watch for
Patient portals often contain conflicting information between sections:
- Smoking status may say "Never smoked" in Social History but "Current every day smoker" in a provider note
- Alcohol use may be listed as "Denies" in one note but patient reports use
- Occupation may be auto-populated incorrectly
- Medication lists may include PRN orders the patient did not request (e.g., nicotine patch for a former smoker)

Always cross-reference between sections and flag discrepancies.

### Blood cultures
Culture results show preliminary status ("No growth in 36 hours") with final results at 5 days. The portal may show "Active" status even after preliminary results. Final results require re-checking the portal.

## General patient portal tips

- **Do not dump the entire document** — it will be truncated. Extract specific sections.
- **Labs are the highest-value section** — extract the full Results section for clinical analysis.
- **Vital signs time series** — extract the most recent 3-5 entries plus admission vitals, not all 50+.
- **Provider notes** — extract the most recent progress note and any consult notes. Older notes are less relevant.
- **Cross-reference** — compare the portal data with any local medical record files. Flag discrepancies.
- **Blood pressure** — portals often show multiple readings. Note the highest and the trend, not just one value.
- **Weight** — portal weight may differ from what the patient reported. Use the measured value.
- **Medication list** — distinguish between "Active Meds" and "DC'd Last 24 Hrs". The portal may list PRN orders that are not actually being given.
- **Insurance/Payers** — often shows "Pending" status. Not clinically relevant but useful for the patient's awareness.
