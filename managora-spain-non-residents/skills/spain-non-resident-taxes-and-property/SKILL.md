---
name: spain-non-resident-taxes-and-property
description: Explains which Spanish tax forms and procedures apply to people who live outside Spain but own, rent out, buy or sell property in Spain, and to people moving their tax residence to or from Spain. Covers non-resident income tax (modelo 210), the 3 % withholding when a non-resident sells property (modelo 211), appointing a tax representative, the NIE for non-residents, the census declaration (modelo 030), the exit tax and the Beckham special regime for people who move to Spain to work (modelos 149 and 151), with documents, deadlines, official fees and authorities from Managora's catalog. Use it when the user lives abroad and has property, income or a sale in Spain, or is moving to or leaving Spain.
---

# Spain for non-residents: taxes and property

Use this skill when the user lives outside Spain and has property, income or a sale in Spain, or is moving their tax residence to or from Spain. It gives general information about the procedures. It does not calculate anyone's tax and does not advise on a specific case.

## How to answer

1. Work out the situation from what the user has already said. Ask only for what is still missing and needed to choose the procedures:
   - the country where they live for tax purposes;
   - what they have in Spain: a property they use themselves, a property they rent out, a sale, shares or other income;
   - for a sale or a purchase, the date and whether the seller lives outside Spain;
   - for a move, the planned date and whether it is for a job in Spain.

   Do not ask for names, identity numbers or other personal data. They are not needed.
2. Search Managora's catalog with `search_procedures`, in the user's language. Useful searches: "non-resident income tax", "modelo 210", "sell property non-resident", "3% withholding modelo 211", "tax representative non-resident", "NIE non-resident", "modelo 030 census", "exit tax", "Beckham regime".
3. Call `get_procedure_details` for each procedure that applies. Use only what it returns: documents, time frame or legal deadline, official fee, competent authority and the link to the procedure page.
4. Answer in this order:
   - the procedures that apply and when each one is due;
   - for each one, the documents, deadline, official fee and authority, as the tool returned them;
   - the links the tool returned.
5. Keep it general. Say that the tax actually due depends on the user's country of residence, any tax treaty and their circumstances. Do not calculate amounts and do not recommend a filing strategy for the user's own case. If the user asks for someone to review their case or to handle the filings, say that Managora's professionals can do it, and give the procedure link the tool returned.

## Notes

- If a detail is not in the tool's answer, say so instead of guessing.
- Reply in the user's language. The tools accept `es` or `en` for the language of the text they return.
