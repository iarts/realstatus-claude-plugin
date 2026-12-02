# RealStatus

**Ελληνικά** | [English](#english)

Το RealStatus συνδέει το Claude με το CRM του μεσιτικού σας γραφείου. Μιλάτε με το Claude γραπτά ή με φωνή και διεκπεραιώνετε καθημερινές εργασίες χωρίς να ανοίξετε το CRM: αναζήτηση πελατών, ακινήτων και ζητήσεων, έλεγχος και καταχώριση υποδείξεων και προτάσεων ακινήτων, προσφορές, διασταυρώσεις, υπενθυμίσεις και αναλύσεις. Συνδέεστε με τον λογαριασμό σας στο RealStatus και δουλεύετε με τα δικαιώματα του ρόλου σας.

## Τι περιέχει

- **Σύνδεση με τον server του RealStatus** (`https://mcp.realstatus.net`) μέσω MCP, με είσοδο OAuth 2.0 στον λογαριασμό σας.
- **Οδηγίες εργασίας (skill) για το RealStatus**, που διδάσκουν στο Claude πώς να ψάχνει, πώς να ταυτοποιεί πελάτες και ακίνητα και πότε να ζητά επιβεβαίωση πριν αλλάξει κάτι.

## Τι κάνει και τι στέλνει

- Το plugin επικοινωνεί **μόνο** με τον server `https://mcp.realstatus.net`. Δεν στέλνει δεδομένα σε άλλους προορισμούς και δεν εκτελεί τοπικό κώδικα.
- Διαβάζει και, μόνο όταν το ζητήσετε, αλλάζει δεδομένα του γραφείου σας στο RealStatus: πελάτες, ακίνητα, ζητήσεις, υποδείξεις, προτάσεις, προσφορές και υπενθυμίσεις.
- Ενέργειες που στέλνουν email (π.χ. υπογραφή εντολής υπόδειξης) ή απενεργοποιούν και διαγράφουν εγγραφές γίνονται μόνο μετά από ρητή επιβεβαίωσή σας.
- Βλέπετε μόνο ό,τι επιτρέπει ο ρόλος σας στο RealStatus. Το plugin δεν παρακάμπτει τη σύνδεση και δεν δείχνει δεδομένα άλλου γραφείου.

## Παραδείγματα αιτημάτων

- «Βρες ενεργά διαμερίσματα προς πώληση στη Γλυφάδα έως 300.000 ευρώ.»
- «Ποιες ζητήσεις έχει ο πελάτης Παπαδόπουλος;»
- «Ποιες υποδείξεις έχουν γίνει για το ακίνητο 10-1583;»
- «Καταχώρισε υπόδειξη για τον πελάτη Χ και το ακίνητο 10-1583 αύριο στις 11:00.»

## Απαιτήσεις

Λογαριασμός στο RealStatus (https://realstatus.gr/).

## Υποστήριξη και νομικά

- Ιστότοπος: https://realstatus.gr/
- Υποστήριξη: https://realstatus.gr/#form
- Πολιτική απορρήτου: https://realstatus.gr/privacy-policy
- Όροι χρήσης: https://realstatus.gr/terms
- Άδεια: ιδιόκτητη, βλ. [LICENSE](LICENSE).

---

## English

RealStatus connects Claude to the CRM of your real-estate agency. You can search customers, properties and requests, check and record showings and property suggestions, manage offers, matches and reminders, and run analyses, all from a conversation. You sign in with your RealStatus account and work with the permissions of your role.

### What it contains

- A connection to the RealStatus server (`https://mcp.realstatus.net`) over MCP, with OAuth 2.0 sign-in.
- A RealStatus skill that teaches Claude how to search, how to identify customers and properties, and when to ask for confirmation before changing anything.

### What it does and sends

- The plugin talks **only** to `https://mcp.realstatus.net`. It sends no data to other destinations and runs no local code.
- It reads your agency's data in RealStatus and changes it only when you ask: customers, properties, requests, showings, suggestions, offers and reminders.
- Actions that send email or deactivate and delete records happen only after your explicit confirmation.
- You see only what your RealStatus role allows. The plugin does not bypass sign-in and never shows another agency's data.

### Requirements

A RealStatus account (https://realstatus.gr/).

### Support and legal

- Website: https://realstatus.gr/
- Support: https://realstatus.gr/#form
- Privacy policy: https://realstatus.gr/privacy-policy
- Terms: https://realstatus.gr/terms
- License: proprietary, see [LICENSE](LICENSE).
