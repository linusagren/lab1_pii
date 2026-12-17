# Unstructured Data

## ToDo:

- Look into: [KB/Bert](https://huggingface.co/KB/bert-base-swedish-cased) for Swedish anonymization.
- Presidio customization.

## 1_patient_record.txt

Going with the **assumption** that the data is intended for public records and statistical analysis, the table below represent my choices.

| Data               | Handling                      | Reasoning                                                                     |
| ------------------ | ----------------------------- | ----------------------------------------------------------------------------- |
| Patient            | Anonymize                     | Direct personal identifier                                                    |
| SSN                | Anonymize                     | Unique personal identifier                                                    |
| MRN                | Anonymize                     | A link between patient and medical records                                    |
| Phone              | Anonymize                     | Can be used to identify the patient                                           |
| Doctor's name      | Anonymize                     | Could indirectly help identifying the patient                                 |
| I. Policy Number   | Anonymize                     | Link between patient and insurance record                                     |
| Hospital Name      | Keep                          | Useful for statistics                                                         |
| DOB                | Generalize to year            | Year kept for future statistics while reducing risk of patient identification |
| Address            | Generalize to city and state  | Generalized to avoid precise location                                         |
| Visit date         | Generalize to year            | Full date adds risks of traceability                                          |
| Follow-up info     | Keep, anonymize personal info | Keeps context while removing identifying information                          |
| Symptoms & History | Keep                          | Medical statistics                                                            |
| Medicine & Dosage  | Keep                          | Good for treatment-related analysis                                           |
| Insurance provider | Keep                          | Insurance statistics                                                          |

### Anonymization methods
- **Presidio**: Unreliable for the **full document**. Incorrect classification of a US number as a UK number. Anonymized breaklines and abbreviations due to the analyzer incorrectly including them.
[See output here](./mask_unstructured.ipynb#inspect-anonymizer-output)
  - Test Presidio on masking requiring context-based detection.

- **Format and label-based detection; Regex**: Parts of the document contain entries detectable through labels and predictable formats. Considering a **hybrid** masking approach.

### Regex Solutions
| Detects     | Regex Pattern              | Regex Explanation                                                                   |
| ----------- | -------------------------- | ----------------------------------------------------------------------------------- |
| SSN         | `\b\d{3}-\d{2}-\d{4}\b`    | `\b` creates a word boundary for exact format matches, `\d{n}` to match n digits    |
| DOB         | `\b\d{2}/\d{2}/\d{4}\b`    | Forward-slash `/` matches the normal symbol, see above entry for remaining patterns |
| Phone       | `\b\d{3}-\d{3}-\d{4}\b`    | Same as first entry explanation                                                     |
| MRN         | `(?<=MRN: )\d{8}\b`        | `(?<=...)` is a Positive Lookbehind, e.g. in this case, it checks if `MRN: ` is before the 8 digits while only capturing the digits |
| IPN         | `(?<=#)[A-Z]{2}-\d{8}\b`   | `[A-Z]{2}` matches exactly two uppercase letters between A-Z                        |
| Patient     | `(?<=Patient: ).+`         | `.+` matches one or more consecutive `any` characters                               |
| Address     | `(?<=Address: ).+?(?=,)`   | `(?=...)` is a Positive LookAhead; requires a comma after match while excluding it, `.+?` matches as few characters as possible to ensure a stop on the first comma |
| Postal Code | `(?<=[A-Za-z]{2} )\d{5}\b`       | `a-z` matches lowercase letters |
| Visit Date  | `(?<=Visit date: ).+ \d{4}\b` | No new concepts |

---

## 2_mail_en.txt

Presidio worked significantly better here, although it missed the following:
- Street address
- State + postal number
- The visa ending 4 digits

### Applying Regex

| Matches       | Pattern                         |
| ------------- | ------------------------------- |
| Street        | `\b\d+(?: \w+){2,}(?=,)`        |
| Postal Code   | Reusing pattern from first file |
| Last 4 digits | `(?<=ending in )\d{4}\b`        |

---

## 3_mail_sv.txt

Testing with BERT revealed misses on the following:
- Personal number
- Phone number (last 2 digits)
- Email (only detected last name)
- Card number, including exp date

### Regex Solutions

| Detects     | Regex Pattern                                       | Known limitations |
| ----------- | --------------------------------------------------- | ----------------- |
| Personnr    | `\b\d{6}-\d{4}\b`                                   |                   |
| Phone no.   | `\b\d{3}-\d{3} \d{2} \d{2}\b`                       |                   |
| Email       | `\b[A-Za-z0-9_.+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}\b` | Fails on malformed emails |
| Card no.    | `\b\d{4}[ -]?\d{4}[ -]?\d{4}[ -]?\d{4}\b`           |                   |
| Exp. date   | `\b\d{2}/\d{2}\b`                                   | Also matches full dates like `2015/03/19`    |

---

### Presidio Attempts Using Entities

[Source](https://presidio.dataprivacystack.org/supported_entities/)

**Goal**: Detect the name of the doctor and hospital.

**Useful entities**:
- `PERSON`
- `LOCATION` or `ORG`

**Result**: Partial. Doctor name was successfully identified, however, presidio cannot detect the hospital and still includes breaklines and abbreviations in its analyzer. [See output here](./mask_unstructured.ipynb#test-with-specified-entities)

**Potential next steps**: Use the regex solution to create a partially anonymized document, then run that document through presidio.

---

# Structured Data (to be revised)

## Anonymize/Exclude
- employee_id
- first_name
- last_name
- personnummer
- email
- phone
- street_address
- postal_code
- bank_account
- Unnamed: 19

## Keep
- gender
- date_of_birth (Optional: convert to TIMESTAMP -> calculate age -> convert to INT)
- city
- department
- job_title
- hire_date (generalize to years and count as years of experience)
- employment_type
- monthly_salary_sek

