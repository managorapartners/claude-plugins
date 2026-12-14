# Managora: Spain for Non-Residents (Taxes and Property)

A plugin for Claude from Managora, a Spanish law firm and gestoría. It helps people who live outside Spain understand their Spanish filings: non-resident income tax (modelo 210), the 3 % withholding when a non-resident sells property (modelo 211), appointing a tax representative, the NIE, and what changes when you move your tax residence to or from Spain (census declaration, exit tax, Beckham special regime).

It bundles a skill with Managora's read-only connector, which searches a catalog of more than 500 Spanish procedures and returns, for each one, the documents, the deadline, the official fee, the competent authority and a link to its page. It gives general information only: it does not calculate tax or advise on a specific case.

## Try it

- "I live in Germany and own an apartment in Alicante that I rent out in summer. What do I have to file in Spain?"
- "I'm selling my house in Spain and I live in the US. What is the 3 % withholding and how do I get it back?"
- "I'm moving to Madrid for a job next year. Can I use the Beckham regime, and what are the forms?"

## Data

The connector is read-only and needs no account. Claude sends it only the search text, the procedure identifier and the language. It does not ask for names, identity numbers or other personal data. Privacy policy: https://managora.net/privacidad#apps-ia

## Support

https://managora.net/contacto or tramites@managora.net

## License

MIT
