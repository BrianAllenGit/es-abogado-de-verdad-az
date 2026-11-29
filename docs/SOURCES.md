# Sources, read 2026-11-29

uscis.gov returns 403 to curl (bot block), so USCIS pages were opened with a fetch tool that renders them and the text was read. Every other page returned 200 to curl.

| Fact on the page | Source | How verified |
|---|---|---|
| "A notario público is not authorized to provide you with any legal services related to immigration." / ES: "Un notario público no está autorizado para prestarle servicios legales relacionados con inmigración." Only an attorney or accredited representative of a DOJ recognized organization | https://www.uscis.gov/avoid-scams/common-scams and the Spanish page (estafas-comunes) | fetch tool, text read, both languages |
| Do not pay for forms, do not sign a blank form, no Western Union, MoneyGram, PayPal, Venmo or gift cards, "guarantee" faster results, only USCIS decides expedite | same USCIS pages | fetch tool |
| Notary publics are not attorneys; link to DOJ list of attorneys giving free or low-cost immigration services | https://www.uscis.gov/scams-fraud-and-misconduct/avoid-scams/find-legal-services (ES: encuentre-servicios-legales) | fetch tool, title "Legal Services" / "Encuentre Servicios Legales" |
| "attorneys are authorized to appear before DHS and EOIR without DOJ Recognition or Accreditation" | https://www.justice.gov/eoir/recognition-and-accreditation-program-frequently-asked-questions | curl 200, exact string found in the page |
| Roster reports page, "Updated April 28, 2025" | https://www.justice.gov/eoir/recognition-accreditation-roster-reports | curl 200, date string found |
| Currently disciplined practitioners list | https://www.justice.gov/eoir/list-of-currently-disciplined-practitioners (old discipline.htm redirects here) | curl 200 after redirect |
| Pro bono providers list | https://www.justice.gov/eoir/list-pro-bono-legal-service-providers-map | curl 200 |
| State Bar of Arizona Find a Lawyer (name search, status shown on profiles) | https://www.azbar.org/FindALawyer | curl 200, fetch tool read the page |
| AZ AG consumer complaint, online form in English and Spanish | https://www.azag.gov/complaints/consumer, https://consumer-complaint.azag.gov/publiccomplaint/begin.aspx (and ?lang=es) | curl 200, links found on the AG page |
| USCIS report scams page | https://www.uscis.gov/scams-fraud-and-misconduct/avoid-scams/report-immigration-scams (ES: reporte-estafas-de-inmigracion) | fetch tool |
| ReportFraud.ftc.gov | https://reportfraud.ftc.gov/ | curl 200 |
| Sister sites renueva-daca-az, ser-querido-detenido-az, conoce-tus-derechos-az | brianallengit.github.io/<slug>/ | curl 200 |

Dropped on purpose:
- EOIR "hotline 1-800-898-7180" from the brief: not on the EOIR legal-representation page or the FAQ (it is a case-status line, not a legal help line). No phone number is on this page.
- AZLawHelp: its page lists family, benefits, health, money and employment topics and does not mention immigration or Spanish, so it is not linked.
- AZ AG phone numbers: the brief said the (602) 542-5025 line is unconfirmed as a complaints line; the page links the online form instead.

Our own words, labeled as ours on the page: the 3 questions to ask.
