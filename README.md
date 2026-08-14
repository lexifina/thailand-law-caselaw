# Thailand law: case law

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Thailand's case law, which global-law reads at `thailand/national/caselaw/`.

คำวินิจฉัยและคำสั่งของศาลรัฐธรรมนูญ (decisions and orders of the Constitutional Court of Thailand), as the Court publishes them in its search system e-Searching (efiling.constitutionalcourt.or.th) and on its website (constitutionalcourt.or.th). One file and one commit per decision document, in decision-date order, dated the day of the decision. Layout: `ศาลรัฐธรรมนูญ/<คำวินิจฉัย|คำสั่ง>/<ปี พ.ศ.>/<number>.md`, each with YAML front matter (court, date, number, url, source, title). A joint decision (one document under several numbers) is one file listing every number.

Currently: 725 documents covering 932 of the Court's 2,074 records (44.94%), from 1999-11-23 to 2026-08-14. The universe is the Court's own count in e-Searching ("คดีทั้งหมด"). 1,081 documents are not published here: 1075 scanned PDF with no text layer (needs OCR), 4 text layer not decodable (needs OCR), 2 family/minor.

The text is the PDF's own text layer; no OCR. Most decisions since 2559 (2016) are published as signed scans with no text layer, so they are held until OCR is approved. Royal Gazette prints set in legacy Thai fonts are decoded from their font codes. Protected matters (minors, family, sexual offences, health) are left out.

Not yet here: the Supreme Court (ศาลฎีกา, deka.supremecourt.or.th does not answer from outside Thailand) and the Supreme Administrative Court (its judgment search requires a challenge token).
