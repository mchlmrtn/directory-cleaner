import re
import pandas as pd

CATEGORIES = [
    "Building/Contracting", "Design and Consultancy", "Building design/project management",
    "Manufacture/supply", "Structural/civil engineering", "Building services/energy consultancy",
    "Environmental Organisation", "Construction", "Surveying", "Merchant/Reseller",
    "Other Design and Consultancy", "Individual", "Specialist contracting", "Trades",
    "Development Agency", "Air Tightness/Air Pressure Testing"
]

CERT_KEYWORDS = ["CarbonLite Graduates", "PHPP", "designPH", "PHribbon", "CarbonLite Award"]

def parse_profiles(raw_text: str) -> pd.DataFrame:
    entries = [e.strip() for e in raw_text.split("View Profile") if e.strip()]
    records = []

    for entry in entries:
        lines = [l.strip() for l in entry.split("\n") if l.strip()]

        person_name = lines[0] if lines else ""
        company_name = lines[1] if len(lines) > 1 else ""

        # Find category
        category = ""
        for l in lines:
            for c in CATEGORIES:
                if c.lower() in l.lower():
                    category = c
                    break
            if category:
                break

        # Find certifications
        certs = [ck for ck in CERT_KEYWORDS if any(ck in l for l in lines)]
        certifications = ", ".join(certs)

        # Find email
        email = ""
        for l in lines:
            match = re.search(r"[\w\.\-\+]+@[\w\.\-]+\.\w+", l)
            if match:
                email = match.group(0)
                break

        # Find phone (line with digits, not email)
        phone = ""
        for l in lines:
            if re.search(r"\d", l) and "@" not in l:
                phone = l
                break

        records.append([person_name, company_name, email, phone, category, certifications])

    return pd.DataFrame(records, columns=["person name", "company name", "email", "phone number", "category", "certifications"])

if __name__ == "__main__":
    with open("data/fabric_first_approach.txt", "r", encoding="utf-8") as f:
        text = f.read()
    df = parse_profiles(text)
    df.to_excel("output/company_profiles_cleaned.xlsx", index=False)
    print("✔ Saved company_profiles_cleaned.xlsx")
