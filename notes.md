# Notes

## O-strukturerad data

- Hitta en annan metod för o-strukturerad data.

### 1_patient_record.txt

Going with the **assumption** that the data is intended for public records and statistical analysis, the table below represent my choices.

| Data               | Handling                      | Reasoning                                                                     |
| ------------------ | ----------------------------- | ----------------------------------------------------------------------------- |
| Patient            | Anonymize                     | Direct personal identifier                                                    |
| SSN                | Anonymize                     | Unique personal identifier                                                    |
| MRN                | Anonymize                     | A link between patient and medical records                                    |
| Phone              | Anonymize                     | Can be used to identify the patient                                           |
| Doctor's name      | Anonymize                     | Could indirectly help identifying the patient                                 |
| I. Policy Number   | Anonymize                     | Link between patient and insurance record                                     |
| Hospital Name      | Anonymize                     | Could help trace the patient                                                  |
| DOB                | Generalize to year            | Year kept for future statistics while reducing risk of patient identification |
| Address            | Generalize to city and state  | Generalized to avoid precise location                                         |
| Visit date         | Generalize to year            | Full date adds risks of traceability                                          |
| Follow-up info     | Keep, anonymize personal info | Keeps context while removing identifying information                          |
| Symptoms & History | Keep                          | Medical statistics                                                            |
| Medicine & Dosage  | Keep                          | Good for treatment-related analysis                                           |
| Insurance provider | Keep                          | Insurance statistics                                                          |

#### Anonymization methods
- **Presidio**: Unreliable. Incorrect classification of a US number as a UK number. Anonymized breaklines and abbreviations due to the analyzer incorrectly including them.
[See output here](./mask_unstructured.ipynb#inspect-anonymizer-output)
- **Regex**: 

---

## Strukturerad data

### Tag bort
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

### Ha kvar
- gender
- date_of_birth (Optional: Konvertera till DATETIME -> räkna ut ålder -> konvertera till INT)
- city
- department
- job_title
- (hire_date)
- employment_type
- monthly_salary_sek