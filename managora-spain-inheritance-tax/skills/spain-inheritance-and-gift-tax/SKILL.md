---
name: spain-inheritance-and-gift-tax
description: Explains which Spanish procedures and tax forms apply when someone inherits, or receives a gift, connected with Spain, for residents and non-residents alike. Covers inheritance and gift tax (modelos 650 and 651), the municipal plusvalía, accepting or renouncing an inheritance, the declaration of heirs, dividing the estate and international inheritances, with documents, deadlines, official fees and authorities from Managora's catalog. Use it when the user asks about a death, a will, heirs, an inheritance, a gift or a donation involving Spain or assets in Spain.
---

# Spanish inheritance and gift tax

Use this skill when the user asks what has to be done in Spain after a death or a gift. For example: inheriting a flat in Spain while living abroad, or a parent giving money or a property to a child. It gives general information about the procedures. It does not calculate anyone's tax and does not advise on a specific case.

## How to answer

1. Work out the situation from what the user has already said. Ask only for what is still missing and needed to choose the procedures:
   - whether it is an inheritance or a gift during life;
   - where the person who died, or the donor, lived (which Spanish region, or abroad);
   - where the heirs or recipients live;
   - what is in Spain (property, bank accounts, shares, vehicles);
   - the date of death, since several deadlines run from it.

   Do not ask for names, identity numbers or other personal data. They are not needed.
2. Search Managora's catalog with `search_procedures`, in the user's language. Useful searches: "inheritance tax", "inheritance tax non-resident", "gift tax", "plusvalía municipal", "accept inheritance", "declaration of heirs", "division of inheritance", "international inheritance".
3. Call `get_procedure_details` for each procedure that applies. Use only what it returns: documents, time frame or legal deadline, official fee, competent authority and the link to the procedure page.
4. Answer in this order:
   - the procedures that apply and their usual order (declaration of heirs if there is no will, acceptance and division of the estate, inheritance or gift tax, plusvalía, updating the registries);
   - for each one, the documents, deadline, official fee and authority, as the tool returned them;
   - the links the tool returned.
5. Keep it general. Say that the tax actually due, and the reliefs that apply, depend on the region and on the family's circumstances. Do not calculate amounts and do not recommend a filing strategy for the user's own case. If the user asks for someone to review their case or to handle the filings, say that Managora's professionals can do it, and give the procedure link the tool returned.

## Notes

- If a detail is not in the tool's answer, say so instead of guessing.
- Reply in the user's language. The tools accept `es` or `en` for the language of the text they return.
